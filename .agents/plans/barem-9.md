# Plan: Barem 9.0 + Bonus

## Quyết định đã chốt

| Nhóm                | Điểm tối đa | Cấu phần                                      |
| ------------------- | ----------- | --------------------------------------------- |
| Daily Worklog       | 1.0         | Bắt buộc. Thiếu Daily Worklog thì nhóm bằng 0 |
| Proposal / Workshop | 4.5         | Architecture 3.0 + Workshop 1.0 + Demo 0.5    |
| Thái độ / Tác phong | 2.0         | Thái độ 1.0 + Tuân thủ nội quy 1.0            |
| Chuyên cần          | 1.5         | Office 0.5 + Event 1.0                        |
| **Tổng chính**      | **9.0**     |                                               |

Bonus cộng độc lập, không giới hạn tổng:

- Bonus hoàn thành +0.5: Thái độ 2.0, Chuyên cần 1.5, Project hoàn chỉnh.
- Blog cá nhân +0.6: 1 bài được duyệt; viết thêm không cộng, không trừ; admin duyệt trong 3 ngày.
- Speaker +1.0: cộng 1 lần; speak thêm không cộng, không trừ.

Quy định khác:

- Ngưỡng FCAJ Challenger giữ nguyên **tối thiểu 7.0/10**.
- Blog không còn bắt buộc, bỏ mức trừ Blog, bỏ khỏi điều kiện nhận mộc. Giữ checklist và minh chứng Blog, chuyển sang trang Bonus.
- Mức trừ 8 phần template: sơ sài −0.2, không rõ ràng (kể cả thiếu ảnh console) −0.3; mỗi phần tối đa 1 lần. Phần Worklog trừ vào Daily Worklog; các phần còn lại trừ vào Workshop 1.0. Bỏ mức trừ ảnh console 0.5.
- Vắng không phép (Approved nhưng không lên, check-in bảo vệ sau 09:30): −0.25/buổi vào Office. Chưa đủ 10 buổi: −0.1/buổi thiếu. Tổng trừ tối đa hết 0.5 Office. Từ buổi vắng thứ 4: trừ thêm Thái độ tùy mức độ.
- Rời văn phòng quá 1 tiếng: hủy buổi, −0.2 Thái độ, buổi đó không tính vào số buổi Office hợp lệ, không trừ thêm 0.25.

## File cập nhật

- `_shared/internship/barem/`: `score-structure`, `scoring-rules`, `deductions`, `attendance`, `bonus`.
- `scoring/`: `attentions`, `workshop`, `attitude-style`, `bonus`, `index`.
- `project/`: `content`, `requirement`.
- `instructions/`: `(completion)/fcaj-submission`, `(in-office)/attendance`.
- `regulations/`: `time`, `diligence`, `inout`.
- `violations`, `review/summary`, `review/acknowledgement`, `internship`.

## Kiểm tra

Prettier, `blume validate --strict`, `blume check --strict --isolated`, `blume build --isolated`, rà lại số liệu cũ trong `contents/`.
