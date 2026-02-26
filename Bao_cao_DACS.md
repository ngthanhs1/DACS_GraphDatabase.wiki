# BÁO CÁO ĐỒ ÁN

**Tên đề tài**: Xây dựng và tìm hiểu CSDL đồ thị và minh họa cho bài toán cụ thể (Phát hiện gian lận/phishing)

**Môn học**: Đảm bảo an toàn cơ sở dữ liệu (DACS)

**Công nghệ**: Spring Boot (Java), Neo4j, HTML/CSS/JS (D3.js)

> Ghi chú: File này được soạn theo Markdown để dễ copy sang Word. Các sơ đồ dùng Mermaid có thể (1) dán vào công cụ render Mermaid để xuất PNG/SVG, hoặc (2) giữ nguyên nếu bạn dùng Word + plugin hỗ trợ.

---

## MỤC LỤC

- [LỜI MỞ ĐẦU](#lời-mở-đầu)
- [CHƯƠNG 1: CƠ SỞ LÝ THUYẾT](#chương-1-cơ-sở-lý-thuyết)
  - [1.1 Lý thuyết đồ thị (Graph Theory)](#11-lý-thuyết-đồ-thị-graph-theory)
  - [1.2 Cơ sở dữ liệu đồ thị (Graph Database)](#12-cơ-sở-dữ-liệu-đồ-thị-graph-database)
  - [1.3 Neo4j và ngôn ngữ Cypher](#13-neo4j-và-ngôn-ngữ-cypher)
  - [1.4 So sánh mô hình ER và mô hình Graph](#14-so-sánh-mô-hình-er-và-mô-hình-graph)
- [CHƯƠNG 2: PHÂN TÍCH BÀI TOÁN MINH HỌA](#chương-2-phân-tích-bài-toán-minh-họa)
- [CHƯƠNG 3: PHÂN TÍCH HỆ THỐNG](#chương-3-phân-tích-hệ-thống)
- [CHƯƠNG 4: THIẾT KẾ HỆ THỐNG](#chương-4-thiết-kế-hệ-thống)
- [CHƯƠNG 5: XÂY DỰNG VÀ CÀI ĐẶT HỆ THỐNG](#chương-5-xây-dựng-và-cài-đặt-hệ-thống)
- [CHƯƠNG 6: PHÂN TÍCH VÀ ĐÁNH GIÁ](#chương-6-phân-tích-và-đánh-giá)
- [CHƯƠNG 7: THỰC NGHIỆM HỆ THỐNG](#chương-7-thực-nghiệm-hệ-thống)
- [KẾT LUẬN](#kết-luận)
- [TÀI LIỆU THAM KHẢO](#tài-liệu-tham-khảo)
- [PHỤ LỤC](#phụ-lục)

---

## DANH MỤC TỪ VIẾT TẮT

- **API**: Application Programming Interface
- **RDBMS**: Relational Database Management System
- **Graph DB**: Graph Database
- **UI/UX**: User Interface / User Experience
- **ACID**: Atomicity, Consistency, Isolation, Durability
- **D3.js**: Data-Driven Documents (thư viện trực quan hóa)
- **Triad**: cấu trúc tam giác Email–URL–IP (ngữ cảnh tối thiểu trong đồ án)

---

## LỜI MỞ ĐẦU

Trong thời đại số hóa, dữ liệu ngày càng có tính **liên kết** (relationship) cao: hành vi người dùng, tương tác hệ thống, luồng truy cập, chuỗi sự kiện… thường tạo thành một mạng lưới quan hệ phức tạp. Với các hệ quản trị CSDL quan hệ (RDBMS), việc truy vấn các quan hệ nhiều bước (multi-hop) thường phải dựa vào nhiều phép nối (JOIN) và bảng trung gian, khiến câu truy vấn dài, khó bảo trì và có thể suy giảm hiệu năng khi số bước liên kết tăng.

Nhận thấy đặc thù của các bài toán như phát hiện gian lận/phishing là “quan hệ là trung tâm”, nhóm chúng em lựa chọn tiếp cận bằng **CSDL đồ thị (Graph Database)**. Trong đồ án này, nhóm xây dựng một hệ thống minh họa dựa trên Neo4j, mô hình hóa và phân tích chuỗi liên kết **Email – URL – IPAddress**. Trên nền đồ thị đó, hệ thống thực hiện:
- Ingest dữ liệu (tạo node/relationship) theo các kịch bản demo.
- Phân tích rủi ro theo luật (rule-based) để gán điểm `riskScore` và nhãn `verdict`.
- Trực quan hóa đồ thị bằng D3.js để người dùng quan sát, lọc và xem chi tiết.

Mục tiêu của đồ án:
1) Tìm hiểu cơ sở lý thuyết về đồ thị, Graph Database và Neo4j/Cypher.
2) Xây dựng mô hình dữ liệu đồ thị phù hợp cho bài toán minh họa (Email–URL–IP).
3) Minh họa truy vấn theo pattern (shared URL/shared IP/triad) và giải thích “vì sao đáng nghi” dựa trên cấu trúc liên kết.
4) Hiện thực hóa ứng dụng demo end-to-end (backend API + giao diện trực quan).

Phạm vi và giả định:
- Hệ thống là **demo học tập**, tập trung vào mô hình hóa và truy vấn pattern trên đồ thị; không nhằm thay thế hệ thống phát hiện gian lận thực tế.
- Thuật toán chấm điểm dạng rule-based được thiết kế để trực quan hóa và minh họa (không phải ML).
- Để tránh kết luận khi thiếu ngữ cảnh, hệ thống áp dụng nguyên tắc **triad-gating**: nếu một Email/URL/IP chưa tham gia đủ tam giác Email–URL–IP thì gán `verdict=UNKNOWN` và `riskScore=0` trong API phân tích tổng quan.

Bố cục báo cáo gồm 7 chương theo yêu cầu: (1) Cơ sở lý thuyết, (2) Phân tích bài toán minh họa, (3) Phân tích hệ thống, (4) Thiết kế hệ thống, (5) Xây dựng và cài đặt, (6) Phân tích và đánh giá, (7) Thực nghiệm hệ thống. Phần kết luận tổng hợp kết quả đạt được và hướng phát triển.

---

## CHƯƠNG 1: CƠ SỞ LÝ THUYẾT

### 1.1 Lý thuyết đồ thị (Graph Theory)

#### 1.1.1 Khái niệm đồ thị

Trong toán học và khoa học máy tính, **đồ thị (Graph)** là cấu trúc dùng để mô hình hóa các đối tượng và mối quan hệ giữa chúng. Đồ thị xuất hiện trong nhiều lĩnh vực: mạng máy tính (kết nối thiết bị), mạng xã hội (quan hệ bạn bè), bài toán tìm đường (Dijkstra), và trong cơ sở dữ liệu (biểu diễn dữ liệu liên kết).

Một đồ thị thường được biểu diễn dưới dạng:

$$G = (V, E)$$

Trong đó:
- $V$ (Vertices/Nodes): tập các **đỉnh**, đại diện cho các thực thể/đối tượng.
- $E$ (Edges): tập các **cạnh**, biểu diễn quan hệ giữa các đỉnh.

> **Minh họa (hình tự vẽ)**: Bạn có thể chèn một hình bất kỳ mô tả vài đỉnh và cạnh, ví dụ 5 đỉnh và các cạnh nối.

#### 1.1.2 Đỉnh (Node) và Cạnh (Edge)

**Đỉnh (Node/Vertex)**
- Đại diện cho một thực thể độc lập trong hệ thống.
- Có thể mang thuộc tính (ví dụ: ID, tên, loại...).
- Là đơn vị cơ bản của đồ thị.

**Cạnh (Edge)**
- Biểu diễn mối quan hệ giữa hai đỉnh.
- Quan hệ có thể mang ý nghĩa logic/vật lý/ngữ nghĩa.
- Tùy mô hình, cạnh có thể có trọng số hoặc thuộc tính bổ sung.

#### 1.1.3 Đồ thị có hướng và vô hướng

**Đồ thị có hướng (Directed Graph)**
- Cạnh có chiều từ đỉnh nguồn đến đỉnh đích.
- Ví dụ: liên kết giữa các trang web (A trỏ đến B).

**Đồ thị vô hướng (Undirected Graph)**
- Cạnh không có chiều, biểu diễn quan hệ đối xứng.
- Ví dụ: quan hệ bạn bè (A là bạn B và B là bạn A).

Trong Neo4j, relationship thường là **có hướng**, điều này giúp mô hình hóa luồng/quan hệ rõ ràng (ví dụ Email **CONTAINS_LINK** tới URL).

#### 1.1.4 Đồ thị có trọng số

Trong đồ thị có trọng số, mỗi cạnh được gán một giá trị số (trọng số) đại diện cho chi phí, khoảng cách hoặc cường độ liên kết. Trọng số được dùng trong các bài toán tối ưu như tìm đường đi ngắn.

Trong đồ án này, mô hình minh họa tập trung vào **structure/pattern** hơn là tối ưu đường đi theo trọng số, nên không triển khai trọng số.

#### 1.1.5 Biểu diễn đồ thị trong máy tính

Khi hiện thực hóa đồ thị trong chương trình, có hai cách biểu diễn phổ biến:

1) **Ma trận kề (Adjacency Matrix)**
- Dùng một ma trận $|V| \times |V|$.
- Phù hợp khi đồ thị dày đặc (nhiều cạnh).
- Tốn bộ nhớ $O(|V|^2)$.

2) **Danh sách kề (Adjacency List)**
- Với mỗi đỉnh, lưu danh sách các đỉnh kề (hoặc các cạnh kề).
- Phù hợp khi đồ thị thưa (sparse), phổ biến trong thực tế.
- Tốn bộ nhớ xấp xỉ $O(|V| + |E|)$.

Trong Graph Database, quan hệ được lưu trữ như “cạnh” có thể duyệt trực tiếp; do đó các truy vấn dạng truy vết nhiều bước (multi-hop) thường được tối ưu tốt.

#### 1.1.6 Duyệt đồ thị (Traversal) và truy vết multi-hop

**Traversal** là thao tác đi từ một node sang các node lân cận theo cạnh. Đây là thao tác nền tảng cho nhiều bài toán:
- Truy vết đường đi (path/trail)
- Tìm các node liên quan trong N bước (k-hop neighborhood)
- Phát hiện các cụm/chiến dịch (campaign/community)

Trong đồ án, các truy vết điển hình là:
- Email → URL (email chứa link)
- Email → IP (email gửi từ IP)
- Email → URL → IP (chuỗi liên kết hoàn chỉnh, gọi là **triad/tam giác** trong báo cáo)

#### 1.1.7 Một số chỉ số đồ thị cơ bản (phục vụ bài toán gian lận)

Một số chỉ số đơn giản nhưng hữu ích khi phân tích gian lận/phishing:
- **Degree**: số cạnh vào/ra của node. Node có degree lớn (hub) có thể là IP/URL dùng chung.
- **Shared pattern**: một URL được nhiều email trỏ tới (shared URL), một IP được nhiều email sử dụng (shared IP).
- **Subgraph / motif**: mẫu con lặp lại; trong đồ án là motif tam giác Email–URL–IP.

Các chỉ số nâng cao (định hướng mở rộng): PageRank, betweenness/closenness centrality, community detection.

---

### 1.2 Cơ sở dữ liệu đồ thị (Graph Database)

#### 1.2.1 Khái niệm Graph Database

**Graph Database** là hệ quản trị cơ sở dữ liệu sử dụng cấu trúc đồ thị để lưu trữ và biểu diễn dữ liệu. Dữ liệu được mô hình hóa bởi:
- **Node**: thực thể
- **Relationship/Edge**: quan hệ
- **Properties**: thuộc tính key–value gắn trên node/relationship

Khác với RDBMS, graph database lưu trữ quan hệ như một cấu trúc liên kết trực tiếp, giúp truy vấn theo quan hệ nhiều bước trở nên tự nhiên hơn.

#### 1.2.2 Mô hình Property Graph

**Property Graph** là mô hình phổ biến (Neo4j sử dụng) với đặc điểm:
- Node có **label** (ví dụ `:Email`, `:URL`).
- Node/relationship có **properties** dạng key–value.
- Relationship có **type** (ví dụ `CONTAINS_LINK`, `SENT_FROM`) và **hướng**.

> Minh họa: Bạn có thể chèn hình/đồ thị thể hiện node (Email/URL/IP) và relationship.

#### 1.2.3 Node – Relationship – Property

- **Node**: đối tượng chính, có định danh và thuộc tính.
- **Relationship**: kết nối giữa node, thường có hướng, có type.
- **Property**: dữ liệu bổ trợ (string/number/boolean/list...).

#### 1.2.4 Ưu điểm của Graph Database

- **Hiệu quả cho truy vấn theo quan hệ (traversal)**: đặc biệt khi cần truy vấn multi-hop.
- **Linh hoạt khi mở rộng mô hình**: thêm node/relationship mới ít ảnh hưởng schema.
- **Trực quan hóa tốt**: dễ minh họa và giải thích.

Hạn chế:
- Không phải lúc nào cũng tối ưu cho các truy vấn tổng hợp thuần bảng (aggregate đơn giản) hay các workload OLTP truyền thống.

#### 1.2.5 Graph Database và yêu cầu bài toán “quan hệ là trung tâm”

Đối với bài toán gian lận/phishing, giá trị thường không nằm ở thuộc tính đơn lẻ của một thực thể (một email “lạ”), mà nằm ở:
- Thực thể đó liên kết tới ai/cái gì.
- Tần suất dùng chung của hạ tầng (shared IP/shared URL).
- Cấu trúc lặp lại theo chiến dịch.

Do đó, Graph Database phù hợp để mô hình hóa và truy vấn dạng “pattern query”, “truy vết” và “phân cụm”.

---

### 1.3 Neo4j và ngôn ngữ Cypher

#### 1.3.1 Giới thiệu Neo4j

Neo4j là hệ quản trị cơ sở dữ liệu đồ thị phổ biến, hỗ trợ mô hình Property Graph và cung cấp ngôn ngữ truy vấn Cypher. Neo4j tối ưu hóa việc duyệt cạnh (traversal) và hỗ trợ giao dịch ACID.

Trong Neo4j, dữ liệu được tổ chức theo:
- **Label** cho node (ví dụ `Email`, `URL`, `IPAddress`).
- **Relationship type** cho cạnh (ví dụ `CONTAINS_LINK`, `SENT_FROM`, `HOSTED_BY`).
- **Properties** key–value (ví dụ `value`, `riskScore`, `verdict`).

Các thực hành tốt cho tính nhất quán dữ liệu (định hướng triển khai):
- Chuẩn hóa định danh node (ID theo prefix như `Email:<value>`).
- Sử dụng `MERGE` để tránh tạo trùng.
- (Tùy chọn) tạo constraint/unique index cho `id` nếu triển khai production.

#### 1.3.2 Các lệnh Cypher cơ bản

- `CREATE`: tạo node/relationship.
- `MERGE`: tạo nếu chưa có (tránh trùng).
- `MATCH`: truy vấn theo pattern.
- `WHERE`: lọc điều kiện.
- `RETURN`: trả kết quả.
- `SET`: cập nhật property.
- `DELETE`/`DETACH DELETE`: xóa.

Ví dụ tạo dữ liệu (tóm tắt theo mô hình đồ án):

```cypher
MERGE (e:Email {id: 'Email:' + $email, value: $email})
MERGE (u:URL {id: 'URL:' + $url, value: $url})
MERGE (i:IPAddress {id: 'IPAddress:' + $ip, value: $ip})
MERGE (e)-[:CONTAINS_LINK]->(u)
MERGE (e)-[:SENT_FROM]->(i)
MERGE (u)-[:HOSTED_BY]->(i);
```

#### 1.3.3 Truy vấn theo pattern

Cypher cho phép mô tả trực quan pattern cần tìm. Ví dụ truy vết chuỗi **Email → URL → IP**:

```cypher
MATCH (e:Email)-[:CONTAINS_LINK]->(u:URL)-[:HOSTED_BY]->(i:IPAddress)
RETURN e.value AS email, u.value AS url, i.value AS ip;
```

Ví dụ phát hiện **shared URL**:

```cypher
MATCH (u:URL)<-[:CONTAINS_LINK]-(e:Email)
RETURN u.value, count(DISTINCT e) AS emailCount
ORDER BY emailCount DESC;
```

---

### 1.4 So sánh mô hình ER và mô hình Graph

#### 1.4.1 Mô hình ER trong CSDL quan hệ

**Mô hình ER (Entity–Relationship)** mô tả dữ liệu ở mức khái niệm bằng thực thể, thuộc tính và mối quan hệ. Khi triển khai sang RDBMS, các quan hệ N–N thường cần bảng trung gian.

**Các thành phần và ký hiệu cơ bản** (theo mô tả khái quát):
- Entity: hình chữ nhật → bảng.
- Attribute: hình oval → cột.
- Relationship: hình thoi → thường được hiện thực bằng khóa ngoại hoặc bảng trung gian.

**Quy tắc ánh xạ sang CSDL quan hệ (Implementation Mapping)**
- Entity → Table
- Attribute → Column
- Relationship 1–N → FK đặt ở phía N
- Relationship N–N → Table trung gian (join table) gồm 2 FK

> Với bài toán đồ án (Email–URL–IP), quan hệ thường là N–N, do đó nếu ở RDBMS sẽ cần nhiều join table.

#### 1.4.2 Mô hình Graph tương đương

Trong mô hình Graph (Property Graph):
- `Email`, `URL`, `IPAddress` là node.
- Quan hệ là relationship có hướng:
  - `(:Email)-[:CONTAINS_LINK]->(:URL)`
  - `(:Email)-[:SENT_FROM]->(:IPAddress)`
  - `(:URL)-[:HOSTED_BY]->(:IPAddress)`

Sơ đồ minh họa:

```mermaid
flowchart LR
  E[(:Email)] -->|CONTAINS_LINK| U[(:URL)]
  E -->|SENT_FROM| I[(:IPAddress)]
  U -->|HOSTED_BY| I
```

#### 1.4.3 Nhận xét và so sánh

- Ở RDBMS, truy vấn multi-hop thường cần nhiều JOIN → kế hoạch truy vấn phức tạp và có thể tạo nhiều dữ liệu trung gian.
- Ở Graph DB, truy vấn pattern được mô tả trực tiếp và duyệt theo cạnh.

Phần so sánh hiệu năng lý thuyết JOIN vs traversal được trình bày chi tiết ở Chương 6.

---

## CHƯƠNG 2: PHÂN TÍCH BÀI TOÁN MINH HỌA

### 2.1 Giới thiệu bài toán phát hiện gian lận/phishing

Phishing/scam thường không chỉ đến từ một dấu hiệu đơn lẻ (một URL lạ, một email lạ), mà thể hiện qua **chuỗi liên kết hành vi** và **tần suất dùng chung** trong một mạng lưới: nhiều email trỏ cùng URL (campaign), nhiều email xuất phát từ cùng IP (hạ tầng gửi), nhiều URL cùng host trên một IP (hub hosting).

Đồ án chọn mô hình tối giản Email–URL–IP để:
- Dễ minh họa quan hệ và pattern.
- Dễ trình bày ưu thế graph traversal.
- Dễ mở rộng về sau.

#### 2.1.1 Động cơ lựa chọn bài toán

Trong thực tế, một chiến dịch phishing có thể có nhiều biến thể: thay đổi email gửi, thay đổi URL, thay đổi hạ tầng IP/hosting. Khi nhìn từng thực thể riêng lẻ, rất khó kết luận. Tuy nhiên, nếu nhìn trên “bản đồ liên kết”, ta có thể thấy các dấu hiệu:
- Nhiều Email cùng trỏ về một URL (campaign phát tán).
- Nhiều Email cùng gửi từ một IP (hạ tầng spam/botnet).
- Nhiều URL cùng host trên một IP (hosting hub).

Đây là lý do nhóm chúng em chọn Graph Database: truy vấn và giải thích các liên kết sẽ trực quan hơn.

#### 2.1.2 Phạm vi bài toán trong đồ án

Phạm vi đồ án được giới hạn để phục vụ mục tiêu học tập và demo:
- Chỉ mô hình hóa 3 loại node: `Email`, `URL`, `IPAddress`.
- Chỉ mô hình hóa 3 loại relationship: `CONTAINS_LINK`, `SENT_FROM`, `HOSTED_BY`.
- Thuật toán phân tích rủi ro là rule-based (không dùng ML).

Các mở rộng (ngoài phạm vi hiện tại) sẽ được đề xuất ở phần hướng phát triển.

#### 2.1.3 Dữ liệu đầu vào và giả định

Dữ liệu đầu vào được nhập qua API (dạng demo), gồm các chuỗi:
- Email: ví dụ `scam@test.com`
- URL: ví dụ `http://fake-bank.com`
- IP: ví dụ `192.168.1.10`

Hệ thống chuẩn hóa định danh theo quy ước:
- `Email:<value>`
- `URL:<value>`
- `IPAddress:<value>`

Mục tiêu của quy ước này là tránh trùng node khi ingest và làm rõ “một thực thể – một node”.

### 2.2 Phân tích yêu cầu hệ thống

#### 2.2.1 Yêu cầu chức năng

1) **Ingest dữ liệu**
- Tạo graph đầy đủ: `GET/POST /api/graph/link?email=...&url=...&ip=...`
- Tạo graph từng phần: `GET /api/graph/link-partial?email=...&url=...&ip=...`

2) **Phân tích rủi ro (rule-based)**
- Chạy phân tích tổng quan và cập nhật node: `GET /api/graph/analyze`

Ngoài ra, hệ thống còn có nhóm API phân tích chi tiết theo từng loại node:
- `GET /api/graph/analysis/email-risk`
- `GET /api/graph/analysis/url-risk`
- `GET /api/graph/analysis/ip-risk`

Ghi chú: nhóm `/api/graph/analyze` dùng quy ước `verdict` (SAFE/SUSPICIOUS/FRAUD/UNKNOWN) và áp dụng triad-gating; nhóm `/api/graph/analysis/*` trả về các trường `riskLevel`, `indicators` và nhãn verdict tiếng Việt phục vụ phân tích chi tiết.

3) **Cung cấp dữ liệu cho trực quan hóa**
- Lấy dữ liệu graph: `GET /api/graph/full`
- (Tùy chọn theo UI) Lưu layout sau kéo thả: `POST /api/graph/layout/save`

4) **Báo cáo/tổng hợp**
- Trang report hiển thị thống kê verdict/score và xuất CSV/in.

#### 2.2.2 Yêu cầu phi chức năng

- Dễ triển khai demo, dễ thao tác.
- Cấu hình kết nối Neo4j qua biến môi trường (tránh lộ mật khẩu).
- Tính nhất quán dữ liệu: tránh tạo node/relationship trùng (sử dụng `MERGE`).
- Tránh lộ thông tin nhạy cảm: cấu hình Neo4j bằng biến môi trường.
- Khả năng quan sát: có endpoint health check và report để dễ demo.

### 2.3 Xác định thực thể và mối quan hệ

#### 2.3.1 Thực thể Email
- Ý nghĩa: điểm khởi đầu của kịch bản.
- Định danh: `Email:<value>`.

#### 2.3.2 Thực thể URL
- Ý nghĩa: liên kết xuất hiện trong email.
- Định danh: `URL:<value>`.

#### 2.3.3 Thực thể IPAddress
- Ý nghĩa: hạ tầng gửi/host.
- Định danh: `IPAddress:<value>`.

#### 2.3.4 Các loại Relationship
- `CONTAINS_LINK`: Email chứa URL
- `SENT_FROM`: Email gửi từ IP
- `HOSTED_BY`: URL host trên IP

### 2.4 Mô hình nghiệp vụ tổng quát (Flow)

**Flow tổng quát**:
1) Thêm dữ liệu (tạo node/relationship)
2) Chạy phân tích (`/api/graph/analyze`) → cập nhật `riskScore` + `verdict`
3) UI hiển thị graph và report

Sơ đồ luồng tổng quát:

```mermaid
flowchart LR
  U[User] -->|Nhập email/url/ip| FE[Frontend (D3/Report)]
  FE -->|/api/graph/link*| BE[Spring Boot API]
  BE -->|Cypher (MERGE/MATCH)| DB[(Neo4j)]
  FE -->|/api/graph/analyze| BE
  FE -->|/api/graph/full| BE
```

**Nguyên tắc quan trọng (khớp code)**:
- Một thực thể được xem là có ngữ cảnh tối thiểu khi tham gia đủ **triad (tam giác Email–URL–IP)**.
- Nếu chưa đủ triad: hệ thống giữ `verdict=UNKNOWN`, `riskScore=0` để tránh kết luận khi thiếu ngữ cảnh.

#### 2.4.1 Tiêu chí “đủ ngữ cảnh” (triad)

Trong hệ thống, một Email được xem là có triad khi tồn tại đồng thời:
- `(:Email)-[:CONTAINS_LINK]->(:URL)`
- `(:Email)-[:SENT_FROM]->(:IPAddress)`
- `(:URL)-[:HOSTED_BY]->(:IPAddress)` với cùng IPAddress ở hai nhánh

Triad giúp đảm bảo “chuỗi hành vi” hoàn chỉnh Email → URL → IP và tránh việc gán nhãn khi chỉ có dữ liệu rời rạc.

---

## CHƯƠNG 3: PHÂN TÍCH HỆ THỐNG

### 3.1 Xác định Actor

- **Người dùng (User)**: nhập dữ liệu demo, chạy phân tích, xem trực quan hóa.

### 3.2 Biểu đồ Use Case

Các use case chính:
- UC1: Thêm dữ liệu vào Graph
- UC2: Chạy phân tích rủi ro
- UC3: Xem đồ thị trực quan
- UC4: Lọc dữ liệu
- UC5: Xem chi tiết node
- UC6 (tùy chọn): Lưu layout sau kéo thả

Minh họa (dạng sơ đồ chức năng):

```mermaid
flowchart TB
  User((User))
  UC1[UC1: Ingest dữ liệu]
  UC2[UC2: Analyze rủi ro]
  UC3[UC3: Xem graph]
  UC4[UC4: Filter theo type/verdict]
  UC5[UC5: Xem chi tiết node]
  UC6[UC6: Lưu layout]

  User --> UC1
  User --> UC2
  User --> UC3
  User --> UC4
  User --> UC5
  User --> UC6
```

#### 3.2.1 User stories (tóm tắt)

- US1: Là người dùng, tôi muốn nhập Email/URL/IP nhanh để tạo đồ thị demo.
- US2: Tôi muốn chạy phân tích để node đổi màu và có verdict/score.
- US3: Tôi muốn lọc để tập trung vào các node đáng nghi.
- US4: Tôi muốn bấm vào node để xem lý do/quan hệ liên quan.
- US5: Tôi muốn lưu bố cục sau kéo thả để lần sau mở lại giữ nguyên.

### 3.3 Mô tả chi tiết Use Case

#### 3.3.1 UC1 – Thêm dữ liệu vào Graph

**Mục tiêu**: tạo node/relationship trong Neo4j.

**Luồng chính**:
- Cách 1: gọi `/api/graph/link` với đủ `email,url,ip`.
- Cách 2: gọi `/api/graph/link-partial` với 1–3 tham số.

**Kết quả**:
- Node/relationship được tạo bằng `MERGE`.

#### 3.3.2 UC2 – Chạy phân tích rủi ro

**Mục tiêu**: tính `riskScore` và `verdict`, cập nhật ngược vào Neo4j.

**Luồng chính**:
- Gọi `GET /api/graph/analyze`.

**Kết quả**:
- Node đủ triad được gán SAFE/SUSPICIOUS/FRAUD.
- Node chưa đủ triad giữ UNKNOWN.

#### 3.3.3 UC3 – Xem đồ thị trực quan

**Mục tiêu**: hiển thị graph trên UI.

**Luồng chính**:
- UI gọi `GET /api/graph/full` lấy `nodes` + `links`.
- D3 render force-directed graph.

#### 3.3.4 UC4 – Lọc dữ liệu

**Mục tiêu**: tập trung vào subset theo type/verdict.

**Luồng chính**:
- Người dùng bật/tắt filter (Email/URL/IP và SAFE/SUSPICIOUS/FRAUD/UNKNOWN).

#### 3.3.5 UC5 – Xem chi tiết node

**Mục tiêu**: xem thông tin node và lý do.

**Luồng chính**:
- Hover/click node → panel hiển thị `id`, `type`, `verdict`, `riskScore` và “reasons” suy ra từ quan hệ.

#### 3.3.6 UC6 – Lưu layout sau kéo thả

**Mục tiêu**: lưu vị trí node kéo thả.

**Luồng chính**:
- UI gửi `POST /api/graph/layout/save` với danh sách `{id, x, y}`.
- Backend lưu `layoutX/layoutY` lên node.

### 3.4 Biểu đồ Sequence

#### 3.4.1 Sequence: Ingest (tạo dữ liệu)

```mermaid
sequenceDiagram
  actor User
  participant FE as Frontend
  participant API as GraphController
  participant SVC as GraphQueryService
  participant DB as Neo4j

  User->>FE: Nhập email/url/ip
  FE->>API: /api/graph/link hoặc /api/graph/link-partial
  API->>SVC: linkEmailUrlIp(...) / linkPartial(...)
  SVC->>DB: Cypher MERGE nodes + relationships
  DB-->>SVC: OK
  SVC-->>API: OK
  API-->>FE: Response
```

#### 3.4.2 Sequence: Analyze (chấm điểm + gán nhãn)

```mermaid
sequenceDiagram
  actor User
  participant FE as Frontend
  participant API as GraphController
  participant SVC as GraphQueryService
  participant DB as Neo4j

  User->>FE: Bấm Analyze
  FE->>API: GET /api/graph/analyze
  API->>SVC: analyzeRisk()
  SVC->>DB: MATCH/OPTIONAL MATCH + tính score
  SVC->>DB: SET riskScore, verdict
  DB-->>SVC: Updated
  SVC-->>API: Danh sách Email kết quả
  API-->>FE: JSON
  FE->>API: GET /api/graph/full
  API-->>FE: nodes + links (đã có verdict/score)
```

---

## CHƯƠNG 4: THIẾT KẾ HỆ THỐNG

### 4.1 Kiến trúc tổng thể

Kiến trúc 3 tầng:
- **Frontend**: HTML/CSS/JS + D3.js (render graph, filter, report)
- **Backend**: Spring Boot REST API
- **Database**: Neo4j Graph DB

#### 4.1.1 Sơ đồ kiến trúc (minh họa)

```mermaid
flowchart LR
  subgraph Client
    UI[Index/Report (D3.js)]
  end

  subgraph Server
    API[Spring Boot REST API]
    SVC[Service: GraphQueryService]
  end

  DB[(Neo4j)]

  UI <--> |HTTP JSON| API
  API --> SVC
  SVC <--> |Bolt + Cypher| DB
```

#### 4.1.2 Nguyên tắc thiết kế

- Đảm bảo dữ liệu không trùng: dùng `MERGE` khi ingest.
- Định danh thống nhất theo prefix (`Email:`, `URL:`, `IPAddress:`) để liên kết ổn định.
- Tách bạch:
  - API tổng quan phục vụ UI graph: `/api/graph/full`, `/api/graph/analyze`.
  - API phân tích chi tiết phục vụ báo cáo/diễn giải: `/api/graph/analysis/*`.

### 4.2 Thiết kế mô hình dữ liệu đồ thị

#### 4.2.1 Thiết kế Node

- Email node: label `Email`, properties: `id`, `value`, `riskScore`, `verdict`, (tùy chọn `layoutX/layoutY`)
- URL node: label `URL`
- IP node: label `IPAddress`

Trong triển khai hiện tại, `riskScore` và `verdict` là properties được cập nhật bởi API phân tích tổng quan `GET /api/graph/analyze`.
`layoutX/layoutY` được dùng để lưu vị trí node sau kéo thả trên UI (nếu người dùng bấm lưu).

Định danh duy nhất:
- `Email:<value>`
- `URL:<value>`
- `IPAddress:<value>`

#### 4.2.2 Thiết kế Relationship

- `CONTAINS_LINK` (Email → URL)
- `SENT_FROM` (Email → IP)
- `HOSTED_BY` (URL → IP)

#### 4.2.3 Sơ đồ Graph tổng thể

```mermaid
flowchart LR
  E[Email] -->|CONTAINS_LINK| U[URL]
  E -->|SENT_FROM| I[IPAddress]
  U -->|HOSTED_BY| I
```

### 4.3 Thiết kế thuật toán phân tích rủi ro (rule-based)

#### 4.3.1 Nguyên tắc chấm điểm

Điểm rủi ro được suy ra từ quan hệ:
- Có URL trong email
- Có IP nguồn
- Shared URL / Shared IP (dùng chung)

**Triad-gating (ngữ cảnh tối thiểu)**
- Chỉ tính điểm khi Email tham gia đủ triad.

Trong code, triad của Email được kiểm tra bằng điều kiện tồn tại đồng thời:
- Email có `CONTAINS_LINK` tới một URL.
- Email có `SENT_FROM` tới một IP.
- URL đó `HOSTED_BY` đúng IP mà Email gửi từ.

#### 4.3.2 Phát hiện shared IP

Một IP đáng nghi khi nhiều Email cùng `SENT_FROM` về IP đó.

#### 4.3.3 Phát hiện shared URL

Một URL đáng nghi khi nhiều Email cùng `CONTAINS_LINK` tới URL đó.

#### 4.3.4 Phân loại verdict (khớp code)

- Nếu chưa đủ triad: `verdict = UNKNOWN`, `score = 0`.
- Nếu đủ triad:
  - `score >= 60` → `FRAUD`
  - `0 < score < 60` → `SUSPICIOUS`
  - `score = 0` → `SAFE`

#### 4.3.5 Hai nhóm API phân tích (để tránh hiểu nhầm)

Hệ thống có hai nhóm API phân tích với mục đích khác nhau:

1) **Phân tích tổng quan (phục vụ tô màu UI)**: `GET /api/graph/analyze`
- Gán `riskScore` (0–100) và `verdict` (SAFE/SUSPICIOUS/FRAUD/UNKNOWN) lên node trong Neo4j.
- Áp dụng triad-gating: chưa đủ triad → UNKNOWN.

2) **Phân tích chi tiết (phục vụ thống kê/diễn giải)**: `GET /api/graph/analysis/email-risk|url-risk|ip-risk`
- Trả về `riskScore`, `riskLevel`, `indicators` (nhãn tiếng Việt) dựa trên số lượng liên kết.
- Nhóm này chủ yếu phục vụ báo cáo và quan sát nhanh, không nhằm thay thế quy ước verdict của `/api/graph/analyze`.

