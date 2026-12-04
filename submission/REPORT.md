# Báo cáo công bố orders

Trả lời năm câu R7 bằng kết quả của chính lần chạy đã nộp. Mỗi câu 3–6 câu văn, toàn báo cáo tối đa 2 trang. Nêu số đo hoặc ID, đường dẫn và cơ chế tạo kết quả.

Giữ các tiêu đề và viết câu trả lời ngay dưới dòng nguồn số liệu.

## R1 · Chất lượng và đối soát

Trên dữ liệu tích hợp, từng chiều có bao nhiêu đơn vị lỗi và action nào được áp dụng? Rule nào dùng `WARN` thay cho `HOLD`, và điều gì xảy ra nếu đổi mức? Vì sao Gold so theo nhóm? Dẫn chênh lệch O-1042.

Nguồn số liệu: `results/quality.json` (khóa `integration`), `results/integration.json`, `results/gate.json` (`hold.order_diffs`).

Theo `results/quality.json` (khóa `integration`) và `results/integration.json`, số đơn vị lỗi và hành động từng chiều gồm: `Q01` (`32/4054`, `FAIL` → `HOLD`), `Q02` (`8/2000`, `FAIL` → `HOLD`), `Q03` (`9/4252`, `FAIL` → `QUARANTINE`), `Q04` (`27/4252`, `FAIL` → `QUARANTINE`), `Q05` (`162/4090`, `FAIL` → `WARN`) và `Q06` (`60/4252`, đạt `98,59%` ≥ ngưỡng `95%` → `PASS`), tổng hợp `intake_action = HOLD` với `107` dòng bị cách ly. Hai rule dùng mức `WARN` là `Q05` và `Q06`: nếu nâng `Q05` lên `HOLD` thì các bản ghi replay trùng khóa vốn xử lý được ở Silver sẽ chặn oan toàn bộ lô công bố, còn nếu nâng `Q06` lên `HOLD` thì chỉ cần tỷ lệ trễ vượt `5%` là toàn bộ Gold bị giữ lại dù số tiền và trạng thái vẫn chính xác. Gold phải đối soát theo từng nhóm `(cutoff_utc, order_date_utc, region, currency)` để tránh sai lệch dương và âm giữa các vùng, ngày hoặc tiền tệ triệt tiêu nhau ở tổng toàn lô. Trong `results/gate.json` (`hold.order_diffs`), ứng viên ngây thơ cộng lặp đơn `O-1042` thành `480.000 VND` so với `240.000 VND` ở Silver (làm nhóm `NORTH/VND` thành `700.000` so với `460.000 VND`), nên cổng `reconcile` trả `HOLD / GROUP_MISMATCH` và giữ con trỏ `gold-prev`.

## R2 · Nguồn đối chứng

Chỉ ra một đơn cụ thể bị Q01 bắt nhưng qua Q04. Vì sao validity chưa đủ để bảo đảm accuracy và hệ thật cần nguồn đối chứng gì?

Nguồn số liệu: `results/quarantine.jsonl` (dòng `rule_id` = `Q01`), `data/integration/order_events.jsonl` (đọc dòng theo `raw_ref`), `data/integration/payments_ledger.csv`.

Dòng 73 trong `results/quarantine.jsonl` ghi nhận bản ghi `orders:0:816` (`raw_ref = order_events.jsonl#L817`, `rule_id = Q01`, `code = ACCURACY_MISMATCH`). Khi đọc dòng 817 tại `data/integration/order_events.jsonl`, đơn `O-00141` (`source_seq = 2`) có `amount_vnd = 261500` là số nguyên không âm và `status = "paid"`, nên đáp ứng đầy đủ ràng buộc kiểu và miền giá trị để vượt qua `Q04`. Tuy nhiên khi đối chiếu theo khóa `(O-00141, 2)` tại dòng 291 của `data/integration/payments_ledger.csv`, sổ thanh toán ghi nhận `261000` VND (lệch `500 VND`), khiến `Q01` bắt lỗi. Như vậy `validity` (`Q04`) chỉ bảo đảm hợp lệ cú pháp/miền cục bộ của bản ghi chứ không phản ánh đúng thực tế nghiệp vụ; hệ thống thật bắt buộc phải đối chứng với nguồn sự thật độc lập như sổ cái thanh toán (`payments_ledger`) và bảng chụp trạng thái đơn hàng (`order_status_snapshot`).

## R3 · Hợp đồng và RACI

Giải thích ba kết quả bằng reason trong JUnit. Đề xuất version, thời gian giữ song song hai cột và người duyệt khi đổi `status` sang `order_status`. Ghi một dòng RACI từ ownership, có đúng một A. Nếu làm S2, đối chiếu với datacontract-cli.

Nguồn số liệu: `results/ci/results.xml`, `results/ci/summary.json`, `contracts/ownership.yaml`.

