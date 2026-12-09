\# Báo cáo cá nhân — Day 22 OMS



\- \*\*Họ và tên:\*\* Nguyễn Bình Anh

\- \*\*MSSV:\*\* 2A202604063

\- \*\*Vai trò:\*\* Thành viên 2 — Gán OMS và Pose (Ca chiều, gói đề `class-b`)



\## 1. Phạm vi công việc thực hiện

\- \*\*Task OMS (`exports/nguoi-2/\*/oms.xml`):\*\* Gán nhãn hộp bao (`person`, `child\_seat`, `item`) cùng các thuộc tính `seat`, `age`, `belt`, `can\_review` trên 5 ảnh `d22\_wb06.jpg` – `d22\_wb10.jpg`.

\- \*\*Task Pose (`exports/nguoi-2/\*/pose.xml`):\*\* Gán khung xương 17 điểm khớp và gán thuộc tính `seat`, trạng thái `visible` / `occluded` / `outside` trên 4 ảnh `d22\_wb08.jpg`, `d22\_wb09.jpg`, `d22\_wb13.jpg`, `d22\_wb20.jpg`. Bản XML của ảnh `d22\_wb09.jpg` có một skeleton ở ghế S5, khớp box OMS và ảnh gốc.



\## 2. Kết quả kiểm tra tự động và xử lý lỗi

\- Đã chạy `oms\_lab normalize` và `oms\_lab check` với cấu hình `config/lab.yaml` cho cụm ảnh phụ trách: đạt \*\*0 lỗi `ERROR`\*\*.

\- \*\*Xử lý cảnh báo `REVIEW`:\*\* Phát hiện cảnh báo `R\_CHILD\_REVIEW\_FLAG` tại hộp bao trẻ em (`845c2db7baf30990-b2`, ghế `S3`) trên ảnh `d22\_wb08.jpg` do chưa bật cờ review. Đã cập nhật `can\_review=true` trên CVAT, xuất lại bản `after` và xác nhận chuyển sang trạng thái hợp lệ `R\_PENDING` (`can\_review is set`).

\- \*\*Xử lý điểm khớp ngoại biên/che khuất:\*\* Đánh dấu `outside` cho 2 điểm cổ chân người lớn bị cắt ở mép dưới ảnh `d22\_wb08.jpg` (`S5`), và `occluded` cho các điểm khớp bị che khuất trên `d22\_wb13.jpg` (`S3`) và `d22\_wb20.jpg` (`S5`).



\## 3. Kết quả kiểm chéo phần gán của Người 1 (`d22\_wb01.jpg` – `d22\_wb05.jpg`)

\- Đối chiếu trực tiếp 5 ảnh OMS (`d22\_wb01`–`d22\_wb05`) và 4 ảnh Pose (`d22\_wb01`, `d22\_wb03`, `d22\_wb04`, `d22\_wb05`) trong `exports/nguoi-1/after/`:

&#x20; - \*\*Mã ghế (`seat`):\*\* Toàn bộ đối tượng bên trái và bên phải hàng ghế sau được gán nhất quán `S3` và `S5` theo tọa độ camera, khớp đồng bộ giữa hộp bao OMS và khung xương Pose.

&#x20; - \*\*Thuộc tính trẻ em và dây đai:\*\* Các trường hợp trẻ em và ghế trẻ em (`child\_seat`) được gán đúng nhãn, bật `can\_review=true` đầy đủ; không phát sinh lỗi `ERROR` hay lệch điểm giải phẫu trên cụm ảnh của Người 1.