### 4.4 Thiết kế giao diện trực quan

#### 4.4.1 Force-directed layout

- D3 force simulation giúp node tự phân bố.

#### 4.4.2 Tô màu theo mức độ rủi ro

- SAFE: xanh
- SUSPICIOUS: cam
- FRAUD: đỏ
- UNKNOWN: xám

#### 4.4.3 Bộ lọc dữ liệu

- Filter theo type (Email/URL/IP)
- Filter theo verdict (SAFE/SUSPICIOUS/FRAUD/UNKNOWN)

#### 4.4.4 Trang report

- Tổng hợp số node theo verdict
- Bảng top node đáng nghi
- Xuất CSV / in báo cáo

### 4.5 Thiết kế API và dữ liệu trao đổi

Trong đồ án, frontend giao tiếp với backend qua REST API, dữ liệu trao đổi là JSON (trừ một số API trả chuỗi).

Bảng tổng hợp endpoint chính (rút gọn):

| Endpoint | Method | Mục đích | Kết quả chính |
|---|---|---|---|
| `/api/graph/health` | GET | Kiểm tra kết nối + thống kê | counts Email/URL/IP/relationships |
| `/api/graph/link` | GET/POST | Ingest đủ 3 trường | Tạo triad Email–URL–IP |
| `/api/graph/link-partial` | GET | Ingest từng phần 1–3 trường | Tạo node/relationship theo cặp |
| `/api/graph/analyze` | GET | Phân tích tổng quan (triad-gating) | SET `riskScore`, `verdict` |
| `/api/graph/full` | GET | Lấy graph cho D3 | `nodes[]`, `links[]` |
| `/api/graph/layout/save` | POST | Lưu vị trí kéo thả | SET `layoutX/layoutY` |
| `/api/graph/node?id=...` | DELETE | Xóa node | DETACH DELETE |
| `/api/graph/analysis/email-risk` | GET | Phân tích chi tiết Email | riskLevel, indicators |
| `/api/graph/analysis/url-risk` | GET | Phân tích chi tiết URL | riskLevel, indicators |
| `/api/graph/analysis/ip-risk` | GET | Phân tích chi tiết IP | riskLevel, indicators |

