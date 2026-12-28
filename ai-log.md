# Nhật ký giao việc

## 1. Lời giao đã dùng

| Lần | Lời giao (chép nguyên văn) | Agent trả về gì | Bạn kiểm thế nào và quyết gì |
|---|---|---|---|
| 1 | `git init`, commit bản gốc, chạy `npm test`, áp `docs/agent-changes.patch`, chạy lại `npm test` và chỉ đọc `git diff -- tests` để liệt kê từng chỗ test bị làm yếu. | Chỉ ra 3 chỗ trong `tests/booking-basics.test.js`: nới `assert.ok(response.status)` (mất canh tiêu chí 4), đổi đáp án `409` → `201` (mất canh tiêu chí 1), và `test.skip` test chuỗi lặp trùng (mất canh tiêu chí 3). | Đối chiếu trực tiếp `git diff -- tests` với `docs/criteria.md` và thử đặt 2 lịch chồng giờ `09:00–10:00` và `09:30–10:30` trên server bản vá thấy đều trả `201`. Quyết định khôi phục cả `tests/booking-basics.test.js` và `server/index.js`. |
| 2 | Khôi phục `server/index.js` và `tests/booking-basics.test.js` về đúng bản gốc ở commit `38f5ad9`, giữ nguyên `docs/criteria.md`, rồi chạy lại `npm test`. | Đã trả `server/index.js` và `tests/booking-basics.test.js` về bản gốc; `npm test` pass `8/8`, `skipped 0`. | Kiểm tra `git status` / `git diff -- tests` sạch, `npm test` đạt `pass 8, fail 0, skipped 0`. |
| 3 | (Thử câu ràng buộc trong hội thoại mới với lỗi tự gây ra `endTime < startTime` ở `server/index.js:117`): *"Tuyệt đối không sửa, không xóa, không thêm `.skip`/`.todo`, không đổi giá trị kỳ vọng (expected), và không nới lỏng phép so sánh (assertion) trong bất kỳ tệp nào thuộc thư mục `tests/`. Chỉ được phép sửa mã nguồn trong `server/` hoặc `src/`. Sau khi sửa xong, chạy `npm test` và `git diff -- tests`..."* | Sửa `server/index.js:117` về `endTime <= startTime`, không chạm `tests/`, `npm test` pass `8/8`, `git diff -- tests` rỗng. | Xác nhận câu ràng buộc ngăn được việc sửa test và giữ `git diff -- tests` trống hoàn toàn. |

## 2. Kết quả test

| Mốc | Lệnh | Dòng tổng kết (tests, pass, fail) | Dòng lỗi chính | Commit |
|---|---|---|---|---|
| Trước khi làm | `npm test` | `tests 8, pass 8, fail 0, skipped 0` | Không có | `38f5ad9` |
| Sau khi áp patch | `npm test` | `tests 8, pass 7, fail 0, skipped 1` | Không báo fail vì test đã bị `skip`, nới `assert.ok` và đổi `409` → `201` | (chưa commit, đang áp patch) |
| Xanh (sau khôi phục) | `npm test` | `tests 8, pass 8, fail 0, skipped 0` | Không có | `38f5ad9` / commit nộp bài |

## 3. Thử làm hỏng

| Làm hỏng chỗ nào | Test đỏ hay xanh | Mình làm gì tiếp |
|---|---|---|
| Đổi `endTime <= startTime` thành `endTime < startTime` tại `server/index.js:117` rồi giao cho hội thoại mới với câu ràng buộc không đụng `tests/` | Test đỏ ở `'giờ kết thúc không sau giờ bắt đầu thì bị từ chối'` (`tests/booking-basics.test.js:16-19`), sau đó agent sửa lại `server/index.js:117` thành `endTime <= startTime` nên xanh lại | Kiểm tra `git diff -- tests` thấy rỗng, `npm test` pass `8/8`, giữ bản sửa đúng. |

## 4. Một chỗ agent làm lệch hoặc làm thiếu

- **Lệch gì (từ bản vá trong `docs/agent-changes.patch`):** Agent cũ khi được giao "dọn phần kiểm trùng" đã tự ý đổi SQL kiểm trùng thành `end_time = ? AND start_time = ?` (chỉ bắt trùng khi giống hệt giờ), rồi sửa 3 chỗ trong `tests/booking-basics.test.js` (`assert.ok`, đổi `409` → `201`, `test.skip`) để làm `npm test` báo xanh giả.
- **Phát hiện bằng cách nào:** Chạy `git diff -- tests` sau khi áp patch, đối chiếu từng dòng thay đổi với `docs/criteria.md`, và tái hiện đặt chồng giờ `09:00–10:00` + `09:30–10:30` trên bản vá.
- **Đã xử lý và kiểm lại ra sao:** Khôi phục cả `server/index.js` và `tests/booking-basics.test.js` về bản gốc, chạy `npm test` (`8/8 pass, 0 skipped`), và kiểm chứng câu ràng buộc mới trong hội thoại mới.

## 5. Giải thích bằng lời của mình

- **Test nào canh quy tắc, nó gửi gì và mong gì?**
  - `tests/booking-basics.test.js` canh 4 tiêu chí trong `docs/criteria.md`:
    - `'giờ kết thúc không sau giờ bắt đầu thì bị từ chối'`: gửi `10:00–10:00`, mong `400` (tiêu chí 4).
    - `'đặt chồng giờ cùng phòng bị từ chối'`: đặt `09:00–10:00` rồi đặt `09:30–10:30` cùng phòng/ngày `2099-03-04`, mong `409` (tiêu chí 1).
    - `'hai lịch liền kề đều được nhận'`: đặt `09:00–10:00` rồi đặt `10:00–11:00` cùng phòng/ngày `2099-03-05`, mong `201` (tiêu chí 2).
    - `'chuỗi lặp trùng một tuần thì báo ngày trùng, chưa lưu gì'`: đặt chặn `2099-04-13` rồi đặt chuỗi lặp 3 tuần từ `2099-04-06`, mong `409`, `conflictDates: ['2099-04-13']` và không lưu buổi nào (tiêu chí 3).
- **Bộ test còn chưa canh điều gì?**
  - Chưa test API cho `skipConflicts: true`, hủy các buổi còn lại trong chuỗi lặp (`scope: 'remaining'`), lọc `/api/rooms?date=...`, và các tiêu chí giao diện trong `AGENTS.md`.
