# Nhật ký giao việc

## 1. Lời giao đã dùng

| Lần | Lời giao (chép nguyên văn) | Agent trả về gì | Bạn kiểm thế nào |
|---|---|---|---|
| 1 | Đối chiếu 4 dòng trong `docs/agent-report.md` với hành vi thật của `server/index.js` bằng cách chạy server và gửi 4 yêu cầu thử `POST /api/bookings`. | Báo cáo 2 dòng đúng (phòng không tồn tại 400, trùng giờ 409) và 2 dòng sai (dấu cách và ngày `2030-02-31` vẫn trả 201). | Tự chạy server ở cổng 5191, gửi 4 request thật và lưu kết quả vào `evidence/before-fix.txt`. |
| 2 | Viết test trượt trước cho 2 trường hợp sai (tên/nội dung chỉ gồm dấu cách, ngày không tồn tại theo lịch) trong `tests/safety.api.test.js`, chạy `npm test` thấy trượt rồi mới sửa `server/index.js`, sau đó gửi lại 4 yêu cầu và chạy lại `npm test`. | Thêm 3 test trong `tests/safety.api.test.js`, xác nhận 3 test trượt (25/28 pass), sau đó sửa `isFilled` dùng `.trim()` và thêm `isValidISODate` trong `server/index.js`. | Chạy `npm test` (28/28 pass, lưu `evidence/npm-test-after.txt`) và chạy lại server gửi 4 request (đều trả 400/409 đúng quy tắc, lưu `evidence/after-fix.txt`). |

## 2. Một chỗ agent làm lệch hoặc làm thiếu

- Lệch gì: Trong `docs/agent-report.md` ban đầu, agent báo cáo đã chặn cả 4 trường hợp và `npm test` qua, nhưng thực tế `server/index.js` thiếu `.trim()` ở `isFilled` và chỉ kiểm tra regex `/^\d{4}-\d{2}-\d{2}$/` nên `2030-02-31` và `"   "` vẫn trả `201`.
- Phát hiện bằng cách nào: Gửi request thật tới `POST /api/bookings` trên server đang chạy (`evidence/before-fix.txt`) và đối chiếu với `server/index.js`.
- Đã xử lý và kiểm lại ra sao: Viết 3 test tái hiện lỗi cho fail trước, sửa `server/index.js`, chạy lại `npm test` (25 -> 28 test đều pass) và gửi lại 4 request kiểm tra trực tiếp trên server (`evidence/after-fix.txt`).