Ghi chú quan trọng:
- `/api/graph/analyze` trả về `verdict` theo bộ nhãn SAFE/SUSPICIOUS/FRAUD/UNKNOWN.
- Nhóm `/api/graph/analysis/*` trả về verdict tiếng Việt (GIAN LẬN/ĐÁNG NGHI NGỜ/AN TOÀN) và các `indicators` để giải thích.

---

## CHƯƠNG 5: XÂY DỰNG VÀ CÀI ĐẶT HỆ THỐNG

### 5.0 Yêu cầu môi trường và công cụ

- Java Development Kit (JDK): **17**
- Neo4j: một instance chạy sẵn (local hoặc cloud)
- Công cụ build: Maven hoặc Gradle (repo có sẵn wrapper)

Trong repo, phiên bản hoàn chỉnh để chạy demo nằm trong thư mục `complete/`.

### 5.1 Cài đặt Backend

#### 5.1.1 Model Layer

Các model chính:
- `Email`
- `Url`
- `IPAddress`

#### 5.1.2 Repository Layer

Sử dụng Spring Data Neo4j repository cho CRUD cơ bản.

#### 5.1.3 Service Layer

Service trung tâm: `GraphQueryService`
- Ingest: `linkEmailUrlIp`, `linkPartial`
- Analyze: `analyzeRisk`
- Full graph: `getFullGraph`
- Layout: `saveLayout`

