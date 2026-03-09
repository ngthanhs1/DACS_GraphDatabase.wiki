# Báo cáo tiến độ đồ án (Tuần 2–Tuần 4)

> Ghi chú: Nội dung được viết theo cùng kiểu trình bày như “Tuần 1” (đánh số mục, gạch đầu dòng). Bạn có thể copy/paste trực tiếp vào báo cáo tiến độ.

---

## TUẦN 2: Khảo sát công nghệ – Thiết kế mô hình – Khởi tạo hệ thống

I. Mục đích của tuần:
- Hoàn thiện khảo sát đề tài và nền tảng lý thuyết Graph Database/Neo4j để làm cơ sở triển khai.
- Chốt mô hình dữ liệu Email–URL–IP và định hướng kiến trúc hệ thống (backend + database + UI).
- Khởi tạo project và chuẩn bị các API tối thiểu để có thể chạy thử end-to-end từ sớm.

1. Nội dung thực hiện trong tuần:
- Tìm hiểu sâu hơn về cơ sở dữ liệu đồ thị và Neo4j: mô hình Property Graph, Node/Relationship/Property, Cypher cơ bản.
- Khảo sát các hướng minh họa phù hợp và thống nhất bài toán demo theo hướng “phân tích rủi ro dựa trên mối liên hệ” để thể hiện ưu điểm của Graph Database.
- Thiết kế mô hình dữ liệu đồ thị cho bài toán minh họa:
  - Xác định 3 loại node chính: Email, URL, IPAddress.
  - Xác định các quan hệ chính: Email → URL (CONTAINS_LINK), Email → IPAddress (SENT_FROM), URL → IPAddress (HOSTED_BY).
  - Thống nhất quy ước định danh để thuận tiện cho truy vấn và trực quan hóa (id theo tiền tố loại node).
- Khởi tạo môi trường và cấu trúc dự án:
  - Tạo project Spring Boot (Java) kết nối Neo4j.
  - Tổ chức các lớp Controller/Service/Model/Repository theo hướng dễ mở rộng.
- Xây dựng các API nền tảng để kiểm tra hệ thống:
  - API kiểm tra health/kết nối và thống kê graph.
  - API tạo dữ liệu mẫu ban đầu (tạo node/relationship theo bộ Email–URL–IP).

2. Kết quả đạt được:
- Hoàn thiện mô hình dữ liệu đồ thị và thống nhất quy ước node/relationship cho toàn nhóm.
- Dự án chạy được với Neo4j, kết nối backend thành công.
- Có các API cơ bản để kiểm tra hoạt động và tạo dữ liệu mẫu phục vụ demo.

3. Ghi chú/khó khăn:
- Cần thống nhất cách đặt tên/định danh để tránh trùng lặp node khi ingest dữ liệu.
- Một số thao tác Cypher ban đầu cần thời gian làm quen (MATCH/MERGE/OPTIONAL MATCH, đếm số quan hệ, truy vấn theo pattern).

4. Phân chia công việc trong tuần:
- Nguyễn Văn Thành:
  - Khởi tạo backend Spring Boot + Neo4j; chuẩn bị skeleton các lớp Controller/Service.
  - Thiết kế API hợp đồng dữ liệu (request/response) cho các endpoint chính (health, full graph, analyze, link dữ liệu mẫu).
- Hoàng Thị Ngọc:
  - Khảo sát đề tài và tìm hiểu tài liệu lý thuyết; tổng hợp kiến thức Neo4j/Cypher phục vụ báo cáo.
  - Thiết kế kiến trúc 3 tầng (tách Controller/Service/Repository) và thiết kế mô hình dữ liệu Email–URL–IP (node/relationship).
- Cao Thanh Thảo:
  - Khảo sát đề tài và tài liệu lý thuyết; tổng hợp tài liệu tham khảo.
  - Tham gia thiết kế kiến trúc 3 tầng và định hướng giao diện trực quan (hiển thị graph) để chuẩn bị cho tuần sau.

5. Kết luận và thống nhất:
- Thống nhất mô hình Email–URL–IP và các quan hệ cốt lõi.
- Thống nhất tuần tiếp theo tập trung xây dựng phần phân tích (chấm điểm/đánh nhãn) và trực quan hóa UI để nhìn thấy cụm bất thường.

6. Buổi họp tiếp theo (kế hoạch):
- Họp rà soát tiến độ backend (API) và thống nhất kịch bản dữ liệu mẫu để tuần 3 dùng cho demo phân tích.

---

