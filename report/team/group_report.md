# Báo cáo nhóm Day 22 OMS

## Seat map và bộ dữ liệu

Nhóm học Level L2, ca chiều, gói `class-b`, gồm 20 ảnh `d22_wb01.jpg`–`d22_wb20.jpg`. Tám ảnh dành cho Pose là 01, 03, 04, 05, 08, 09, 13 và 20. Dữ liệu là ảnh cabin tổng hợp SVIRO / DFKI, giấy phép CC BY-NC-SA 4.0. [Manifest gói ảnh](../../qc/pack_manifest.jsonl) · [Giấy phép](../../data/licenses/SVIRO.md)

Seat map `zoe_rear_v1` dùng cho camera hàng sau. S3 là bên trái ảnh, S4 là giữa, S5 là bên phải. Chọn ghế theo vị trí hông trên bệ ghế. Camera này loại S1 và S2. [Seat map](../../config/seat_maps/zoe_rear.json)

## Before/after và ca khó

| Chỉ số checker | Before | After |
|---|---:|---:|
| Ảnh OMS | 20 | 20 |
| Box OMS | 35 | 39 |
| Ảnh Pose | 8 | 8 |
| Skeleton | 10 | 9 |
| ERROR | 3 | 0 |
| REVIEW | 4 | 8 |

- **OMS.** Bản trước có S1 sai layout ở `d22_wb11.jpg` và thiếu `belt` ở `d22_wb12.jpg`, `d22_wb19.jpg`. Bản sau đã sửa cả ba. Trên 5 ảnh gán độc lập 08, 11, 13, 15, 17, ghép được cả 14 box theo lớp và ghế với bản chính. IoU giữa hai lượt gán nằm trong khoảng 0,889–0,987. Giá trị này đo độ trùng giữa hai bản gán của nhóm. Ở ảnh 08 và 13, hai lượt khác cờ che khuất của ghế trẻ em. Quan sát trẻ che một phần ghế nên giữ `occluded=1`. [OMS độc lập](../../exports/nguoi-4/before/oms.xml)
- **Pose `d22_wb13.jpg`.** Cả hai lượt để ID 1–5 ở `outside`. Ảnh gốc cho thấy trẻ nằm sâu trong ghế và vùng đầu rất tối. Skeleton chính `b3c031e8f6ed0651-p1` có 7 điểm nhìn thấy nhưng thiếu mốc đầu nên thuộc `OUT_OF_SCOPE`. Bản sau vẫn có ảnh trong XML Pose và giữ box trẻ ở OMS.
- **Pose `d22_wb08.jpg` và `d22_wb20.jpg`.** Chốt S5 cho skeleton bên phải theo box OMS. Khi so hai lượt trước khi chốt, khoảng lệch lớn nhất giữa các điểm cùng được đánh dấu `visible` là 34,6 px ở ảnh 08 và 26,9 px ở ảnh 20. Trên ảnh 08, điểm 7 của trẻ chuyển sang `occluded` theo mốc cổ và mép áo. Điểm 3 của người lớn giữ `occluded` do tóc che, điểm 5 giữ `outside` do thiếu mốc tai. Trên ảnh 20, giữ điểm 4 là `outside` và điểm 12 là `occluded`. Dùng tọa độ cổ chân của lượt độc lập vì gần vị trí ống quần tiếp giáp giày hơn. [Pose độc lập](../../exports/nguoi-4/before/pose.xml) · [Review log](../../qc/review_log.csv)
- **Ca khó khác.** Hai skeleton trên `d22_wb03.jpg` đã được sửa từ S3/S3 thành S3/S5. `d22_wb09.jpg` có một người ở S5 và một ghế trẻ em trống ở S3. XML cuối giữ skeleton S5 theo ảnh và box OMS.

Hai bản nguồn của người 2 có cùng nội dung gán nhãn. Trên ảnh 08, cờ `can_review` đã bật ở cả hai XML nhận được, nên thay đổi người 2 mô tả trong báo cáo cá nhân không xuất hiện trong số liệu so sánh hai bản nhóm.

## QC và quyết định bàn giao

**Đề xuất Release theo QC nội bộ.** Bản sau có 0 ERROR và cả 8 mục REVIEW đều là `R_PENDING` do `can_review=true` trên các box trẻ. Các bất đồng Pose ở ảnh 08 và 20 đã được đối chiếu với ảnh gốc. Ở `d22_wb15.jpg`, giữ box và cờ `occluded` của người S3 vì phần đầu và chân bị cắt bởi mép ảnh. Phiếu QC có bằng chứng cho đủ 8 mục và review log đã chốt các mục phát hiện. Coach sẽ đối chiếu với gold để tính tỷ lệ lỗi và quyết định kết quả chấm. [Phiếu QC](../../qc/qc_form.csv) · [Review log](../../qc/review_log.csv)

## Phân công và lệnh chạy lại

Người 1 gán OMS 01–05, Pose 01, 03, 04, 05 và tổng hợp. Người 2 gán OMS 06–10, Pose 08, 09, 13, 20. Người 3 sửa OMS 11–20. Người 4 gán độc lập để đối chiếu. Khi ghép, dùng ảnh đúng phần phụ trách và ghép theo tên JPEG, vì XML của một số thành viên chứa cả khung hình của phần khác. [Phân công](../../TEAM.md)

Chạy từ gốc repo trong môi trường `.venv`.

```powershell
python -m oms_lab strip-metadata
python -m oms_lab normalize --input exports/before --manifest work/images.jsonl --out work/before
python -m oms_lab check --input work/before --out reports/before --config config/lab.yaml
python -m oms_lab normalize --input exports/after --manifest work/images.jsonl --out work/after
python -m oms_lab check --input work/after --out reports/after --config config/lab.yaml --fail-on-confirmed-errors
python -m oms_lab compare --before reports/before --after reports/after --out reports/compare
python -m oms_lab verify-submission
```