Các service phân tích chi tiết (phục vụ nhóm API `/api/graph/analysis/*`):
- `analyzeEmailRisk()`
- `analyzeUrlRisk()`
- `analyzeIPRisk()`

#### 5.1.4 Controller Layer

Controller chính: `GraphController` với nhóm endpoint `/api/graph/*`.

### 5.1.5 Cấu trúc mã nguồn (tóm tắt)

Trong module chạy demo (`complete/`), các package chính:
- `Controller/`: các REST controller (GraphController và CRUD theo thực thể)
- `Service/`: logic truy vấn Neo4j và phân tích (GraphQueryService, …)
- `Repository/`: repository Spring Data Neo4j cho CRUD
- `model/`: các lớp node/relationship
- `validation/`: validation/input checking (phục vụ ingest)
- `config/`: cấu hình ứng dụng (nếu có)

Static resources (frontend):
- `src/main/resources/static/index.html`: trang graph
- `src/main/resources/static/report.html`: trang report
- `src/main/resources/static/script.js`, `report.js`: logic D3 + report
- `src/main/resources/static/style.css`: giao diện

### 5.2 Cài đặt Neo4j

Khuyến nghị cấu hình bằng biến môi trường:

```bash
export NEO4J_URI='neo4j+s://...'
export NEO4J_USERNAME='neo4j'
export NEO4J_PASSWORD='...'
export NEO4J_DATABASE='neo4j'
```

