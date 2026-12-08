# Báo cáo cá nhân — Day 22 OMS

- **Họ và tên:** Nguyễn Tuấn Minh
- **MSSV:** 2A202603349
- **Vai trò:** Thành viên 4 — gán độc lập OMS/Pose và hỗ trợ QC

## Phạm vi công việc phụ trách

- Gán độc lập OMS trên 5 ảnh ca chiều: `d22_wb08.jpg`, `d22_wb11.jpg`, `d22_wb13.jpg`, `d22_wb15.jpg`, `d22_wb17.jpg`.
- Gán Pose độc lập trên 3 ảnh ca chiều: `d22_wb08.jpg`, `d22_wb13.jpg`, `d22_wb20.jpg`.
- Tệp bằng chứng gốc:
  - OMS: `exports/nguoi-4/before/oms.xml` và `exports/nguoi-4/after/oms.xml`
  - Pose: `exports/nguoi-4/before/pose.xml` và `exports/nguoi-4/after/pose.xml`
- Áp dụng seat map `zoe_rear_v1`: `S3` cho vùng ghế bên trái, `S5` cho vùng ghế bên phải; không suy ghế cho các vùng không quan sát được.

## Đóng góp và kiểm chéo

- Gán đầy đủ nhãn `person`, `child_seat` và `item`, đồng thời điền các thuộc tính `seat`, `age`, `belt` và `can_review` cho các hộp bao OMS thuộc 5 ảnh được phân công.
- Trên `d22_wb08.jpg`, xác định 1 trẻ tại `S3`, 1 người lớn tại `S5` và hộp `child_seat` tại `S3`.
- Trên `d22_wb11.jpg`, gán 1 người lớn tại `S3` và 1 người lớn tại `S5`.
- Trên `d22_wb13.jpg`, gán trẻ/hộp ghế trẻ em tại `S3` và vật phẩm tại `S5`.
- Trên `d22_wb15.jpg`, gán người lớn tại `S3`, trẻ cùng ghế trẻ em tại `S5`.
- Trên `d22_wb17.jpg`, gán trẻ/hộp ghế trẻ em tại `S3` và ghế trẻ em tại `S5`.
- Đối chiếu OMS hai lượt trên các ảnh `d22_wb08`, `d22_wb11`, `d22_wb13`, `d22_wb15`, `d22_wb17` với phiên bản sau review trong `exports/nguoi-3/after/oms.xml` (riêng `d22_wb08` đối chiếu với phần gán của Người 1/Người 2). Các nhãn, mã ghế và thuộc tính chính nhất quán; đã điều chỉnh lại bố cục và tọa độ box khi cần để sát người hoặc vật thể trong ảnh.
- Kiểm chéo Pose độc lập theo skeleton 17 điểm trên `d22_wb08.jpg`, `d22_wb13.jpg` và `d22_wb20.jpg`, đối chiếu cùng ảnh trong bản của nhóm để xác nhận số skeleton, mã ghế và trạng thái khớp.
- Tại `d22_wb08.jpg`, đã cập nhật điểm ngoài/che khuất theo quan sát thực tế: điểm vai trái ngoài tầm quan sát được đánh dấu `outside`, đồng thời giữ các điểm chân ngoài mép ảnh ở trạng thái `outside=1`.
- Tại `d22_wb13.jpg`, đã đánh dấu các khớp trên đầu/cánh tay nằm ngoài vùng quan sát hoặc bị che khuất bằng `outside/occluded` thay cho trạng thái visible; các khớp thân và chân còn nhìn thấy được giữ nguyên trạng thái visible.
- Tại `d22_wb20.jpg`, đã kiểm tra và đánh dấu điểm khuỷu tay phải bị che khuất bằng `occluded=1`.

## Kết quả kiểm tra và xử lý

- Hai bản export của Người 4 đều đúng định dạng CVAT for images 1.1 và có kích thước ảnh `960x640`.
- Bản OMS độc lập gồm 5 ảnh được phân công; bản Pose độc lập gồm 3 ảnh pose_required.
- Các pose đã gán đủ 17 nhãn khớp cho từng skeleton thuộc scope. Không đặt điểm outside tại tọa độ `(0, 0)`; đối với điểm ngoài hình, giữ cặp tọa độ CVAT và bật cờ `outside=1`.
- Mã ghế của skeleton được soát trùng với `person` hoặc `child_seat` tại cùng ghế trong bản OMS.
- Mở các export trước/sau không phát hiện thay đổi nhãn toàn cục ngoài phạm vi sửa, định dạng và trạng thái khớp ngoài/che khuất; các thay đổi tọa độ chỉ được dùng để cải thiện hộp bao sát cạnh đối tượng.

## Bằng chứng

- Phạm vi OMS độc lập:
  - `d22_wb08.jpg`, `d22_wb11.jpg`, `d22_wb13.jpg`, `d22_wb15.jpg`, `d22_wb17.jpg`
- Phạm vi Pose độc lập:
  - `d22_wb08.jpg`, `d22_wb13.jpg`, `d22_wb20.jpg`
- Bản trước và sau: `exports/nguoi-4/before/oms.xml`, `exports/nguoi-4/after/oms.xml`, `exports/nguoi-4/before/pose.xml`, `exports/nguoi-4/after/pose.xml`
- Mã ghế và quy tắc quan sát: `config/seat_maps/zoe_rear.json`
- Kết quả đối chiếu OMS: `exports/nguoi-3/after/oms.xml`
- Vai trò và phân công trong nhóm: `TEAM.md`