Trong `results/ci/results.xml` và `results/ci/summary.json`, `minor_rename` bị `BLOCK` với reason `BREAKING_REQUIRES_MAJOR` (`SKIPPED`) do xóa `status` và thêm `order_status` bắt buộc ở bản `1.5.0` khi chưa tăng major; `major_unapproved` bị `BLOCK` với `MISSING_CONSUMER_APPROVAL` (`SKIPPED`) vì dù tăng lên `2.0.0` nhưng thiếu phê duyệt khớp `to_version` và `candidate_sha256` từ registry ở `base`; còn `major_approved` đạt `PASS` với `MIGRATION_VERIFIED` (`PASS`) khi đủ phê duyệt, khớp `status_migration.json` và vượt qua fixture `orders_v2.jsonl`. Để đổi `status` sang `order_status` an toàn trong thực tế, nên phát hành `1.5.0` bổ sung cột `order_status` tùy chọn và giữ song song cả hai cột tối thiểu 14–30 ngày để các consumer chuyển dịch trước khi phát hành major `2.0.0` xóa `status`, đồng thời cần đủ phê duyệt gắn digest của 3 consumer bắt buộc (`revenue_dashboard`, `cancel_training_set`, `orders_agent`) cùng chủ sở hữu dữ liệu. Theo `contracts/ownership.yaml`, phân công RACI (có đúng một `A`) là: `orders_owner: A`, `orders_steward: R`, `platform_custodian: R`, `privacy_officer: C` và ba consumer (`revenue_dashboard`, `cancel_training_set`, `orders_agent`) ở vai trò `C`.

## R4 · Lineage và độ phủ

Nêu run ID thật của `normalize_orders` và đường tới `serving.orders_agent/order_status`. Coverage 2/3 cho phép kết luận gì về view và cần sự kiện nào để xác nhận?

Nguồn số liệu: `results/lineage/deck/events.jsonl`, `results/lineage/deck/impact.json`, `results/lineage/full/impact.json`.

Trong `results/lineage/deck/events.jsonl`, job `normalize_orders` chạy với `runId = 7924f02e-8cad-5692-bb04-7b3993fccb16` (mang facet đầu vào `delta:14`). Đường lineage cấp cột tới view đi qua chuỗi 4 nút trong `results/lineage/deck/impact.json`: `source.orders/status` → `bronze.order_events/after.status` → `silver.orders/status` → `serving.orders_agent/order_status`. Với độ phủ `2/3` ở ca `deck`, chỉ 2 cạnh sau được quan sát trong run hoàn thành nên từ `bronze.order_events/after.status` cho kết luận `CONFIRMED_IMPACT`, còn từ `source.orders/status` chỉ kết luận được `POSSIBLE_IMPACT` do thiếu tín hiệu đầu vào. Khi bổ sung các sự kiện `START`/`COMPLETE` của job `ingest_orders` (cung cấp cạnh `source.orders/status → bronze.order_events/after.status`), `results/lineage/full/impact.json` đạt độ phủ `3/3` và xác nhận `CONFIRMED_IMPACT` xuyên suốt từ nguồn tới `serving.orders_agent/order_status`.

## R5 · Quyền đọc và lưu giữ

Đối chiếu một allow và một deny theo request ID. Nêu một ca detector báo nhầm hoặc bỏ sót, hoặc ghi rõ kết quả quan sát nếu không có lỗi. Nhãn hợp đồng bảo vệ gì khi detector bỏ sót? Dựa trên Luật 91/2025/QH15 và Nghị định 356/2025/NĐ-CP, trường nào cần bảo vệ, view đáp ứng đến đâu và đề xuất giữ quarantine bao lâu? Dẫn điều khoản theo [LEGAL_NOTES](../docs/LEGAL_NOTES.md).

Nguồn số liệu: `results/audit.jsonl`, `results/access.json`, `results/pii.json` (`errors`), `docs/LEGAL_NOTES.md`.

Đối chiếu từ `results/audit.jsonl` và `results/access.json`: yêu cầu `req-01` (`agent_north`, action `read`, resource `orders_agent`, `region = NORTH`) được `ALLOW` với `reason = ALLOW_REGION`, thực hiện `1` truy vấn SQL và trả `1` hàng (`O-1042`, `masked_email = n***@orders.invalid`, `delivery_note` đã che `[PHONE]`); ngược lại `req-03` (`agent_north` yêu cầu `region = SOUTH`) bị `DENY` với `reason = REGION_DENIED`, `row_count = 0` và `sql_calls = 0`. Trên bộ kiểm chuẩn `results/pii.json`, detector đạt `precision = 1.0` và `recall = 1.0` (`tp = 78`, `fp = 0`, `fn = 0`, `errors = []`, không ghi nhận ca báo nhầm hay bỏ sót). Khi detector bỏ sót các trường phi cấu trúc hoặc cột tên/mẫu lạ (như `full_name`), nhãn `classification` tường minh trong `contracts/customers.odcs.yaml` (cùng mặc định `restricted` cho cột chưa gắn nhãn) bảo đảm lớp thực thi vẫn chặn đọc bảng gốc và chỉ cấp projection đã kiểm soát. Theo [LEGAL_NOTES](../docs/LEGAL_NOTES.md) (Luật 91/2025/QH15 Điều 2 khoản 1 & 11, Điều 3 khoản 2–4, Điều 14; Nghị định 356/2025/NĐ-CP Điều 3 khoản 1, 7, 11 và Điều 9 khoản 2 điểm b–c), các trường `full_name`, `email`, `phone`, `national_id` là dữ liệu cá nhân trực tiếp và `customer_id`/`order_id` có thể liên kết gián tiếp tới cá nhân; view `serving.orders_agent` đã ẩn bảng gốc, che `email`, che span trong `delivery_note` và lọc theo `region`, nhưng vẫn giữ `order_id` nên chưa phải khử nhận dạng tuyệt đối. Do đó đề xuất giới hạn lưu trữ `quarantine` ở mức tối đa 30 ngày để đối soát và phát lại rồi xóa an toàn khi hoàn thành mục đích (Luật 91 Điều 14 khoản 1, 3), ngoại trừ hồ sơ sự cố đặc thù phải lưu tối thiểu 5 năm theo Nghị định 356/2025/NĐ-CP Điều 29 khoản 1.