Trong cấu hình Spring Boot, các giá trị kết nối Neo4j được đọc từ biến môi trường để tránh hard-code mật khẩu vào source.

### 5.3 Build và chạy ứng dụng

#### 5.3.1 Chạy bằng Gradle Wrapper (khuyến nghị)

Tại thư mục `complete/`:

> Lưu ý: Gradle của project yêu cầu JVM 17+. Nếu môi trường đang mặc định Java 11, cần trỏ `JAVA_HOME` sang JDK 17.

```bash
export JAVA_HOME=/usr/lib/jvm/java-17-openjdk-amd64
export PATH="$JAVA_HOME/bin:$PATH"

./gradlew bootRun
```

#### 5.3.2 Chạy bằng Maven (nếu máy có cài Maven)

Do Maven Wrapper trong thư mục `complete/` không kèm đầy đủ file wrapper, có thể chạy bằng Maven hệ thống nếu đã cài:

```bash
mvn -version
mvn spring-boot:run
```

Sau khi chạy thành công:
- Trang chính (graph): `http://localhost:8080/`
- Trang report: `http://localhost:8080/report.html`
- Health check: `http://localhost:8080/api/graph/health`

### 5.3 Cài đặt giao diện D3.js

- Trang chính: hiển thị graph tương tác.
- Trang report: thống kê và xuất dữ liệu.

