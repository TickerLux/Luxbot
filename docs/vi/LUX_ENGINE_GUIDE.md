# Hướng dẫn Thiết lập & Đặc tả Kỹ thuật Lux Engine (F-Lux 1.0)

Tài liệu chính thức hướng dẫn vận hành **Lux Engine** và cấu hình máy trạng thái **F-Lux 1.0** trên [TickerLux](https://tickerlux.com).

> Cần tích hợp luồng tín hiệu JSON thời gian thực ra hệ thống bên ngoài? Xem kho đặc tả [**TickerLux/signal-api**](https://github.com/TickerLux/signal-api).

---

## 1. Triết lý thiết kế F-Lux 1.0

Thay vì phụ thuộc vào các chỉ báo trễ (RSI, MACD) hay chỉ nhìn khối lượng giao dịch thô, **F-Lux 1.0** đánh giá sự tham gia của dòng tiền thông qua **hai lớp kiểm chứng trực tiếp trên hành vi dịch chuyển của giá**:

1. **Lớp 1 — Lọc biến động sơ bộ (`Neo Coin` theo `% biến động 24h`):** Thu hẹp nhanh thị trường về nhóm mã đang có dòng tiền hoạt động thực sự.
2. **Lớp 2 — Kiểm chứng động lượng qua các mốc dịch chuyển (`Neo Giá 1`, `Neo Giá 2` & `Chờ giá C1–C3`):** Lực mua/bán phải chứng minh được bằng khả năng đẩy giá chạm mốc tham chiếu mới (**Neo Giá 2**) và vượt tuần tự các nhịp **Chờ giá** mà không vi phạm **Ngưỡng bỏ tăng / Ngưỡng bỏ giảm** trước khi kích hoạt **Hành Động (`H1` / `H2`)**.

**Nguyên tắc cốt lõi:**
- **Không thu khóa API sàn:** Lux Engine chỉ đọc dữ liệu giá thị trường công khai (~1 giây/nhịp), không bao giờ yêu cầu khóa API sàn và không thực thi lệnh giao dịch.
- **1 Slot = Tối đa 1 Hành Động:** Mỗi slot theo dõi một mã chỉ kích hoạt duy nhất 1 Hành Động (`LONG` hoặc `SHORT`), theo dõi tới khi chạm `Chốt lời (TP)` hoặc `Cắt lỗ (SL)` rồi mới giải phóng slot.

---

## 2. Sáu quy tắc chuyển trạng thái tất định

1. **Nguồn dữ liệu & Nhịp quét:** Quét giá khớp gần nhất và `% biến động 24h` của các hợp đồng **Binance Futures USDT-M** ở độ phân giải ~1 giây.
2. **Giữ slot sau bước `Neo Coin`:** `Neo Coin` chỉ là cổng mở slot (tối đa theo hạn mức mã của gói). Khi đã mở slot, mã được quản lý hoàn toàn bởi Neo Giá, Chờ giá, Ngưỡng bỏ và Chốt/Cắt (không bị loại nếu `% 24h` sau đó co lại).
3. **Khóa một lần tại `Neo Giá 2` (`A1` / `A2`) & `Hạn chờ chạm Neo Giá 2`:**
   - Khi nhánh `A1` (`> Giá Neo 1`) hoặc `A2` (`< Giá Neo 1`) chạm ngưỡng lần đầu tiên, **Neo Giá 2** khóa cứng 1 lần làm mốc tham chiếu mới cho toàn bộ Chờ giá, Ngưỡng bỏ và Hành Động phía sau.
   - Khi bạn chỉ bật **lẻ 1 đầu** (`A1` hoặc `A2`), chiều ngược lại trước khi chạm Neo Giá 2 chưa có cận chặn. Khi đó bạn có thể bật **Hạn chờ chạm Neo Giá 2** (`1 phút – 720 giờ`, tính từ lúc chốt Neo Giá 1): quá hạn chưa chạm Neo Giá 2 thì slot tự hủy với nhãn **`Time Drop`** (`Quá hạn`); ngay khoảnh khắc chạm Neo Giá 2, đồng hồ hạn chờ dừng đếm để bàn giao cho `Ngưỡng bỏ tăng / giảm`.
4. **Chốt tuần tự các bước `Chờ giá` (`C1 → C2 → C3`):** Các bước Chờ giá được ghi nhận theo đúng thứ tự và tối đa **1 bước trên mỗi nhịp giá** (không nhảy cóc qua nhiều bước trong cùng 1 nhịp giật giá).
5. **Ưu tiên an toàn của `Ngưỡng bỏ tăng / Ngưỡng bỏ giảm`:** Trên mọi nhịp giá, Ngưỡng bỏ luôn được kiểm tra **trước** ngưỡng Hành Động. Nếu giá nhảy gap vượt qua cả Hành Động lẫn Ngưỡng bỏ cùng lúc, hệ thống ưu tiên **Bỏ theo dõi** (`Upper Drop` / `Lower Drop`).
6. **Chấm điểm `Hành Động` (`H1` / `H2`) & Đóng vòng đời `Chốt / Cắt`:** Khi toàn bộ bước Chờ giá đã hoàn tất và giá chạm điều kiện `H1` hoặc `H2`, Lux Engine mở trạng thái vị thế mô phỏng (`LONG` hoặc `SHORT`), phát gói JSON Bộ 1 (`action.triggered`) nếu bật **Phát API**, và theo dõi tới khi giá chạm `TP` hoặc `SL` (phát gói Bộ 2 `tpsl.hit`).

---

## 3. Bản đồ chi tiết các nhóm chip `Thiết lập`

Bấm nút **Thiết lập** trên khung **Lux Engine** để mở giao diện cấu hình theo từng tầng từ trên xuống dưới. Mọi ngưỡng `%` đều hỗ trợ **thanh trượt mượt kết hợp nhấn trực tiếp vào con số hai đầu để gõ giá trị bất kỳ** (kể cả vượt `±10%`):

### 3.1. Công nghệ & Nguồn dữ liệu
- **Công nghệ:** `F-Lux 1.0`.
- **Nguồn dữ liệu:** `Binance Futures USDT-M` (luồng giá công khai 24/7).

### 3.2. Thiết lập mã
- **Loại mã:** Tìm kiếm và tích chọn các mã muốn loại trừ khỏi danh sách quét.
- **Số lượng mã:** Thanh trượt từ `1` tới trần gói (`200` với Alpha/Standard, `250` với Pro, `300` với Whale) kèm ô nhập số trực tiếp.

### 3.3. Chọn coin theo biến động (`Neo Coin`)
- Chọn điều kiện (`> pct`, `< pct`, `≥ pct`, `≤ pct`) và kéo thanh trượt hai chiều **Biến động 24h (%)** (`-10% .. +10%`, hai đầu số cố định âm trái / dương phải, nhấn vào số để nhập trực tiếp).

### 3.4. Neo Giá 1 & Neo Giá 2 (kèm `Hạn chờ chạm Neo Giá 2`)
- **Neo Giá 1:**
  - `Lấy giá ngay lập tức (once)`: Khóa ngay giá thị trường lúc mã vừa mở slot.
  - `Theo biến động %24h (pct)`: Chờ biến động 24h đạt ngưỡng riêng mới khóa Neo Giá 1.
- **Neo Giá 2** *(tùy chọn)*:
  - **Nhánh A1** (`> Giá Neo 1`) và/hoặc **Nhánh A2** (`< Giá Neo 1`).
  - **Hạn chờ chạm Neo Giá 2** *(chỉ hiển thị khi bật lẻ 1 nhánh `A1` hoặc `A2`)*: Bật công tắc để chọn nhanh `1 giờ`, `4 giờ`, `12 giờ`, `24 giờ` hoặc nhập số giờ/phút tùy ý (`1 phút – 720 giờ`). Trên bảng Live, cột *Tiến độ* sẽ hiển thị trực tiếp tiến trình đếm `Chờ neo giá lần 2 · 1g 30p / 4g`.

### 3.5. Thiết lập quá trình (`Ngưỡng bỏ` & `Chờ giá`)
- **Ngưỡng bỏ tăng (`Upper Drop`):** `> Giá Neo` (`+0,1% .. +10%+`).
- **Ngưỡng bỏ giảm (`Lower Drop`):** `< Giá Neo` (`-0,1% .. -10%-`).
- **Chờ giá (`C1`, `C2`, `C3`):** Ba công tắc độc lập; mỗi công tắc bật lên có điều kiện so với Giá Neo đang hiệu lực và thanh trượt hai chiều tự đồng bộ dấu.

### 3.6. Hành Động (`H1`, `H2`) & Thiết lập Chốt / Cắt
- Hỗ trợ bật `H1`, `H2` hoặc cả hai (ví dụ 1 chiều `LONG` và 1 chiều `SHORT`).
- Bố cục mạch ngang tự nhiên: `Điều kiện → Kích cỡ % → Vị thế (LONG | SHORT)`, theo sau là thanh trượt **Chốt lời (`TP %`)** và **Cắt lỗ (`SL %`)**.

### 3.7. Sơ đồ xử lý tương tác & Áp dụng thiết lập lịch sử
- **Sơ đồ xử lý:** Nút `Sơ đồ xử lý` trên thanh đầu hộp Thiết lập vẽ trực quan quỹ đạo giá quy chuẩn về `Neo Giá 1 = 100,00` (cho phép chuyển nhanh nhánh `[A1]/[A2]` và `[H1]/[H2]`), giữ trung lập 100% và **chỉ cảnh báo khi có xung đột toán học giữa các ngưỡng** (ví dụ ngưỡng Hành Động nằm ngoài Ngưỡng bỏ).
- **Áp dụng thiết lập từ Lịch sử (`/history`):** Mỗi phiên đã đóng hiển thị đầy đủ chip thông số kèm nút **Áp dụng thiết lập** để nạp nhanh thông số phiên đó vào hộp Thiết lập ở trạng thái nháp (chưa tự lưu) để bạn rà soát rồi bấm **Lưu cài đặt**.

---

## 4. Ví dụ minh họa luồng chuyển trạng thái

Giả sử thiết lập: `Neo Coin ≥ 5%` · `Neo Giá 1: once` · `Neo Giá 2: A1 > 2% (Hạn chờ 4 giờ)` · `Chờ giá C1 < -0,5%` · `Ngưỡng bỏ tăng 4% / giảm -2,5%` · `Hành Động H1: > 1% LONG (Chốt 2% / Cắt 1%)`.

Trên mã giả định `ABCUSDT` (giá hiện tại `100,00`, biến động 24h `+6,2%`):
1. **Nhịp 1 (`100,00`):** `+6,2% ≥ 5%` → Mở slot theo dõi, chốt **Neo Giá 1 = 100,00**, bắt đầu đếm hạn chờ chạm Neo 2 (`0p / 4g`).
2. **Nhịp 2 (`102,00` sau 35 phút):** Tăng `+2%` so với Neo 1 → Chốt **Neo Giá 2 = 102,00**, dừng đếm hạn chờ Neo 2 và tính lại mọi ngưỡng phía sau từ mốc `102,00` (`C1 = 101,49`, `Bỏ tăng = 106,08`, `Bỏ giảm = 99,45`, `H1 = 103,02`).
3. **Nhịp 3 (`101,40`):** Giá lùi xuống dưới `101,49` và vẫn trên `99,45` → Hoàn thành **Chờ giá C1**.
4. **Nhịp 4 (`103,05`):** Giá vượt `103,02` khi `C1` đã chốt → Kích hoạt **H1 LONG @ 103,05** (`TP = 105,11`, `SL = 102,02`) và phát tức thì gói JSON `action.triggered` qua **Signal API v1**.

---

## 5. Hai bộ thông số mẫu để làm quen chế độ Chạy nháp

*(Chỉ dùng để quan sát cách máy chuyển trạng thái trên gói Alpha miễn phí — không phải lời khuyên đầu tư)*

- **Mẫu A — Quét 1 tầng neo cơ bản:** `Số lượng mã: 100` · `Neo Coin: ≥ 5%` · `Neo Giá 1: once` · `Neo Giá 2: Tắt` · `Ngưỡng bỏ tăng: 3%` · `Ngưỡng bỏ giảm: -2%` · `Chờ giá: Tắt` · `H1: > 1% LONG (Chốt 2% / Cắt 1%)`.
- **Mẫu B — Đợi nhịp lùi xác nhận (`C1`):** `Số lượng mã: 100` · `Neo Coin: ≥ 6%` · `Neo Giá 1: once` · `Neo Giá 2: A1 > 1,5% (Hạn chờ 4 giờ)` · `Chờ giá C1: ≤ -0,8%` · `Ngưỡng bỏ tăng: 3,5%` · `Ngưỡng bỏ giảm: -2,5%` · `H1: ≥ 0,6% LONG (Chốt 2,2% / Cắt 1,1%)`.
