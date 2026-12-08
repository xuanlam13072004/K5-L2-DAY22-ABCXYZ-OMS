# Báo cáo cá nhân Day 22 OMS

* **Họ và tên:** [Điền họ tên của bạn, ví dụ: Lê Quang Vinh]
* **MSSV:** [Điền MSSV của bạn]
* **Vai trò trong nhóm:** Người 3 (Chỉnh sửa nhãn OMS dải ảnh `w11`–`w20` và đối chiếu thuộc tính `seat`)

## Phần việc phụ trách

* **Phạm vi dữ liệu:** 10 ảnh thuộc dải `w11`–`w20` (từ `d22_wb11.jpg` đến `d22_wb20.jpg`) của gói dữ liệu ca chiều (`class-b-student`).
* **Loại nhãn thực hiện:** Nhãn phát hiện đối tượng khoang sau xe (OMS) dạng khung chữ nhật (bounding box) gồm các lớp `person`, `child_seat`, `item` cùng các thuộc tính vị trí ghế (`seat` theo sơ đồ `zoe_rear_v1`), trạng thái bị che khuất (`occluded`), kích thước/tư thế tương ứng.
* **Nhóm việc đã làm:**
  * Thiết lập môi trường cục bộ, cài đặt gói dữ liệu ca chiều (`install-pack`), kiểm tra trạng thái sẵn sàng (`preflight`) và chạy chuẩn hóa/kiểm tra dữ liệu nhiễu ban đầu (`work_noisy.xml`) để nhận diện lỗi.
  * Tạo task trên CVAT, nạp dữ liệu tiền gán nhãn và rà soát, chỉnh sửa toàn bộ bounding box cùng thuộc tính cho 10 ảnh từ `d22_wb11` đến `d22_wb20`.
  * Xuất dữ liệu định dạng `CVAT for images 1.1` (`oms.xml`) để phục vụ bước gộp bản `before` / `after` của nhóm và chạy bộ công cụ kiểm tra `oms_lab` (`normalize`, `check`).

## Đóng góp và kiểm chéo

* **Đóng góp cụ thể:**
  * Làm sạch toàn bộ lỗi gán nhãn từ tệp `data/prelabels/work_noisy.xml` trên dải ảnh `w11`–`w20`: điều chỉnh lại tọa độ các khung bao bị lệch hoặc thiếu, bổ sung các đối tượng bị bỏ sót và chuẩn hóa mã ghế `seat` (`S3`, `S4`, `S5`) đúng với vị trí thực tế trên hàng ghế sau.
  * Đảm bảo tính nhất quán dữ liệu đầu ra giữa tệp kê khai gói ảnh (`qc/pack_manifest.jsonl`) và tệp xuất `oms.xml` trước khi bàn giao gộp chung với nhóm.
* **Phần kiểm chéo với thành viên khác:**
  * Phối hợp đối chiếu thuộc tính mã ghế (`seat`) giữa lớp nhãn bounding box OMS (`oms.xml`) và lớp nhãn khung xương skeleton pose (`pose.xml`) của thành viên phụ trách Pose trên các ảnh có yêu cầu gắn pose trong phạm vi phụ trách (`d22_wb13.jpg` và `d22_wb20.jpg`) ở bản chốt cuối (`after`), đảm bảo cùng một hành khách trên cả hai lớp nhãn mang cùng mã ghế hợp lệ.
  * Tuân thủ quy trình gán độc lập: không mở xem hay trộn dữ liệu trên các ảnh thuộc tập kiểm tra chéo (`w11`, `w13`, `w15`, `w17`) trước khi thành viên làm độc lập hoàn tất bước xuất dữ liệu.
* **Một ca cụ thể đã giải quyết:**
  * **Ca xử lý trên ảnh `d22_wb13.jpg` (frame 12):** Khi rà soát nhãn tiền xử lý trên ảnh `d22_wb13.jpg`, hệ thống ghi nhận 3 đối tượng dạng khung chữ nhật gồm đối tượng `person` (ID 7) ở phía bên trái, đối tượng `item` (ID 6, thùng hộp) ở phía bên phải gắn `seat: S5`, và vùng `child_seat` ở khu vực ghế trái. Đã tiến hành kiểm tra lại ranh giới khung bao của `person` (ID 7) và `item` (ID 6), xác minh mã ghế `seat` tương ứng từng vùng ghế theo `zoe_rear_v1` để sẵn sàng đối chiếu chéo với skeleton pose của thành viên phụ trách Pose ở bản `after`.

## Bằng chứng

* **Tệp dữ liệu & xuất bản:**
  * `data/prelabels/work_noisy.xml` (tệp tiền gán nhãn nhiễu ban đầu của ca chiều).
  * `exports/before/oms.xml` và `exports/after/oms.xml` (tệp nhãn OMS xuất từ CVAT định dạng `CVAT for images 1.1` sau khi gộp cùng nhóm).
  * `qc/pack_manifest.jsonl` và `work/images.jsonl` (tệp kê khai bộ 20 ảnh làm việc).
* **Ảnh và mã đối tượng tiêu biểu:**
  * Dải ảnh `d22_wb11.jpg` – `d22_wb20.jpg` (tập trung kiểm tra đối chiếu `seat` trên `d22_wb13.jpg` với các annotation `ID 6` - `item` [`seat: S5`], `ID 7` - `person`, và `d22_wb20.jpg`).
* **Tệp log và báo cáo kiểm tra tự động (`oms_lab`):**
  * Kết quả chạy kiểm tra tiền gán nhãn ban đầu trên `work/noisy` (`reports/noisy`): ghi nhận `{"n_images": 10, "n_boxes": 19, "n_poses": 0, "n_error": 3, "n_review": 1}` làm cơ sở xác định các lỗi cần khắc phục.
  * Báo cáo chuẩn hóa và kiểm tra sau chỉnh sửa tại `work/before`, `reports/before` và `work/after`, `reports/after`.