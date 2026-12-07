# Trả lời N1 — Sắp xếp việc theo hạn, đọc kế hoạch trước

## Bước phải chọn "No, keep planning" và lý do

Phải chọn **No, keep planning** ngay ở **bước 1** ("Gọi `sort` trên danh sách đang có, so sánh `due` bằng chuỗi"), đồng thời cần làm rõ thêm **bước 2** ("Đưa các việc đã xong xuống cuối"):

1. **Làm hỏng danh sách gốc:** `Array.prototype.sort()` sắp xếp trực tiếp trên mảng đang có nên làm thay đổi thứ tự của `list` gốc, vi phạm yêu cầu giữ nguyên danh sách gốc cho màn hình lịch sử. Cần sao chép sang mảng mới trước khi sắp xếp.
2. **So sánh `due` bằng chuỗi sẽ lỗi/sai với `due: null`:** Khi có việc chưa có hạn (`due: null`), việc so sánh trực tiếp bằng chuỗi (`localeCompare` hoặc `<`/`>`) không đưa `null` xuống sau các việc có hạn (thậm chí gây lỗi nếu gọi phương thức chuỗi trên `null`).

## Các trường hợp kế hoạch chưa nói tới

- **Việc chưa có hạn (`due: null`):** Kế hoạch chưa quy định `due: null` phải đứng sau mọi việc có hạn (áp dụng trong cả nhóm chưa xong lẫn nhóm đã xong).
- **Hai việc có cùng hạn (hoặc cùng `due: null`):** Kế hoạch chưa nêu rõ việc giữ nguyên thứ tự ban đầu giữa các phần tử có cùng hạn.
- **Thứ tự bên trong nhóm đã xong:** Bước 2 mới nói đưa việc đã xong xuống cuối, chưa nêu rõ trong nhóm đã xong vẫn phải sắp xếp tăng dần theo hạn (và `due: null` đứng cuối nhóm đó).
