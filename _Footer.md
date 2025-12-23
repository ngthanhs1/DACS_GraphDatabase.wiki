1.Graph database (Cơ sở dữ liệu đồ thị) là một hệ quản trị cơ sở dữ liệu sử dụng cấu trúc đồ thị, bao gồm các nút (nodes/vertices) và các cạnh (edges/relationshipa), để lưu trữ và biểu diễn dữ liệu.

2. Các thành phần chính của Graph database 2.1Nút (Nodes/Vertices):
- Đại diện cho các thực thể 
- ví dụ: người,côngty,sản phẩm, tài khoản.
- Có thể gắn nhãn (label)
- Có thể chứa thuộc tính

2.2Cạnh (Edges/Relationships):
- Biểu thị mối quan hệ giữa các nút 
- ví dụ: "là bạn của", "đã mua", "báo cáo cho"
- có thể có hướng và thuộc tính.- Ví dụ: "FOLLOW", "FRIEND", "WORKS_AT".
->Là thành phần cốt lõi của Graph Database

2.3Thuộc tính (Properties): 
- Các cặp khóa-giá trị (key-value) gắn cho cả nút và cạnh để mô tả chi tiết. 
- Ví dụ: Nút Người có thuộc tính name: "Alice" và age: 30; Cạnh "FRIEND" có thuộc tính since: 2020. 

3.So sánh Graph Database với CSDL quan hệ
_________________________________________________________________________________________
Tiêu chí                   |   Graph Database                      |   CSDL quan hệ   
---------------------------|---------------------------------------|---------------------                           
Mô hình dữ liệu            |  Đồ thị                               |   Bảng           
---------------------------|---------------------------------------|---------------------
Quan hệ                    |  Lưu trữ trục tiếp bằng Relationship  |   Khóa ngoại      
---------------------------|---------------------------------------|---------------------
Truy vấn quan hệ phức tạp  |  Duyệt trực tiếp                      |   JOIN nhiều bảng   
---------------------------|---------------------------------------|---------------------
Hiệu năng                  |  Cao, ổn định                         |   Giảm mạnh
---------------------------|---------------------------------------|---------------------
Bài toán phù hợp           | Dữ liệu nhiều liên kết                |   Dữ liệu chuẩn hóa
___________________________|_______________________________________|_____________________

4. Công cụ
4.1 Neo4j

+Là 1 cơ sở dữ liệu đồ thị mã nguồn mở

+ viết bằng Java

+Là 1 triển khai cơ sở dữ liệu đồ thị hoàn thiện

+Là cơ sở dữ liệu đồ họa nổi tiếng nhất hiện tại

4.2 Ngôn ngữ truy vấn Graph Database

+ Cypher – ngôn ngữ truy vấn phổ biến

+ Được sử dụng hệ quản trị Neo4j.

+ Biểu diễn rõ ràng node và relationship

+ Dễ học, dễ sử dụng

+ Phù hợp cho mục đích minh họa và nghiên cứu


- Các thao tác cơ bản

CREATE: Tạo node và relationship

MATCH: Truy vấn mẫu đồ thị

WHERE: Lọc điều kiện

RETURN: Trả về kết quả

DELETE: Xóa dữ liệu

5. Minh họa bài toán cụ thể
- Quản lý thư viện
- Mạng xã hội
- Quản lý sinh viên – môn học
- Phát hiện gian lận

