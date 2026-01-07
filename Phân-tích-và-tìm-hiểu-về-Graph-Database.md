# Tổng quan về Cơ sở dữ liệu đồ thị (Graph Database)

## 1. Lý thuyết đồ thị (Graph Theory)

### 1.1. Khái niệm đồ thị

Trong toán học và khoa học máy tính, **đồ thị (Graph)** là một cấu trúc dữ liệu dùng để mô tả các đối tượng và mối quan hệ giữa chúng. Đồ thị được ứng dụng rộng rãi trong nhiều lĩnh vực như mạng máy tính, mạng xã hội, bài toán tìm đường đi, trí tuệ nhân tạo và cơ sở dữ liệu.

Về mặt hình thức, một đồ thị được biểu diễn như sau:

G = (V, E)

Trong đó:

- **V (Vertices / Nodes)**: Tập các đỉnh, đại diện cho các thực thể hoặc đối tượng.
- **E (Edges)**: Tập các cạnh, biểu diễn mối quan hệ giữa các đỉnh.

---

### 1.2. Các thành phần cơ bản của đồ thị

#### 1.2.1. Đỉnh (Node / Vertex)

- Đại diện cho một thực thể trong hệ thống.
- Có thể là người dùng, tài liệu, URL, địa điểm, sản phẩm, sinh viên, phim, v.v.
- Là đơn vị cơ bản nhất của đồ thị.

#### 1.2.2. Cạnh (Edge)

- Biểu diễn mối quan hệ giữa hai đỉnh.
- Có thể mang ý nghĩa logic, vật lý hoặc ngữ nghĩa.
- Thể hiện sự liên kết giữa các đối tượng trong đồ thị.

#### 1.2.3. Hướng của cạnh

- **Cạnh có hướng (Directed Edge)**: Có chiều từ đỉnh nguồn đến đỉnh đích.
- **Cạnh vô hướng (Undirected Edge)**: Không phân biệt chiều.

#### 1.2.4. Trọng số (Weight – nếu có)

- Biểu diễn chi phí, khoảng cách hoặc mức độ liên kết.
- Thường được sử dụng trong các bài toán tối ưu như tìm đường đi ngắn nhất.

---

### 1.3. Phân loại đồ thị

#### 1.3.1. Đồ thị vô hướng (Undirected Graph)

- Các cạnh không có hướng.
- Ví dụ: Quan hệ bạn bè trong mạng xã hội.

#### 1.3.2. Đồ thị có hướng (Directed Graph)

- Các cạnh có hướng từ đỉnh nguồn đến đỉnh đích.
- Ví dụ: Liên kết giữa các trang web (URL).

#### 1.3.3. Đồ thị có trọng số (Weighted Graph)

- Mỗi cạnh được gán một trọng số.
- Ví dụ: Khoảng cách giữa các thành phố.

#### 1.3.4. Đồ thị đơn và đồ thị đa cạnh

- **Đồ thị đơn (Simple Graph)**: Không có cạnh trùng lặp.
- **Đồ thị đa cạnh (Multigraph)**: Cho phép nhiều cạnh giữa cùng một cặp đỉnh.

---

## 2. Cơ sở dữ liệu đồ thị (Graph Database)

### 2.1. Khái niệm cơ sở dữ liệu đồ thị

**Cơ sở dữ liệu đồ thị (Graph Database)** là hệ quản trị cơ sở dữ liệu sử dụng cấu trúc đồ thị để lưu trữ và biểu diễn dữ liệu. Dữ liệu trong graph database được mô hình hóa thông qua:

- Đỉnh (Node)
- Cạnh (Relationship / Edge)
- Thuộc tính (Properties)

Khác với cơ sở dữ liệu quan hệ, graph database lưu trữ mối quan hệ trực tiếp giữa các thực thể, giúp việc truy vấn các mối liên kết phức tạp trở nên nhanh và trực quan hơn.

---

### 2.2. Các thành phần chính của Graph Database

#### 2.2.1. Nút (Node / Vertex)

- Đại diện cho các thực thể trong bài toán.
- Có thể gắn nhãn (label/type).
- Có thể chứa các thuộc tính (properties).
- Ví dụ: Người, Công ty, Sản phẩm, Tài khoản.

#### 2.2.2. Cạnh (Relationship / Edge)

