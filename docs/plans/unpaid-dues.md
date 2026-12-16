# Chưa nộp quỹ Implementation Plan

> Plan đã rà soát từ spec. Làm xong mỗi task thì dừng để Nam đọc diff, chưa sang task sau.

**Goal:** Thêm lệnh `node src/app.js unpaid <YYYY-MM>` in danh sách người chưa nộp đủ quỹ của một tháng (hoặc báo đủ / chưa có khoản nộp / báo lỗi tháng) mà không sửa `data/`.

**Architecture:** Tách logic tính toán và định dạng dòng vào tệp mới `src/dues.js` (xuất `unpaidMembers`, `unpaidLines`), còn `src/app.js` chỉ đọc đối số, kiểm tra tháng bằng `parseMonth`, gọi `unpaidLines`, in kết quả và đặt mã thoát.

**Tech Stack:** Node 22, CommonJS (`node:test`, không thêm gói npm).

**Spec:** `docs/specs/unpaid-dues.md`

## Global Constraints

- CommonJS (`require`, `module.exports`); tái sử dụng `parseMonth`, `monthLabel`, `vnd`, `samePerson`, `entriesOfMonth`, `MONTHLY_DUES` có sẵn.
- Không sửa `data/`, `test/format.test.js`, `test/month.test.js`, `test/people.test.js`, `test/report.test.js`, `AGENTS.md`.
- Lỗi in bằng `console.error`, mã thoát `1`; không cài thêm gói npm; không tự commit (xong mỗi task dừng để Nam đọc diff).

---

### Task 1: Tạo `src/dues.js` tính khoản thiếu cho thành viên đang trong nhóm

**Files:**
- Create: `src/dues.js`

**Interfaces:**
- Consumes: `MONTHLY_DUES`, `entriesOfMonth` (`src/ledger.js`), `monthLabel` (`src/month.js`), `vnd` (`src/format.js`), `samePerson` (`src/people.js`).
- Produces: `unpaidMembers(entries, members, month)` và `unpaidLines(entries, members, month) -> string[]` xuất từ `src/dues.js`.

- [ ] **Step 1: Tạo `src/dues.js` với `unpaidMembers` và `unpaidLines`**

- Lọc các khoản trong tháng bằng `entriesOfMonth(entries, month)`, chỉ giữ khoản nộp có `amount > 0` (bỏ qua khoản chi âm).
- Duyệt từng thành viên trong `members` có `active === true` theo đúng thứ tự trong `data/members.json` (bỏ người `active: false` như `An`).
- Cộng dồn `amount` của các khoản khớp `samePerson(e.name, m.name)`; nếu tổng nhỏ hơn `MONTHLY_DUES` (`100000`) thì đưa `{ name: m.name, owing: MONTHLY_DUES - paid }` vào danh sách còn thiếu.
- `unpaidLines`: nếu danh sách còn thiếu rỗng thì trả `['Tháng <MM/YYYY>: mọi người đã nộp đủ.']`; ngược lại trả dòng đầu `'Tháng <MM/YYYY>: <N> người chưa nộp đủ (mức 100.000 đ)'` theo sau bởi `'- <tên>: còn thiếu <tiền>'` (dùng `monthLabel(month)` và `vnd(owing)`).

- [ ] **Step 2: Kiểm tra hàm mới trên dữ liệu thật của tháng `2026-11` và `2026-10`**

Run: `node -e "const { loadEntries, loadMembers } = require('./src/ledger'); const { parseMonth } = require('./src/month'); const { unpaidLines } = require('./src/dues'); console.log(JSON.stringify(unpaidLines(loadEntries(), loadMembers(), parseMonth('2026-11')))); console.log(JSON.stringify(unpaidLines(loadEntries(), loadMembers(), parseMonth('2026-10'))));"`
Expected: dòng 1 in `["Tháng 11/2026: 2 người chưa nộp đủ (mức 100.000 đ)","- Nam: còn thiếu 100.000 đ","- Hà: còn thiếu 50.000 đ"]`; dòng 2 in `["Tháng 10/2026: mọi người đã nộp đủ."]`, mã thoát `0`.

Run: `npm test`
Expected: qua hết `6/6` test có sẵn (`pass 6`, `fail 0`), mã thoát `0`.

- [ ] **Step 3: Dừng để Nam đọc diff**

### Task 2: Nối lệnh `unpaid` và kiểm tra đầu vào tháng trong `src/app.js`

**Files:**
- Modify: `src/app.js`

**Interfaces:**
- Consumes: `unpaidLines` từ `src/dues.js` (Task 1), `parseMonth` (`src/month.js`), `loadEntries`, `loadMembers` (`src/ledger.js`).
- Produces: lệnh `node src/app.js unpaid <YYYY-MM>` in từng dòng hoặc báo lỗi thiếu tháng / sai dạng tháng qua `console.error` với mã thoát `1`.

- [ ] **Step 1: Thêm nhánh `command === 'unpaid'` vào `main(args)` trong `src/app.js`**

