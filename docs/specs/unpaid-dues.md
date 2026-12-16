# Spec: lệnh in người chưa nộp quỹ tháng

Ngày: 17/12/2026 · Người viết: agent (đã rà soát theo `brainstorm-log.md`) · Người duyệt: Nam · Trạng thái: chờ kiểm tra
Yêu cầu gốc của chị Linh: "Cuối tháng chị phải dò sổ xem ai chưa nộp quỹ. Thêm lệnh in ra ai chưa nộp quỹ tháng."

## User story
Là người giữ quỹ của nhóm, mình muốn in danh sách người chưa nộp đủ quỹ của một tháng kèm số tiền còn thiếu, để nhắn nhắc riêng từng người trước ngày 05 tháng sau.

## Tiêu chí chấp nhận
Chạy ở thư mục `group-fund`, dữ liệu là `data/ledger.json` và `data/members.json` hiện có (`MONTHLY_DUES` = `100.000 đ`, thứ tự thành viên: `Linh`, `Nam`, `Bình`, `Hà`, `An` với `An` có `active: false`). Mỗi tiêu chí: lệnh → từng dòng in ra đúng từng chữ → mã thoát.

1. Tháng có người nộp thiếu và người chưa nộp (tháng 11/2026: chỉ tính `active: true` nên bỏ `An`; cộng dồn `"bình "` + `"Bình"` thành `100.000 đ` qua `samePerson`; `Linh` nộp `150.000 đ` và khoản chi `-120.000 đ` không trừ vào phần đã nộp): `node src/app.js unpaid 2026-11` → in ra đúng 3 dòng: `Tháng 11/2026: 2 người chưa nộp đủ (mức 100.000 đ)`, `- Nam: còn thiếu 100.000 đ`, `- Hà: còn thiếu 50.000 đ` → mã thoát `0`.
2. Tháng mọi người đang trong nhóm đã nộp đủ (tháng 10/2026: cả 4 người `active: true` đều đã nộp `100.000 đ`, khoản chi `-80.000 đ` không ảnh hưởng): `node src/app.js unpaid 2026-10` → in `Tháng 10/2026: mọi người đã nộp đủ.` → mã thoát `0`.
3. Tháng chưa có khoản nộp nào trong sổ quỹ (tháng 12/2026 chưa có bản ghi nào trong `data/ledger.json`): `node src/app.js unpaid 2026-12` → in `Tháng 12/2026 chưa có khoản nộp nào trong sổ quỹ.` → mã thoát `0`.
4. Tháng gõ sai giá trị (tháng ngoài `01`–`12`): `node src/app.js unpaid 2026-13` → in ra stderr `Tháng không hợp lệ: 2026-13 (cần dạng YYYY-MM, ví dụ 2026-11)` → mã thoát `1`.
5. Tháng gõ sai định dạng (không phải `YYYY-MM`): `node src/app.js unpaid 11/2026` → in ra stderr `Tháng không hợp lệ: 11/2026 (cần dạng YYYY-MM, ví dụ 2026-11)` → mã thoát `1`.
6. Thiếu đối số tháng (không gõ tháng): `node src/app.js unpaid` → in ra stderr `Cách dùng: node src/app.js unpaid <YYYY-MM>` → mã thoát `1`.
7. Không ảnh hưởng phần cũ (`total` in đúng như trước và bộ test hiện có qua hết): `node src/app.js total 2026-11` → in `Tháng 11/2026: thu 300.000 đ, chi 120.000 đ (5 khoản)` và `npm test` → qua hết `6/6` test (`pass 6`, `fail 0`) → mã thoát `0`.
8. Lệnh chỉ đọc, không làm thay đổi sổ quỹ và danh sách thành viên trong `data/`: `git status --short data/` → không in gì → mã thoát `0`.

## Ngoài phạm vi
- Tự động gửi tin nhắn nhắc tới từng thành viên.
- Ghi hoặc sửa dữ liệu sổ quỹ và thành viên trong `data/`.
- Chuyển tiền nộp dư từ tháng này sang tháng sau (ví dụ phần dư `50.000 đ` của `Linh` ở tháng 11 không bù sang tháng 12).
- Tính tư cách thành viên theo ngày vào nhóm hoặc ngày rời nhóm (chỉ xét `active` lúc chạy lệnh).
- Giao diện web hoặc đồ họa.

## Ràng buộc (từ AGENTS.md)
CommonJS; lệnh mới tính trong một tệp riêng ở `src/`, `src/app.js` chỉ nối lệnh; dùng `parseMonth`, `monthLabel`, `vnd`, `samePerson` và `MONTHLY_DUES` có sẵn; lỗi in bằng `console.error`, mã thoát `1`; không sửa `data/`; không cài thêm gói npm; không tự commit.

## Các cách đã cân nhắc
- Chọn: lệnh riêng `node src/app.js unpaid <YYYY-MM>` in ra màn hình. Nhỏ nhất, đúng việc chị Linh nhắn nhắc.
- Bỏ: thêm vào lệnh `total`. Báo cáo thu chi dài thêm mà vẫn phải chọn tháng.
- Bỏ: tự gửi tin nhắn nhắc. Cần tài khoản nhắn tin, chị Linh không cần.

## Để người làm tự chọn
Tên hàm, tên tệp mới trong `src/`.