- Biểu diễn mối quan hệ giữa các nút.
- Có hướng và có thể chứa thuộc tính.
- Ví dụ: `FRIEND`, `FOLLOW`, `WORKS_AT`, `ENROLL`.
- Là thành phần cốt lõi của Graph Database.

#### 2.2.3. Thuộc tính (Properties)

- Là các cặp khóa – giá trị (key–value).
- Có thể gắn cho cả node và relationship.
- Ví dụ: `name: "Alice"`, `age: 30`, `since: 2020`.

---

### 2.3. Đặc điểm của cơ sở dữ liệu đồ thị

- **Biểu diễn mối quan hệ trực quan**: Quan hệ được lưu trữ trực tiếp dưới dạng cạnh.
- **Hiệu năng cao với truy vấn nhiều bước**: Không cần thực hiện các phép JOIN phức tạp.
- **Mô hình dữ liệu linh hoạt**: Dễ dàng mở rộng mà không cần thay đổi schema cứng.
- **Tập trung vào mối quan hệ**: Phù hợp với các bài toán có dữ liệu liên kết dày đặc.

---

### 2.4. So sánh Graph Database và CSDL quan hệ

| Tiêu chí | Graph Database | CSDL quan hệ |
|--------|----------------|-------------|
| Mô hình dữ liệu | Đồ thị | Bảng |
| Biểu diễn quan hệ | Relationship | Khóa ngoại |
| Truy vấn quan hệ phức tạp | Duyệt trực tiếp | JOIN nhiều bảng |
| Hiệu năng | Cao, ổn định | Giảm mạnh khi JOIN nhiều |
| Mở rộng mô hình | Linh hoạt | Khó thay đổi |
| Bài toán phù hợp | Dữ liệu nhiều liên kết | Dữ liệu chuẩn hóa |

---

## 3. Mô hình dữ liệu đồ thị (Graph Data Model)

### 3.1. Mô hình Node – Edge

Mô hình Node – Edge là mô hình cơ bản của graph database, trong đó:

- **Node** đại diện cho thực thể.
- **Edge** đại diện cho mối quan hệ giữa các thực thể.

---

### 3.2. Mô hình Property Graph

**Property Graph** là mô hình dữ liệu đồ thị phổ biến nhất hiện nay, với các đặc điểm:

- Node có nhãn (label/type).
- Node có tập thuộc tính dạng key–value.
- Edge có tên quan hệ và có thể có thuộc tính.
- Edge có hướng.

---

### 3.3. Biểu diễn đồ thị tổng quát (Generic Graph Representation)

#### Biểu diễn Node

Node = (id, type, attributes)


- `id`: Định danh duy nhất.
- `type`: Loại hoặc nhãn của node.
- `attributes`: Tập thuộc tính key–value.

#### Biểu diễn Edge

Edge = (from, to, relation)


- `from`: Node nguồn.
- `to`: Node đích.
- `relation`: Loại quan hệ.

---

### 3.4. Ưu điểm của mô hình tổng quát

- Không phụ thuộc vào miền dữ liệu cụ thể.
- Dễ tái sử dụng và mở rộng.
- Phù hợp cho nghiên cứu và minh họa.
- Áp dụng cho nhiều bài toán thực tế khác nhau.

---

## 4. Công cụ và ngôn ngữ truy vấn

### 4.1. Neo4j

- Là hệ quản trị cơ sở dữ liệu đồ thị mã nguồn mở.
- Được phát triển bằng Java.
- Hỗ trợ đầy đủ mô hình Property Graph.
- Là một trong những Graph Database phổ biến nhất hiện nay.

---

### 4.2. Ngôn ngữ truy vấn Cypher

- Là ngôn ngữ truy vấn đồ thị được sử dụng trong Neo4j.
- Biểu diễn trực quan node và relationship.
- Dễ học, dễ sử dụng, phù hợp cho minh họa và nghiên cứu.

**Một số thao tác cơ bản trong Cypher:**

- `CREATE`: Tạo node và relationship.
- `MATCH`: Truy vấn theo mẫu đồ thị.
- `WHERE`: Lọc điều kiện.
- `RETURN`: Trả về kết quả.
- `DELETE`: Xóa dữ liệu.

---

## 5. Một số bài toán minh họa ứng dụng Graph Database

- Quản lý thư viện
- Mạng xã hội
- Quản lý sinh viên – môn học
- Hệ thống gợi ý
- Phát hiện gian lận(sẽ làm)

# Làm bài toán Phát hiện gian lận