## TUẦN 3: Xây dựng phân tích – Trực quan hóa UI – Hoàn thiện trang report

I. Mục đích của tuần:
- Hoàn thiện phần cốt lõi của hệ thống: thuật toán phân tích (rule-based) và các API trả kết quả.
- Xây dựng UI trực quan để nhìn thấy rõ cụm bất thường (shared URL/shared IP) và có thể giải thích khi click node.
- Hoàn thiện trang report để tổng hợp nhanh phục vụ thuyết trình.

1. Nội dung thực hiện trong tuần:
- Xây dựng chức năng phân tích rủi ro trên đồ thị (rule-based) và cập nhật thuộc tính lên node:
  - Thiết kế cơ chế “đủ ngữ cảnh” theo tam giác Email–URL–IP (triad). Trường hợp thiếu ngữ cảnh được giữ trạng thái UNKNOWN.
  - Xây dựng các luật minh họa: shared URL (nhiều Email cùng trỏ một URL), shared IP (nhiều Email cùng gửi từ một IP).
- Mở rộng hệ thống API phục vụ phân tích và trình bày kết quả:
  - API chạy phân tích tổng thể.
  - API trả về thống kê rủi ro theo từng nhóm (Email/URL/IP).
  - API trả về full graph (nodes/links) cho frontend.
- Phát triển giao diện trực quan hóa:
  - Hiển thị graph dạng force-directed.
  - Bổ sung thao tác click node xem thông tin chi tiết (id, type, score, verdict và các liên kết liên quan).
  - Bổ sung filter theo loại node và theo verdict để khoanh vùng cụm đáng nghi.
  - Thống nhất nguyên tắc khi “ẩn node” thì các cạnh liên quan cũng ẩn theo để tránh cạnh treo.
- Hoàn thiện trang report:
  - Tổng hợp kết quả phân tích dưới dạng báo cáo nhanh (phục vụ demo/thuyết trình).

2. Kết quả đạt được:
- Hoàn thiện luồng: ingest dữ liệu mẫu → chạy analyze → thấy thay đổi trên UI (màu/nhóm theo verdict) → lọc để thấy pattern → click để giải thích.
- Có trang report tổng hợp phục vụ trình bày nhanh.
- Bộ API phân tích/đọc dữ liệu phục vụ UI chạy ổn định.

3. Ghi chú/khó khăn:
- Cần cân bằng giữa “đơn giản để demo” và “đúng bản chất”: nhóm thống nhất dùng rule-based scoring và dùng triad để tránh kết luận khi thiếu ngữ cảnh.
- Khi trực quan hóa, đồ thị dễ rối nếu không có filter; do đó filter là phần bắt buộc trong demo.

