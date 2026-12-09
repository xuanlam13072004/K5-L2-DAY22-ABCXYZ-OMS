# Báo cáo cá nhân Day 22 OMS

- **Họ và tên** Nguyễn Xuân Lam
- **MSSV** 2A202604051
- **Vai trò** Người 1, trưởng nhóm

## Phần việc phụ trách

Gán 5 ảnh OMS từ `d22_wb01.jpg` đến `d22_wb05.jpg` và 4 ảnh Pose số 01, 03, 04, 05 trên CVAT local. Xuất và lưu hai lượt XML để đối chiếu trước và sau review.

## Đóng góp và kiểm chéo

- Phần OMS cá nhân có 8 box. Phần Pose có 5 skeleton, mỗi skeleton 17 điểm.
- Sửa skeleton bên phải trong `d22_wb03.jpg` từ S3 sang S5 để khớp người trong OMS. Bật `can_review` cho box trẻ trong `d22_wb04.jpg` và `d22_wb05.jpg`. Checker sau sửa báo 0 ERROR và hai `R_PENDING` tương ứng với hai cờ đã bật.
- Điều phối ghép bốn XML chung theo tên ảnh. Phần tổng hợp đối chiếu 5 ảnh OMS và 3 ảnh Pose gán độc lập, ghi bất đồng và quyết định trong báo cáo nhóm.

## Bằng chứng

[OMS trước](../../exports/nguoi-1/before/oms.xml) · [OMS sau](../../exports/nguoi-1/after/oms.xml) · [Pose trước](../../exports/nguoi-1/before/pose.xml) · [Pose sau](../../exports/nguoi-1/after/pose.xml) · [Báo cáo nhóm](group_report.md)
