# Xây dựng mô hình dữ liệu đồ thị cho bài toán phát hiện gian lận

## 1. Lý do chọn mô hình đồ thị cho bài toán gian lận

Bài toán gian lận (phishing/scam) thường không xuất phát từ một dấu hiệu đơn lẻ như một email lạ, một URL lạ hay một địa chỉ IP bất thường, mà hình thành từ **chuỗi liên kết hành vi giữa nhiều thực thể**. Vì vậy, mô hình đồ thị đặc biệt phù hợp cho bài toán này do các lý do sau:

- **Quan hệ là trung tâm**: Gian lận thường hình thành theo kịch bản *Email → URL → IP*, và có thể mở rộng thêm nhiều bước khác.
- **Khả năng truy vết mạnh**: Chỉ với một truy vấn, hệ thống có thể đi qua nhiều quan hệ để tìm nguồn gốc hoặc xác định các cụm chiến dịch.
- **Mở rộng linh hoạt**: Khi có thêm dữ liệu (thiết bị, người nhận, domain, ASN…), chỉ cần bổ sung node và relationship mà không cần thiết kế lại mô hình như trong CSDL quan hệ.

---

## 2. Xác định thực thể (Nodes) trong mô hình

Trong phạm vi project hiện tại, mô hình dữ liệu đồ thị gồm ba loại node chính.

### 2.1. Node Email

- **Ý nghĩa**: Đại diện cho danh tính gửi (sender) hoặc nguồn email đáng nghi.
- **Vai trò trong gian lận**: Là điểm khởi đầu của kịch bản phishing, nơi kẻ tấn công “dẫn dụ” người dùng.

**Thuộc tính tiêu biểu**:

- `id`: Định danh duy nhất, dạng `Email:<value>`
- `value`: Địa chỉ email
- `status`: `valid | suspicious | invalid`
- `riskScore`, `riskLevel`, `verdict`
- `indicators`: Danh sách các dấu hiệu (nếu có)

---

### 2.2. Node URL

- **Ý nghĩa**: Liên kết xuất hiện trong email, là nơi người dùng bị dẫn tới.
- **Vai trò trong gian lận**: Thường là trang giả mạo (phishing page) hoặc trang trung gian chuyển hướng.

**Thuộc tính tiêu biểu**:

- `id`: `URL:<value>`
- `value`: Địa chỉ URL
- `status`, `riskScore`, `verdict`
- `indicators`

---

### 2.3. Node IPAddress

- **Ý nghĩa**: Thực thể hạ tầng mạng liên quan đến việc gửi email hoặc lưu trữ website.
- **Vai trò trong gian lận**: Không dùng để “kết tội IP”, mà xem IP như một thành phần hạ tầng giúp xác định chiến dịch.

**Thuộc tính tiêu biểu**:

- `id`: `IPAddress:<value>`
- `value`: Địa chỉ IP
- `status`, `riskScore`, `verdict`
- `indicators`

---

## 3. Xác định quan hệ (Relationships) trong mô hình

Các mối quan hệ được thiết kế nhằm phản ánh đúng chuỗi hành vi trong các kịch bản scam/phishing.

### 3.1. CONTAINS_LINK (Email → URL)

**Biểu diễn**:
(:Email)-[:CONTAINS_LINK]->(:URL)

- **Ý nghĩa**: Email có chứa liên kết URL.
- **Giá trị phân tích**: Giúp phát hiện URL nào được nhiều email “nhúng” vào, từ đó nhận diện dấu hiệu chiến dịch phishing.

---

### 3.2. SENT_FROM (Email → IPAddress)

**Biểu diễn**:
(:Email)-[:SENT_FROM]->(:IPAddress)


- **Ý nghĩa**: Email được gửi từ một địa chỉ IP.
- **Giá trị phân tích**: IP nào gửi nhiều email có thể là dấu hiệu của spam, botnet hoặc hạ tầng đáng nghi.

---

### 3.3. HOSTED_BY (URL → IPAddress)

**Biểu diễn**:

(:URL)-[:HOSTED_BY]->(:IPAddress)