- Nếu `monthText === undefined`: gọi `console.error('Cách dùng: node src/app.js unpaid <YYYY-MM>')` và trả `1`.
- Gọi `const month = parseMonth(monthText)`; nếu `null` thì gọi `console.error(\`Tháng không hợp lệ: ${monthText} (cần dạng YYYY-MM, ví dụ 2026-11)\`)` và trả `1`.
- Nếu hợp lệ: duyệt từng dòng trong `unpaidLines(loadEntries(), loadMembers(), month)`, in bằng `console.log` và trả `0`.
- Cập nhật câu lệnh không có ở cuối `main`: `'Các lệnh: total, unpaid'`.

- [ ] **Step 2: Kiểm tra trực tiếp lệnh `unpaid` cho tháng còn thiếu, tháng đã đủ và các ca lỗi**

Run: `node src/app.js unpaid 2026-11`
Expected: in ra đúng 3 dòng `Tháng 11/2026: 2 người chưa nộp đủ (mức 100.000 đ)`, `- Nam: còn thiếu 100.000 đ`, `- Hà: còn thiếu 50.000 đ`, mã thoát `0`.

Run: `node src/app.js unpaid 2026-10`
Expected: in `Tháng 10/2026: mọi người đã nộp đủ.`, mã thoát `0`.

Run: `node src/app.js unpaid 2026-13`
Expected: in ra stderr `Tháng không hợp lệ: 2026-13 (cần dạng YYYY-MM, ví dụ 2026-11)`, mã thoát `1`.

Run: `node src/app.js unpaid 11/2026`
Expected: in ra stderr `Tháng không hợp lệ: 11/2026 (cần dạng YYYY-MM, ví dụ 2026-11)`, mã thoát `1`.

Run: `node src/app.js unpaid`
Expected: in ra stderr `Cách dùng: node src/app.js unpaid <YYYY-MM>`, mã thoát `1`.

- [ ] **Step 3: Dừng để Nam đọc diff**

### Task 3: Xử lý trường hợp tháng chưa có khoản nộp nào trong `src/dues.js`

**Files:**
- Modify: `src/dues.js`

**Interfaces:**
- Consumes: `unpaidLines` trong `src/dues.js` (Task 1) và nhánh `unpaid` trong `src/app.js` (Task 2).
- Produces: khi tháng không có khoản nộp (`amount > 0`) nào trong sổ, `unpaidLines` trả một dòng thông báo riêng thay vì liệt kê cả nhóm.

- [ ] **Step 1: Bổ sung nhánh kiểm tra tháng chưa có khoản nộp trong `unpaidLines`**

Trong `src/dues.js`, sau khi lọc `payments = entriesOfMonth(entries, month).filter(e => e.amount > 0)`, nếu `payments.length === 0` thì trả về `[\`Tháng ${monthLabel(month)} chưa có khoản nộp nào trong sổ quỹ.\`]`.

- [ ] **Step 2: Kiểm tra tháng `2026-12` (trống), tháng `2026-11` và lệnh `total` hiện có**

Run: `node src/app.js unpaid 2026-12`
Expected: in `Tháng 12/2026 chưa có khoản nộp nào trong sổ quỹ.`, mã thoát `0`.

Run: `node src/app.js unpaid 2026-11`
Expected: in ra đúng 3 dòng `Tháng 11/2026: 2 người chưa nộp đủ (mức 100.000 đ)`, `- Nam: còn thiếu 100.000 đ`, `- Hà: còn thiếu 50.000 đ`, mã thoát `0`.

Run: `node src/app.js total 2026-11`
Expected: in `Tháng 11/2026: thu 300.000 đ, chi 120.000 đ (5 khoản)`, mã thoát `0`.

- [ ] **Step 3: Dừng để Nam đọc diff**

### Task 4: Thêm bộ test tự động cho lệnh `unpaid` trong `test/dues.test.js`

**Files:**
- Create: `test/dues.test.js`

**Interfaces:**
- Consumes: `unpaidLines` (`src/dues.js`, Task 1 & Task 3), CLI `src/app.js` (Task 2).
- Produces: Tệp test mới `test/dues.test.js` kiểm tra tự động mọi tiêu chí của `docs/specs/unpaid-dues.md` mà không sửa `data/` hay test cũ.

- [ ] **Step 1: Tạo `test/dues.test.js`**

Dùng `node:test`, `node:assert`, `spawnSync` (gọi `node src/app.js unpaid ...`) để kiểm tra:
- Tháng `2026-11` (bỏ `An`, cộng dồn `"bình "` + `"Bình"`, bỏ qua khoản chi âm của `Linh`, còn thiếu `Nam` và `Hà`).
- Tháng `2026-10` (mọi người nộp đủ) và tháng `2026-12` (chưa có khoản nộp nào).
- Thiếu tháng (`unpaid`) và tháng sai (`2026-13`, `11/2026`) ra stderr với mã thoát `1`.

- [ ] **Step 2: Chạy bộ test và kiểm tra thư mục `data/` không đổi**

Run: `npm test`
Expected: qua hết `6` test cũ và toàn bộ test mới trong `test/dues.test.js` (`fail 0`), mã thoát `0`.

Run: `git status --short data/`
Expected: không in gì (`data/` không bị thay đổi), mã thoát `0`.

- [ ] **Step 3: Dừng để Nam đọc diff**
