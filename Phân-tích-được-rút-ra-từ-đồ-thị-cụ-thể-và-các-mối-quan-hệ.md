# Phân tích cấu trúc đồ thị và đánh giá hành vi đáng nghi (Phishing Analysis)

## 1. Tổng quan cấu trúc đồ thị

Dựa trên kết quả trực quan hóa trong Neo4j Browser và dữ liệu trả về từ API `/api/graph/full`, đồ thị hiện tại của hệ thống bao gồm ba loại thực thể chính: **Email**, **URL** và **IPAddress**, cùng với các mối quan hệ biểu diễn hành vi liên kết giữa chúng.

---

## 1.1. Các node trong đồ thị

Các node xuất hiện trong đồ thị demo bao gồm:

- **Email**: `scam@test.com`
- **URL**: `http://fake-bank.com`
- **IPAddress**: `192.168.1.10`

Các node được định danh duy nhất và phản ánh đúng dữ liệu mà hệ thống đang xử lý trong môi trường demo.

---

## 1.2. Các mối quan hệ trong đồ thị

| Quan hệ | Ý nghĩa |
|-------|--------|
| `(:Email)-[:CONTAINS_LINK]->(:URL)` | Email chứa liên kết |
| `(:Email)-[:SENT_FROM]->(:IPAddress)` | Email được gửi từ địa chỉ IP |
| `(:URL)-[:HOSTED_BY]->(:IPAddress)` | URL được host trên địa chỉ IP |

Ba mối quan hệ này tạo thành cấu trúc **tam giác Email – URL – IPAddress**, là mô hình cơ bản để mô tả chuỗi hành vi trong các kịch bản lừa đảo qua email.

---

## 2. Phân tích hành vi dựa trên các mối quan hệ

### 2.1. Phân tích quan hệ Email – URL (CONTAINS_LINK)

Quan hệ `CONTAINS_LINK` cho thấy email có chứa liên kết dẫn ra bên ngoài. Đây là một đặc trưng thường gặp trong các chiến dịch phishing, nơi kẻ tấn công dụ người dùng truy cập vào một website không thuộc hệ thống email.

Trong dữ liệu hiện tại, URL có tên miền gợi nhớ tới thương hiệu ngân hàng. Đây là một dấu hiệu heuristic thường được sử dụng trong các chiến dịch lừa đảo. Tuy nhiên, do hệ thống chưa tích hợp các nguồn kiểm chứng bên ngoài (WHOIS, SSL, blacklist), dấu hiệu này chỉ được xem là **nghi vấn**, chưa đủ cơ sở để kết luận gian lận.

---

### 2.2. Phân tích quan hệ Email – IPAddress (SENT_FROM)

Quan hệ `SENT_FROM` cho phép truy vết nguồn gửi email. Trong trường hợp hiện tại, mỗi địa chỉ IP chỉ liên quan đến một email duy nhất, do đó:

- Chưa thể kết luận IP là nguồn phát tán hàng loạt.
- IP mới chỉ đóng vai trò là điểm kết nối hạ tầng, chưa phải là node trung tâm (hub).

Thông tin này đóng vai trò quan trọng khi hệ thống được mở rộng với nhiều email hơn trong tương lai.

---

### 2.3. Phân tích quan hệ URL – IPAddress (HOSTED_BY)

Quan hệ `HOSTED_BY` cho thấy website được lưu trữ trên một địa chỉ IP cụ thể. Việc URL và Email cùng liên quan đến một IP cho phép hệ thống nhận diện mối liên hệ giữa nội dung email và hạ tầng kỹ thuật.

Tuy nhiên, trong tập dữ liệu demo hiện tại (1 Email – 1 URL – 1 IP), mối quan hệ này chỉ mang tính mô tả cấu trúc, chưa đủ để suy luận hành vi gian lận có chủ đích.

---

## 3. Phát hiện mẫu hành vi (Fraud Pattern)

Từ cấu trúc đồ thị, hệ thống xác định được mẫu hành vi cơ bản:

### Mẫu Email – URL – IP Triangle

Email → URL → IP
↓ ↑
└─── IP ────┘

Mẫu này phản ánh chuỗi hành vi thường gặp trong các kịch bản phishing. Tuy nhiên, mẫu chỉ thực sự mang tính gian lận khi các mối quan hệ này lặp lại với nhiều email hoặc nhiều URL.

Với dữ liệu hiện tại, mẫu này được xem là **dấu hiệu nghi vấn ban đầu**, chưa phải bằng chứng xác thực của hành vi gian lận.

---

## 4. Đánh giá mức độ rủi ro theo luật chấm điểm của hệ thống

Hệ thống áp dụng luật chấm điểm rủi ro đã được cài đặt trong project như sau:

| Điều kiện | Điểm |
|---------|------|
| Email có chứa URL | +30 |
| Email được gửi từ IP | +20 |
| IP gửi từ ≥ 2 email | +30 |
| URL xuất hiện trong ≥ 2 email | +30 |

### Áp dụng cho dữ liệu demo hiện tại

- Email có chứa URL → +30  
- Email có IP gửi → +20  
- IP chỉ gửi 1 email → không cộng  
- URL chỉ xuất hiện trong 1 email → không cộng  

👉 **Tổng điểm rủi ro: 50**

### Kết luận đánh giá

- **Risk Score**: 50  
- **Verdict**: **SUSPICIOUS (ĐÁNG NGHI NGỜ)**  

Kết quả này phản ánh đúng nguyên tắc của hệ thống: **không kết luận gian lận khi dữ liệu chưa đủ lớn**, đồng thời vẫn ghi nhận các dấu hiệu rủi ro ban đầu.

---

## 5. Vai trò của cơ sở dữ liệu đồ thị trong phân tích gian lận

So với cơ sở dữ liệu quan hệ, việc sử dụng **Neo4j Graph Database** mang lại các lợi ích rõ rệt:

- Truy vết trực quan chuỗi hành vi **Email → URL → IP**.
- Dễ dàng phát hiện các mẫu lặp khi dữ liệu tăng lên.
- Không cần thực hiện các phép JOIN phức tạp.
- Linh hoạt mở rộng mô hình với các node mới như: `User`, `Device`, `Domain`, `ASN`.

Graph Database cho phép phát hiện gian lận **dựa trên hành vi và mối quan hệ**, thay vì chỉ dựa trên thuộc tính đơn lẻ của từng thực thể.

---

## 6. Kết luận phân tích

Từ đồ thị **Email – URL – IPAddress**, hệ thống đã xác định được các mối liên hệ quan trọng phản ánh hành vi đáng nghi trong bối cảnh phishing. Mặc dù tập dữ liệu hiện tại chưa đủ để kết luận gian lận, mô hình đồ thị đã chứng minh khả năng mô hình hóa, truy vết và đánh giá rủi ro một cách trực quan và có hệ thống.

Khi dữ liệu được mở rộng (nhiều email cùng IP hoặc cùng URL), cùng một mô hình này sẽ cho phép hệ thống tự động nâng mức đánh giá rủi ro và phát hiện các hành vi gian lận có chủ đích.