4. Phân chia công việc trong tuần:
- Nguyễn Văn Thành:
  - Xây dựng thuật toán phân tích tổng quan (rule-based + triad gating) và endpoint chạy analyze.
  - Triển khai nhóm API phân tích chi tiết (analysis/*), API trả full graph cho UI; kiểm thử kịch bản shared URL/shared IP.
- Hoàng Thị Ngọc:
  - Tham gia triển khai/kiểm thử nhóm API phân tích chi tiết (analysis/*).
  - Rà soát mô hình dữ liệu và viết phần giải thích truy vấn Cypher/logic phân tích để đưa vào báo cáo.
- Cao Thanh Thảo:
  - Thiết kế giao diện đồ thị và phát triển UI trực quan hóa (render/zoom/pan/tooltip/panel) + filter theo loại node/verdict.
  - Thiết kế trang report và chức năng export/in ấn; hỗ trợ chuẩn bị nội dung demo.

5. Kết luận và thống nhất:
- Thống nhất kịch bản demo: trình bày ưu điểm Graph DB bằng cách lọc và chỉ ra cụm shared URL/shared IP.
- Tuần tiếp theo tập trung hoàn thiện báo cáo, chuẩn hóa demo (API + UI), và chuẩn bị video thuyết trình.

6. Buổi họp tiếp theo (kế hoạch):
- Họp rà soát end-to-end: chạy server, chạy API, thao tác UI, chụp hình minh họa và thống nhất nội dung thuyết trình.

---

## TUẦN 4: Tổng kết kết quả hiện tại – Hoàn thiện demo + báo cáo + kịch bản video

I. Mục đích của tuần:
- Hoàn thiện sản phẩm theo trạng thái sẵn sàng demo: backend + API + UI + report chạy ổn định.
- Hoàn thiện báo cáo và kịch bản thuyết trình/quay video (bao gồm phần demo API).
- Rà soát end-to-end, chốt nội dung và hình minh họa để nộp.

1. Nội dung thực hiện trong tuần:
- Hoàn thiện sản phẩm demo theo trạng thái hiện tại:
  - Backend Spring Boot kết nối Neo4j ổn định.
  - Hoàn thiện nhóm API chính phục vụ demo và kiểm chứng:
    - Nhóm `/api/graph/*`: health, lấy full graph, chạy analyze, tạo liên kết dữ liệu (đầy đủ/partial), thống kê rủi ro theo Email/URL/IP, lưu layout, xóa node.
    - Nhóm `/api/email/*`, `/api/url/*`, `/api/ip/*`: lấy danh sách và xem thống kê rủi ro theo từng nhóm thực thể.
- Hoàn thiện giao diện trực quan và luồng thao tác demo:
  - Mở graph → chạy analyze → filter theo loại node/verdict để khoanh vùng → click node để giải thích → mở report để tổng hợp.
  - Thống nhất thao tác “tắt node thì cạnh liên quan tự ẩn” để đồ thị sau lọc rõ ràng.
  - Bổ sung phần lưu layout khi kéo thả để bố cục demo ổn định (phục vụ quay video/chụp hình).
- Hoàn thiện tài liệu/báo cáo:
  - Viết và chỉnh sửa báo cáo theo đúng nội dung hệ thống đã triển khai (mô hình dữ liệu, API, thuật toán rule-based, kịch bản demo, hướng dẫn chạy lại).
  - Viết kịch bản thuyết trình/quay video demo dự án, có cả phần demo API (lệnh curl) và cue thao tác UI.
- Rà soát tính nhất quán và khả năng chạy lại:
  - Thống nhất cách chạy ứng dụng, URL truy cập UI/report.
  - Chuẩn hóa bộ lệnh API để demo nhanh.

2. Kết quả đạt được (kết quả hiện tại của đồ án):
- Đã xây dựng được hệ thống minh họa đầy đủ chuỗi giá trị của Graph DB cho bài toán:
  - Neo4j lưu trữ đồ thị Email–URL–IP với các quan hệ cốt lõi.
  - Phân tích rủi ro theo rule-based scoring và cơ chế triad để kiểm soát ngữ cảnh (UNKNOWN khi thiếu dữ liệu).
  - UI trực quan hóa đồ thị, có filter để cô lập pattern, có panel chi tiết để giải thích.
  - Trang report tổng hợp phục vụ thuyết trình nhanh.
  - Hệ thống API đủ để kiểm chứng backend và hỗ trợ demo trực tiếp bằng `curl`.
- Đã có tài liệu hướng dẫn/kịch bản demo để quay video trình bày.

3. Ghi chú/giới hạn hiện tại:
- Dự án sử dụng dữ liệu mẫu và luật chấm điểm mang tính minh họa; chưa tối ưu cho dữ liệu thực tế quy mô rất lớn.
- Mục tiêu trọng tâm là “hiểu và minh họa Graph Database”, nên ưu tiên tính trực quan và khả năng giải thích.

4. Phân chia công việc trong tuần:
- Nguyễn Văn Thành:
  - Rà soát và kiểm tra end-to-end backend/API (health, link/link-partial, full graph, analyze, analysis/*, layout save, xóa node).
  - Chuẩn hóa bộ lệnh `curl` demo API và đồng bộ nội dung demo với code.
- Hoàng Thị Ngọc:
  - Hoàn thiện phần báo cáo lý thuyết/mô hình dữ liệu/Cypher minh họa; rà soát tính đúng đắn nội dung so với hệ thống.
  - Tham gia viết và chỉnh sửa báo cáo tổng thể; chuẩn bị phần nội dung trình bày.
- Cao Thanh Thảo:
  - Hoàn thiện UI + report + kịch bản video; chuẩn bị nội dung trình bày và hình minh họa.
  - Tham gia viết và chỉnh sửa báo cáo tổng thể; kiểm tra trình bày/định dạng.

5. Kết luận và thống nhất:
- Đồ án hiện tại đã hoàn thiện các chức năng demo cốt lõi (Neo4j + API + UI + report + tài liệu/kịch bản).
- Sẵn sàng cho việc quay video demo và trình bày trước thầy/cô.

6. Buổi họp tiếp theo (nếu có kế hoạch):
- Họp chạy thử demo theo đúng kịch bản quay video (đúng thời lượng), chốt phiên bản báo cáo và nội dung thuyết trình.
