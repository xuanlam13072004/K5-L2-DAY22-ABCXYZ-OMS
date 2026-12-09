# Nhóm Day 22 OMS

## Thông tin nhóm

- Tên nhóm theo fork ABCXYZ
- Level L2, ca chiều
- Mã gói đề `class-b`
- URL fork https://github.com/xuanlam13072004/K5-L2-DAY22-ABCXYZ-OMS

## Thành viên

| STT | Họ tên | MSSV | Vai trò và phần việc |
|---:|---|---|---|
| 1 | Nguyễn Xuân Lam | 2A202604051 | **Trưởng nhóm, gán nhãn và review.** Vẽ OMS `w01`–`w05` và pose `w01`, `w03`, `w04`, `w05`. Thu XML của người 1–3 trước và sau review, đối chiếu hai lượt gán trên ảnh gốc, tổng hợp bốn XML và kiểm hồ sơ nộp. |
| 2 | Nguyễn Bình Anh | 2A202604063 | **Gán OMS và pose.** Vẽ OMS `w06`–`w10` và pose `w08`, `w09`, `w13`, `w20`. Kiểm chéo phần gán của người 1. |
| 3 | Lê Quang Vinh | 2A202604059 | **Sửa prelabel OMS.** Đối chiếu `work_noisy.xml` với ảnh gốc trên `w11`–`w20`, sửa nhãn và bổ sung box thiếu. Đối chiếu thuộc tính `seat` giữa box OMS và skeleton ở bản cuối. |
| 4 | Nguyễn Tuấn Minh | 2A202603349 | **Gán độc lập và hỗ trợ QC.** Gán OMS từ ảnh trên `w08`, `w11`, `w13`, `w15`, `w17` và pose trên `w08`, `w13`, `w20` trong task riêng. Bàn giao bản export cho người 1 và cùng ghi bằng chứng vào phiếu QC và review log. |
| 5 | | | |

`wXX` là mã thứ tự ảnh. Ca sáng dùng `d22_waXX.jpg`, ca chiều dùng `d22_wbXX.jpg`. Cả nhóm cùng xem 4 ảnh calibration để thống nhất cách gán.

Mỗi người tạo task trên CVAT local với đúng JPEG được phân công và dùng JSON nhãn tương ứng trong `config/`. Người 3 nạp `data/prelabels/work_noisy.xml` vào task OMS `w11`–`w20`. Người 4 bắt đầu từ ảnh gốc và chỉ xem lượt gán đầu sau khi hai lượt đã export.

Người 1–3 lưu bản `before` trước khi sửa theo review và xuất lại bản `after` sau khi sửa. Xuất ở định dạng CVAT for images 1.1. Trưởng nhóm gom theo tên JPEG, mỗi tên xuất hiện một lần trong từng XML. Mỗi bản OMS có 20 ảnh và mỗi bản Pose có 8 ảnh. Dùng XML của người 4 làm bằng chứng đối chiếu. Xem [các bước kiểm hồ sơ](SUBMISSION.md#kiểm-tra-và-nộp).

Giữ các cột của bảng để lệnh tự kiểm đối chiếu MSSV. Nhóm 4 người để trống hàng số 5. Mỗi thành viên nộp một [báo cáo cá nhân](report/team/MSSV_HoTen.md). Trưởng nhóm kiểm danh sách thành viên, báo cáo và tag trước khi nộp.