Ghi chú: giao diện được phục vụ trực tiếp từ Spring Boot static resources, nên khi backend chạy là UI cũng truy cập được.

---

## CHƯƠNG 6: PHÂN TÍCH VÀ ĐÁNH GIÁ

### 6.1 So sánh hiệu năng JOIN và Graph Traversal (lý thuyết)

#### 6.1.1 Truy vấn bằng JOIN (RDBMS)

Với mô hình quan hệ, truy vết Email→URL→IP thường cần nhiều JOIN (email, url, ip + bảng trung gian).

Ví dụ (minh họa) với mô hình quan hệ có bảng liên kết:

```sql
SELECT e.value, u.value, ip.value
FROM email e
JOIN email_url eu ON eu.email_id = e.id
JOIN url u ON u.id = eu.url_id
JOIN url_ip ui ON ui.url_id = u.id
JOIN ipaddress ip ON ip.id = ui.ip_id;
```

Nhận xét:
- Số phép JOIN tăng theo số bước liên kết.
- Kế hoạch truy vấn phụ thuộc vào index và join order.
- Có thể sinh dữ liệu trung gian lớn.

#### 6.1.2 Truy vấn bằng Traversal (Graph)

Trong graph, truy vấn được biểu diễn trực tiếp bằng pattern và traversal theo cạnh.

