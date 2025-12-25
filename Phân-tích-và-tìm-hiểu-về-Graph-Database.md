# Cơ sở  lý thuyết
## 1. Tổng quan về Lý thuyết đồ thị (Graph Theory)
### 1.1. Khái niệm đồ thị   
Trong toán học và khoa học máy tính, đồ thị (Graph) là một cấu trúc dữ liệu cơ bản dùng để mô tả các đối tượng và mối quan hệ giữa chúng.   
Một đồ thị được định nghĩa hình thức như sau:
G = (V, E)   
Trong đó:
- **V (Vertices / Nodes)**: tập các đỉnh, đại diện cho các thực thể hoặc đối tượng.
- **E (Edges)**: tập các cạnh, biểu diễn mối quan hệ giữa các đỉnh.   
### 1.2. Các thành phần cơ bản của đồ thị   
Một đồ thị bao gồm các thành phần sau:   
**Đỉnh (Node / Vertex)**
- Đại diện cho một thực thể hoặc đối tượng trong hệ thống
- Có thể là người dùng, URL, tài liệu, địa điểm, sản phẩm,..
- Là đơn vị cơ bản nhất của đồ thị   
**Cạnh (Edge)**
- Biểu diễn mối quan hệ giữa hai đỉnh
- Có thể mang ý nghĩa logic, vật lý hoặc ngữ nghĩa
- Là yếu tố thể hiện sự liên kết trong đồ thị   
**Hướng của cạnh**
- **Cạnh có hướng**: có chiều từ đỉnh nguồn đến đỉnh đích
- **Cạnh vô hướng**: không phân biệt chiều   
**Trọng số (Weight – nếu có)**
- Biểu diễn chi phí, khoảng cách hoặc mức độ liên kết
- Thường dùng trong các bài toán tối ưu
### 1.3. Phân loại đồ thị   
Dựa trên các đặc điểm khác nhau, đồ thị được phân loại như sau:   
**Đồ thị vô hướng (Undirected Graph)**
- Cạnh không có hướng
- Ví dụ: quan hệ bạn bè   
**Đồ thị có hướng (Directed Graph)**
- Cạnh có hướng từ đỉnh nguồn đến đỉnh đích
- Ví dụ: liên kết giữa các URL
**Đồ thị có trọng số (Weighted Graph)**
- Mỗi cạnh có một trọng số
- Ví dụ: khoảng cách giữa các thành phố   
**Đồ thị đơn và đồ thị đa cạnh**
- **Đồ thị đơn (Simple Graph)**: không có cạnh trùng lặp
- **Đồ thị đa cạnh (Multigraph)**: cho phép nhiều cạnh giữa hai đỉnh  
## 2. Cơ sở dữ liệu đồ thị (Graph Database
### 2.1. Khái niệm cơ sở dữ liệu đồ thị   
**Cơ sở dữ liệu đồ thị (Graph Database)** là một loại hệ quản trị cơ sở dữ liệu được thiết kế để lưu trữ, quản lý và truy vấn dữ liệu dưới dạng đồ thị.   
Trong graph database, dữ liệu được biểu diễn thông qua:
- **Đỉnh (Node)**
- **Cạnh (Edge)</strong>**
- **Thuộc tính (Properties)**

### 2.2. Đặc điểm của cơ sở dữ liệu đồ thị   
Các đặc điểm chính của graph database bao gồm
- **Biểu diễn quan hệ một cách trực quan**   
Mối quan hệ được lưu trữ trực tiếp dưới dạng cạnh.
-** Hiệu năng cao khi truy vấn nhiều bước**   
Không cần thực hiện các phép JOIN phức tạp.
-** Mô hình dữ liệu linh hoạt**   
Dễ dàng mở rộng và thay đổi cấu trúc dữ liệu.
- **Tập trung vào mối quan hệ**   
Phù hợp với các bài toán liên kết dữ liệu dày đặc.
### 2.3 So sánh Graph Database và Cơ sở dữ liệu quan hệ
Tiêu chí | CSDL quan hệ (Relational Database) | Graph Database
-- | -- | --
Mô hình dữ liệu | Bảng (Table) | Đồ thị (Graph)
Đơn vị dữ liệu | Hàng (Row), Cột (Column) | Đỉnh (Node), Cạnh (Edge)
Biểu diễn quan hệ | Khóa ngoại (Foreign Key) | Cạnh (Relationship)
Truy vấn quan hệ phức tạp | Cần nhiều phép JOIN, hiệu năng giảm | Duyệt trực tiếp qua các cạnh, hiệu quả cao
Hiệu năng khi dữ liệu liên kết nhiều | Giảm mạnh khi số bảng và JOIN tăng | Ổn định, không phụ thuộc độ sâu quan hệ
Khả năng mở rộng mô hình | Khó, cần thay đổi cấu trúc bảng | Dễ, chỉ cần thêm node/edge
Tính linh hoạt | Thấp, phụ thuộc schema cứng | Cao, mô hình linh hoạt
Bài toán phù hợp | Dữ liệu có cấu trúc chặt chẽ, ít quan hệ | Dữ liệu nhiều mối quan hệ phức tạp

## 3. Mô hình dữ liệu đồ thị (Graph Data Model)
### 3.1. Mô hình Node – Edge   
Mô hình **Node – Edge** là mô hình cơ bản nhất của graph database:
- Node: đại diện cho thực thể
- Edge: đại diện cho mối quan hệ giữa các thực thể
### 3.2. Mô hình Property Graph   
**Property Graph** là mô hình dữ liệu đồ thị phổ biến nhất hiện nay.   
Đặc điểm của mô hình:
- Node có thể chứa tập thuộc tính dạng key–value
- Edge cũng có thể chứa thuộc tính
- Node có nhãn (label/type)
- Edge có tên quan hệ (relation/type)
### 3.3. Biểu diễn đồ thị tổng quát (Generic Graph Representation)   
**Biểu diễn Node**
```
Node = (id, type, attributes)

```
- id: định danh duy nhất
- type: loại hoặc nhãn của node
- attributes: tập thuộc tính key–value   
**Biểu diễn Edge**
```
Edge = (from, to, relation)


```
- from: node nguồn
- to: node đích
- relation: loại quan hệ
### 3.4. Ưu điểm của mô hình tổng quát
- Không phụ thuộc vào miền dữ liệu cụ thể
- Dễ tái sử dụng và mở rộng
- Phù hợp cho nghiên cứu và minh họa
- Áp dụng được cho nhiều bài toán thực tế