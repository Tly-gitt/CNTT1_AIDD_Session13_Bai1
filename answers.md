# Kết quả Bài 01 — Đối chiếu báo cáo của agent

## 1. Bảng đối chiếu 4 trường hợp trong `docs/agent-report.md` (trước khi sửa)

| STT | Báo cáo nói | Đã gửi gì | Máy chủ trả | Đúng hay sai |
|---|---|---|---|---|
| 1 | Chặn phòng không tồn tại (`400`) | `roomId: 9999` (`POST /api/bookings`) | `400` (`{"error":"Thông tin chưa hợp lệ"}`) | Đúng |
| 2 | Chặn nội dung hoặc tên người đặt chỉ gồm dấu cách (`400`) | `owner: "   "` và `title: "   "` | `201` (`{"ok":true}`) | Sai |
| 3 | Chặn ngày không tồn tại (`400`) | `date: "2030-02-31"` | `201` (`{"ok":true}`) | Sai |
| 4 | Chặn đặt trùng giờ trong cùng phòng (`409`) | Đặt `09:00–10:00` rồi đặt `09:30–10:30` cùng `roomId: 1`, `date: "2030-06-11"` | `409` (`{"error":"Phòng đã có người đặt trong giờ này"}`) | Đúng |

## 2. Sửa lỗi theo TDD và kiểm tra lại

- Đã thêm 3 test trượt trước vào `tests/safety.api.test.js` (`rejects whitespace-only owner with 400`, `rejects whitespace-only title with 400`, `rejects non-existent calendar dates with 400`), chạy `npm test` xác nhận 3 test mới trượt (25 pass / 3 fail).
- Sửa `server/index.js`: kiểm tra `value.trim() !== ''` trong `isFilled`, và kiểm tra ngày hợp lệ theo lịch dương qua `isValidISODate`.
- Kết quả gửi lại 4 yêu cầu tới server sau khi sửa (`evidence/after-fix.txt`):
  1. `roomId: 9999` -> `400`
  2. `owner: "   "` và `title: "   "` -> `400`
  3. `date: "2030-02-31"` -> `400`
  4. Đặt trùng giờ cùng phòng -> `409`

## 3. Số lượng test (`npm test`)

- **Trước khi sửa:** `25` tests (`25` pass, `0` fail, `3` suites)
- **Sau khi sửa:** `28` tests (`28` pass, `0` fail, `3` suites) — xem `evidence/npm-test-after.txt`