Ví dụ Cypher tương đương:

```cypher
MATCH (e:Email)-[:CONTAINS_LINK]->(u:URL)-[:HOSTED_BY]->(i:IPAddress)
RETURN e.value, u.value, i.value;
```

Nhận xét:
- Pattern thể hiện trực quan cấu trúc cần tìm.
- Khi truy vấn tập trung vào một phần đồ thị, traversal thường chỉ duyệt các node/cạnh liên quan.

#### 6.1.3 Nhận xét

- JOIN thường sinh dữ liệu trung gian và phụ thuộc join order.
- Traversal tập trung vào phần đồ thị được duyệt.

Từ góc nhìn độ phức tạp (mang tính lý thuyết):
- JOIN phụ thuộc vào kích thước bảng và tính chọn lọc; khi nhiều JOIN, chi phí có thể tăng mạnh do intermediate results.
- Traversal thường xấp xỉ theo số node/cạnh thực sự được duyệt: $O(V_{visited} + E_{visited})$.

### 6.2 Minh họa Pattern Detection trong đồ thị

#### 6.2.1 Shared URL pattern

Nhiều Email → cùng URL → gợi ý campaign.

#### 6.2.2 Shared IP pattern

Nhiều Email → cùng IP → gợi ý hạ tầng spam.

#### 6.2.3 Hub IP pattern

Nhiều URL host trên cùng IP → gợi ý hosting hub.

#### 6.2.4 Ý nghĩa phân tích

Các pattern giúp giải thích “vì sao đáng nghi” dựa trên cấu trúc quan hệ.

Sơ đồ luồng phát hiện pattern (minh họa đúng tinh thần đồ án):

```mermaid
flowchart TD
  A[Ingest dữ liệu: Email / URL / IP] --> B{Đã hình thành đủ tam giác?
  (Email-URL, Email-IP, URL-IP)}
  B -- Chưa đủ --> B1[Giữ UNKNOWN
  (thiếu ngữ cảnh)]
  B -- Đủ --> C[Trích xuất thống kê lân cận]

  C --> C1[sharedURL: số Email trỏ cùng URL]
  C --> C2[sharedIP: số Email gửi từ cùng IP]
  C --> C3[hostedURLs: số URL cùng host trên IP]

  C1 --> D{Pattern nổi bật?}
  C2 --> D
  C3 --> D

  D -- sharedURL ≥ 2 --> P1[Phishing campaign]
  D -- sharedIP ≥ 2 --> P2[Spam/Botnet infra]
  D -- hostedURLs ≥ 2 --> P3[Hosting hub]
  D -- Không --> P0[Chuỗi đơn lẻ]

  P1 --> E[Chấm điểm/đánh nhãn (rule-based)]
  P2 --> E
  P3 --> E
  P0 --> E

  E --> F[Hiển thị: màu node + lý do]
```

Điểm nhấn: đồ án ưu tiên “giải thích được” hơn là tối ưu mô hình phân loại.

### 6.3 Ưu điểm và hạn chế

- Ưu điểm: truy vết/pattern trực quan, phù hợp demo.
- Hạn chế: rule-based đơn giản, dữ liệu demo nhỏ; cần thêm dữ liệu/feature để gần thực tế.

### 6.4 Đánh giá theo các tiêu chí của đồ án

1) **Tính phù hợp mô hình**
- Mô hình Email–URL–IP đủ nhỏ để demo nhưng vẫn thể hiện rõ giá trị của quan hệ.

2) **Khả năng giải thích**
- Dựa vào shared URL/shared IP và triad, hệ thống có thể giải thích trực quan “vì sao đáng nghi”.

3) **Khả năng mở rộng**
- Có thể mở rộng thêm node/relationship (Domain, ASN, Recipient, Device…) mà không cần thiết kế lại toàn bộ schema như RDBMS.

4) **Khía cạnh an toàn/cấu hình**
- Thông tin kết nối Neo4j được cấu hình qua biến môi trường, giảm nguy cơ lộ mật khẩu.
- API ingest sử dụng `MERGE` để giảm trùng dữ liệu và tránh “bùng nổ” node do nhập lặp.

---

## CHƯƠNG 7: THỰC NGHIỆM HỆ THỐNG

### 7.0 Chuẩn bị môi trường

1) Cấu hình biến môi trường Neo4j (tham khảo Chương 5).
2) Chạy ứng dụng Spring Boot.
3) Xác nhận hệ thống kết nối Neo4j:

