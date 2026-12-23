## Lệnh

- `npm start` chạy API tại gốc device-api. Mở http://localhost:3000/devices để xem thiết bị, nhấn Ctrl+C để dừng.
- `npm test` chạy các ca thử chức năng trên bản sao dữ liệu tạm. Kết quả này chưa kiểm tra cách đặt tên.
- `npm run check` chạy test rồi kiểm tên tệp, đường dẫn và hàm xử lý. Chỉ báo hoàn thành khi lệnh này thoát với mã 0.

## Cấu trúc thư mục

- `src/server.js`: Tệp chính cấu hình server và bảng route.
- `src/routes/devices.js`: Hàm xử lý các yêu cầu liên quan đến thiết bị.
- `src/lib/text.js`: Các hàm dùng chung để xử lý văn bản và mã thiết bị.
- `src/lib/reply.js`: Các hàm dùng chung để trả về kết quả hoặc lỗi.

## Quy ước code

- Tên tệp dùng chữ thường, nối bằng dấu gạch dưới, ví dụ `device_store.js` hoặc `devices.test.js`.
- Đường dẫn route dùng chữ thường, nối bằng dấu gạch ngang, ví dụ `/devices/check-list`.
- Hàm xử lý route đặt tên theo mẫu `on` + việc, ví dụ `onListDevices`.
- Sử dụng `normalizeCode` để chuẩn hóa mã (bỏ khoảng trắng, viết hoa) và `compareCode` để sắp xếp mã (ví dụ `LT-2` đứng trước `LT-10`).
- So sánh tên người mượn bằng hàm `sameName` để bỏ qua hoa thường và khoảng trắng thừa.
- Trả kết quả qua `reply(res, status, data)` và trả lỗi qua `replyError(res, status, code, message)` để đảm bảo đúng cấu trúc `{ ok, data }` hoặc `{ ok, code, message }`.

## Không được làm

- Không sửa tay `data/devices.json` hoặc để chương trình ghi vào đó khi thử vì đây là sổ mượn thật. Chỉ thử trên bản sao tạm.
- Không sửa `scripts/check_names.js` để né lỗi vì đây là luật đặt tên chung của nhóm. Sửa tên vi phạm trong mã.
- Không cài thêm gói npm vì API chỉ dùng thư viện có sẵn của Node.js.
- Không tự commit vì Nam cần xem diff và tự quyết định thay đổi nào được đưa vào kho.
