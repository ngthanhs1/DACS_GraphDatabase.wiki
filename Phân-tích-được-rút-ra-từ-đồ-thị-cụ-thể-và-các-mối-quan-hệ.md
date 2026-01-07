# Phân tích cấu trúc đồ thị và phát hiện hành vi gian lận (Phishing Detection)

## 1. Tổng quan cấu trúc đồ thị

Dựa trên kết quả trực quan hóa trên Neo4j Browser và API `/api/graph/full`, đồ thị hiện tại bao gồm các thực thể và mối quan hệ như sau:

### 1.1. Các node trong đồ thị

- **Email**: `scam@test.com`
- **URL**: `http://fake-bank.com`
- **IPAddress**: `192.168.1.10`

### 1.2. Các mối quan hệ

| Quan hệ | Ý nghĩa |
|-------|--------|
| `(:Email)-[:CONTAINS_LINK]->(:URL)` | Email chứa liên kết |
| `(:Email)-[:SENT_FROM]->(:IPAddress)` | Email được gửi từ IP |
| `(:URL)-[:HOSTED_BY]->(:IPAddress)` | URL được host trên IP |

 Cấu trúc này thể hiện một mô hình điển hình của hành vi lừa đảo (phishing).

---

## 2. Phân tích hành vi từ từng mối quan hệ

### 2.1. Email chứa liên kết nghi vấn

**Quan hệ:**
Email (scam@test.com
)
└─ CONTAINS_LINK → URL (fake-bank.com)

 Phân tích:

- Email có chứa liên kết dẫn ra bên ngoài.
- URL có tên miền giả mạo ngân hàng.
- Đây là đặc trưng phổ biến của các chiến dịch email phishing.

 **Nguy cơ:** Người dùng có thể bị dẫn dụ truy cập vào website giả mạo để đánh cắp thông tin.

---

### 2.2. Email và URL cùng xuất phát từ một IP

**Quan hệ:**
Email → SENT_FROM → IPAddress (192.168.1.10)
URL → HOSTED_BY → IPAddress (192.168.1.10)

 Phân tích:

- Email gửi đi và website đều sử dụng cùng một địa chỉ IP.
- Điều này cho thấy cùng một thực thể đang kiểm soát cả hệ thống gửi email và website.

 **Dấu hiệu mạnh của hành vi gian lận có chủ đích**, không phải hoạt động ngẫu nhiên.

---

### 2.3. IPAddress đóng vai trò trung tâm

**Cấu trúc quan hệ:**
IPAddress (192.168.1.10)
↑ ↑
SENT_FROM HOSTED_BY
↑ ↑
Email URL

 Phân tích:

- IPAddress đóng vai trò là **node trung tâm (hub)** trong đồ thị.
- IP vừa là nguồn gửi email, vừa là nơi lưu trữ website.

Mô hình này thường xuất hiện trong:
- Máy chủ phishing
- Botnet
- Hệ thống gửi email rác

 **Địa chỉ IP có mức rủi ro cao**.

---

## 3. Phát hiện mẫu gian lận (Fraud Pattern)

Từ đồ thị, hệ thống phát hiện một mẫu gian lận điển hình:

### 3.1. Fraud Pattern: Email – URL – IP Triangle
Email → URL → IP
↓ ↑
└─── IP ────┘

 Đặc điểm của mẫu:

- Email chứa liên kết.
- Liên kết dẫn tới website do chính IP gửi email lưu trữ.
- Không tồn tại thực thể trung gian đáng tin cậy.

 Đây là **mẫu phishing phổ biến trong thực tế**.

---

## 4. Đánh giá mức độ rủi ro (Risk Assessment)

Hệ thống áp dụng luật chấm điểm rủi ro như sau:

| Điều kiện | Điểm |
|---------|------|
| Email chứa URL | +30 |
| Email gửi từ IP | +20 |
| URL host trên cùng IP | +30 |
| **Tổng điểm** | **80** |

 Kết luận:

- **Risk Score**: 80
- **Verdict**: **FRAUD (Gian lận)**

---

## 5. Lợi ích của mô hình đồ thị trong phân tích gian lận

### 5.1. Nếu sử dụng cơ sở dữ liệu quan hệ

- Khó phát hiện các mối liên kết nhiều bước.
- Cần thực hiện nhiều phép JOIN phức tạp.
- Thiếu tính trực quan trong phân tích hành vi.

### 5.2. Khi sử dụng Neo4j Graph Database

- Truy vết mối quan hệ rõ ràng, trực quan.
- Dễ phát hiện các hành vi ẩn trong dữ liệu.
- Dễ mở rộng mô hình với các node mới như:
  - User
  - Device
  - Domain
  - ASN

 Graph Database cho phép **phát hiện gian lận dựa trên hành vi**, không chỉ dựa trên dữ liệu đơn lẻ.

---

## 6. Kết luận phân tích

Từ đồ thị **Email – URL – IPAddress**, hệ thống đã phát hiện một mô hình gian lận điển hình, trong đó email lừa đảo chứa liên kết dẫn tới website giả mạo, và cả hai đều được kiểm soát bởi cùng một địa chỉ IP. Mối quan hệ chặt chẽ giữa các thực thể cho thấy hành vi gian lận có chủ đích.

Việc sử dụng **cơ sở dữ liệu đồ thị** giúp hệ thống dễ dàng truy vết, phân tích và đánh giá rủi ro dựa trên cấu trúc quan hệ, điều mà các hệ quản trị cơ sở dữ liệu truyền thống khó thực hiện một cách hiệu quả.