```bash
curl http://localhost:8080/api/graph/health
```

### 7.1 Tạo dữ liệu demo

#### 7.1.1 Kịch bản 1: Tạo một triad tối thiểu

```bash
curl "http://localhost:8080/api/graph/link?email=scam@test.com&url=http://fake-bank.com&ip=192.168.1.10"
```

Kỳ vọng:
- Tạo đủ 3 node và 3 relationship, hình thành tam giác Email–URL–IP.

#### 7.1.2 Kịch bản 2: Tạo shared URL (campaign)

Tạo shared URL:

```bash
curl "http://localhost:8080/api/graph/link?email=scam2@test.com&url=http://fake-bank.com&ip=192.168.1.11"
```

Kỳ vọng:
- URL `http://fake-bank.com` được nhiều Email trỏ tới.
- Sau khi analyze, URL/Email có thể tăng điểm theo rule shared URL.

#### 7.1.3 Kịch bản 3: Tạo shared IP (hạ tầng gửi)

```bash
curl "http://localhost:8080/api/graph/link?email=spam3@test.com&url=http://other-site.com&ip=192.168.1.10"
```

Kỳ vọng:
- IP `192.168.1.10` được nhiều Email `SENT_FROM`.

#### 7.1.4 Kịch bản 4: Nhập dữ liệu thiếu triad (để thấy UNKNOWN)

Chỉ tạo node/quan hệ từng phần:

```bash
curl "http://localhost:8080/api/graph/link-partial?email=orphan@test.com&url=http://lonely.com"
```

Kỳ vọng:
- Chưa đủ tam giác Email–URL–IP nên khi chạy `/api/graph/analyze`, Email này giữ `verdict=UNKNOWN`.

### 7.2 Chạy phân tích

```bash
curl http://localhost:8080/api/graph/analyze
```

Kỳ vọng đọc kết quả:
- Mỗi phần tử trả về gồm `email` (id), `score`, `verdict`, `hasTriad`.
- Nếu `hasTriad=false` thì `verdict` là `UNKNOWN` và `score=0`.

Ngoài ra, có thể xem phân tích chi tiết:

```bash
curl http://localhost:8080/api/graph/analysis/email-risk
curl http://localhost:8080/api/graph/analysis/url-risk
curl http://localhost:8080/api/graph/analysis/ip-risk
```

### 7.3 Kết quả trực quan hóa

- Mở `http://localhost:8080/` xem graph.
- Mở `http://localhost:8080/report.html` xem report.

Nếu cần đối chiếu dữ liệu thô mà UI đang dùng:

```bash
curl http://localhost:8080/api/graph/full
```

#### 7.3.1 Thử lưu layout

Sau khi kéo thả node trên UI, gọi API lưu layout (minh họa):

```bash
curl -X POST http://localhost:8080/api/graph/layout/save \
  -H 'Content-Type: application/json' \
  -d '[{"id":"Email:scam@test.com","x":120.5,"y":340.2}]'
```

Kỳ vọng: response dạng `{"status":"ok","saved":1}`.

### 7.4 Đánh giá kết quả

- Xác minh node đủ triad được gán verdict.
- Node thiếu triad giữ UNKNOWN.
- Shared URL/IP làm tăng score theo rule.

Gợi ý cách thuyết trình dựa trên thực nghiệm:
- Cho xem một Email đủ triad và một Email thiếu triad để giải thích triad-gating.
- Tạo 2–3 Email cùng URL để minh họa shared URL (campaign) và thấy điểm tăng.
- Tạo 2–3 Email cùng IP để minh họa shared IP (hạ tầng gửi).

---

## KẾT LUẬN

### Những kết quả đạt được
- Tìm hiểu lý thuyết Graph DB và Neo4j/Cypher.
- Xây dựng mô hình Email–URL–IP và ingest dữ liệu bằng `MERGE`.
- Minh họa phân tích rủi ro rule-based và trực quan hóa bằng D3.

### Ý nghĩa của Graph Database trong bài toán
- Phù hợp cho truy vấn theo pattern và truy vết multi-hop.

### Hướng phát triển
- Bổ sung node/relationship (Domain, ASN, User/Recipient...).
- Bổ sung thuật toán cộng đồng (community detection), centrality.
- Hoàn thiện validation và kiểm thử API.

---

## TÀI LIỆU THAM KHẢO

> Danh mục dưới đây theo dạng IEEE (bạn có thể chỉnh lại cho đúng yêu cầu trường).

[1] Neo4j Documentation, “Neo4j Cypher Manual,” truy cập 2026. [Online]. Available: https://neo4j.com/docs/

[2] Neo4j Documentation, “Cypher Query Language,” truy cập 2026. [Online]. Available: https://neo4j.com/docs/cypher-manual/

[3] Spring Documentation, “Spring Boot Reference,” truy cập 2026. [Online]. Available: https://docs.spring.io/spring-boot/

[4] Spring Data Neo4j Documentation, “Reference Documentation,” truy cập 2026. [Online]. Available: https://docs.spring.io/spring-data/neo4j/docs/

[5] M. Newman, *Networks: An Introduction*. Oxford University Press, 2010.

[6] D3.js, “D3: Data-Driven Documents,” truy cập 2026. [Online]. Available: https://d3js.org/

---

## PHỤ LỤC

### Phụ lục A: Danh sách API chính (tóm tắt)

- `GET /api/graph/health`
- `GET|POST /api/graph/link`
- `GET /api/graph/link-partial`
- `GET /api/graph/analyze`
- `GET /api/graph/analysis/email-risk`
- `GET /api/graph/analysis/url-risk`
- `GET /api/graph/analysis/ip-risk`
- `GET /api/graph/full`
- `POST /api/graph/layout/save`
- `DELETE /api/graph/node?id=...`

Ghi chú:
- `/api/graph/analyze`: cập nhật `riskScore` + `verdict` (SAFE/SUSPICIOUS/FRAUD/UNKNOWN) trực tiếp lên node (phục vụ UI).
- `/api/graph/analysis/*`: trả về thống kê + indicators (phục vụ phân tích chi tiết/báo cáo).

### Phụ lục B: Một số truy vấn Cypher minh họa

**Shared URL**
```cypher
MATCH (u:URL)<-[:CONTAINS_LINK]-(e:Email)
RETURN u.value, count(DISTINCT e) AS emailCount
ORDER BY emailCount DESC;
```

**Shared IP**
```cypher
MATCH (i:IPAddress)<-[:SENT_FROM]-(e:Email)
RETURN i.value, count(DISTINCT e) AS emailCount
ORDER BY emailCount DESC;
```

**Trace Email → URL → IP**
```cypher
MATCH (e:Email)-[:CONTAINS_LINK]->(u:URL)-[:HOSTED_BY]->(i:IPAddress)
RETURN e.value, u.value, i.value;
```