- **Ý nghĩa**: URL được host trên một địa chỉ IP.
- **Giá trị phân tích**: IP host nhiều URL đáng nghi hoặc các URL thuộc cùng một chiến dịch giúp củng cố bằng chứng gian lận.

---

## 4. Chuẩn hóa định danh và đảm bảo tính nhất quán dữ liệu

Để tránh trùng lặp node khi ingest dữ liệu, hệ thống sử dụng nguyên tắc định danh duy nhất:

- **Email**: `Email:<email>`
- **URL**: `URL:<url>`
- **IP**: `IPAddress:<ip>`

Khi tạo dữ liệu, hệ thống sử dụng lệnh `MERGE` trong Cypher nhằm:

- Không tạo trùng node
- Không tạo trùng quan hệ

Cách tiếp cận này giúp đồ thị ổn định và phản ánh đúng nguyên tắc **“một thực thể – một node”**.

---

## 5. Mô hình hóa hành vi gian lận thay vì kết tội thực thể

Một điểm quan trọng của mô hình đồ thị trong đồ án là:

- Không kết luận email, URL hay IP là gian lận chỉ vì chúng “trông có vẻ lạ”.
- Hệ thống đánh giá dựa trên **mật độ và cấu trúc quan hệ**, bao gồm:
  - URL xuất hiện trong nhiều email
  - IP gửi nhiều email
  - Nhiều email và nhiều URL cùng quy về một IP
  - Hình thành các cụm (community) hoặc chiến dịch (campaign)

Do đó, mô hình đồ thị tập trung mô tả **kịch bản liên kết hành vi (scenario-based)**, thay vì mô hình phân loại đơn điểm.

---

## 6. Các truy vấn mẫu chứng minh mô hình hiệu quả

### 6.1. URL nào được nhiều email trỏ tới?

```cypher
MATCH (u:URL)<-[:CONTAINS_LINK]-(e:Email)
RETURN u.value, count(e) AS emailCount
ORDER BY emailCount DESC;
```
Truy vấn này được sử dụng để phát hiện các URL có tần suất xuất hiện cao trong email. Những URL được nhiều email cùng trỏ tới có khả năng thuộc cùng một chiến dịch phishing, từ đó giúp hệ thống nâng mức đánh giá rủi ro và khoanh vùng các hành vi gian lận có chủ đích.
### 6.2. IP nào gửi nhiều email?

```cypher
MATCH (i:IPAddress)<-[:SENT_FROM]-(e:Email)
RETURN i.value, count(e) AS emailCount
ORDER BY emailCount DESC;
```
Truy vấn này giúp xác định các địa chỉ IP gửi nhiều email nhất. Những IP có số lượng email cao có thể là dấu hiệu của hành vi spam, botnet hoặc hạ tầng phục vụ các chiến dịch gian lận.

### 6.3. Truy vết kịch bản Email → URL → IP
```cypher
MATCH (e:Email)-[:CONTAINS_LINK]->(u:URL)-[:HOSTED_BY]->(i:IPAddress)
RETURN e, u, i;
```
Truy vấn này cho phép truy vết toàn bộ chuỗi hành vi từ email chứa liên kết, liên kết dẫn tới website và website được host trên địa chỉ IP nào. Đây là truy vấn cốt lõi để phân tích kịch bản phishing theo nhiều bước trong mô hình đồ thị.

Các truy vấn trên cho thấy mô hình đồ thị hỗ trợ phân tích đa bước một cách tự nhiên và trực quan, rất phù hợp với bài toán phát hiện gian lận.

## 7. Kết luận

Mô hình dữ liệu đồ thị cho bài toán phát hiện gian lận được xây dựng dựa trên 3 thực thể cốt lõi (Email, URL, IPAddress) và 3 quan hệ chính (CONTAINS_LINK, SENT_FROM, HOSTED_BY). Mô hình này tập trung mô tả chuỗi hành vi phishing thông qua liên kết giữa các thực thể, giúp hệ thống dễ dàng truy vết, phân tích rủi ro và mở rộng trong tương lai khi dữ liệu tăng lên.