# Bộ Điều Khiển Quạt & Giám Sát Nhiệt Độ HPE ProLiant DL380 Gen9 (iLO 4) 🚀

[🇻🇳 Xem bản Tiếng Việt](README.vi.md) | [🇬🇧 English Version](README.md)

[![Next.js](https://img.shields.io/badge/Next.js-16%20LTS-black?logo=next.js)](https://nextjs.org/)
[![Node.js](https://img.shields.io/badge/Node.js-22%20LTS-green?logo=node.js)](https://nodejs.org/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.7-blue?logo=typescript)](https://www.typescriptlang.org/)
[![TailwindCSS](https://img.shields.io/badge/TailwindCSS-3.4-38B2AC?logo=tailwind-css)](https://tailwindcss.com/)
[![Docker](https://img.shields.io/badge/Docker-Ready-2496ED?logo=docker)](https://www.docker.com/)
[![License](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

Ứng dụng web hiện đại, tối ưu cho dòng máy chủ **HPE ProLiant DL380 Gen9 (và Gen8)** sử dụng firmware **iLO 4** đã mở khóa (patched). Cung cấp khả năng điều khiển chi tiết tốc độ từng cụm quạt qua giao thức SSH và giám sát thông số nhiệt độ phần cứng thời gian thực thông qua Redfish REST API.

---

## 📸 Hình ảnh Giao diện Thực tế

| Tổng quan Dashboard & Thanh Đồng bộ | Bảng Điều khiển 6 Quạt Khung máy |
|:---:|:---:|
| ![Dashboard Overview](docs/images/dashboard-overview.jpg) | ![6-Fan Modules](docs/images/fan-modules.jpg) |

| Cảm biến Nhiệt độ Redfish (44 Sensors) | Nhật ký Lệnh SSH & Telemetry |
|:---:|:---:|
| ![Thermal Sensors](docs/images/thermal-sensors-1.jpg) | ![Terminal Logs](docs/images/thermal-sensors-2-logs.png) |

| Cấu hình Kết nối iLO 4 & Tài khoản |
|:---:|
| ![System Settings](docs/images/settings-page.jpg) |

---

## ✨ Tính năng Nổi bật

- **🧠 Chế độ Tự động Thông minh (Smart Thermal Auto):**
  - Tiến trình daemon chạy ngầm liên tục 24/7 trong Node.js tự động điều tốc cả 6 quạt theo dữ liệu nhiệt độ cảm biến phần cứng thời gian thực.
  - Thuật toán đường cong nhiệt độ độc lập cho từng nhóm linh kiện: **CPU Intel Xeon E5 v3/v4**, **Cạc SAS RAID Smart Array P440ar**, **Khe cắm PCIe 10GbE SFP+ / NVMe**, **Mảng RAM DDR4 Registered**, và **Bù nhiệt độ phòng máy (Ambient Inlet)**.
  - **Cơ chế chống rú giật & giữ nhiệt ổn định (Anti-Hunting & Dwell Time):** Tăng tốc tức thì khi gặp xung nhiệt (spike), duy trì quạt ít nhất 30 giây khi nhiệt độ hạ để giải phóng nhiệt tích tụ trong phiến tản đồng, và hạ tốc độ mượt mà từ từ (tối đa 3% PWM mỗi 15 giây) kết hợp lọc vùng chết (Deadband $\le 1\%$) giúp máy chủ vận hành êm ái tuyệt đối.
  - Hoạt động hoàn toàn tự chủ: quạt vẫn được điều tốc liên tục trong container ngay cả khi bạn tắt trình duyệt hoặc không mở máy tính.
- **Tích hợp Phần cứng Giao thức Kép:**
  - **SSH (Fan Hack):** Gửi trực tiếp lệnh PWM thô (`fan p <bay_id> max <0-255>`) tới từng quạt.
  - **Redfish REST API:** Đọc cảm biến nhiệt độ theo thời gian thực (CPU, Khí nạp/Inlet, RAM, Khe cắm PCIe, v.v.).
- **Tương thích Thuật toán Mã hóa Cũ của iLO 4:**
  - Hỗ trợ đầy đủ các bộ trao đổi khóa cũ (`diffie-hellman-group14-sha1`, `diffie-hellman-group1-sha1`), cipher (`aes128-cbc`, `3des-cbc`) và host key (`ssh-rsa`), khắc phục triệt để lỗi bắt tay SSH trên iLO 4.
- **Đa ngôn ngữ Song ngữ Anh - Việt (i18n):**
  - Chuyển đổi mượt mà giữa **Tiếng Việt (VI)** và **Tiếng Anh (EN)**, đọc ngôn ngữ từ server cookie tránh nháy trang (zero hydration flash).
- **Điều khiển 6 Quạt Linh hoạt:**
  - Thanh trượt điều chỉnh tốc độ từng quạt kèm hoạt họa cánh quạt quay đồng bộ theo tốc độ thực tế.
  - **Thanh trượt Master Sync:** Đồng bộ cả 6 quạt cùng lúc, phát lệnh tuần tự qua SSH để chống sụt áp nguồn (inrush current).
- **Hồ sơ Làm mát (Presets):**
  - **Cấu hình có sẵn:** Siêu êm (Silent 15%), Cân bằng (30%), Hiệu năng cao (60%), Phản lực cất cánh (Turbine 100%).
  - **Tùy chỉnh cá nhân:** Tạo, lưu và xóa preset quạt trực tiếp trên giao diện.
- **Giới hạn An toàn Phần cứng:**
  - Cho phép cấu hình ngưỡng quạt tối thiểu an toàn (khuyến nghị 15% - 20%) ngăn ngừa quá nhiệt.
- **Khung Nhật ký Trực quan:**
  - Hiển thị phản hồi thực tế từ SSH và Redfish theo thời gian thực.
- **Chế độ Giả lập (Mock Simulation Mode):**
  - Cho phép thử nghiệm toàn bộ giao diện và thao tác mà không cần kết nối tới máy chủ thật.
- **Giao diện Tối (Dark Mode) Responsive:**
  - Tối ưu hiển thị hoàn hảo trên máy tính để bàn, máy tính bảng và điện thoại di động (< 640px).
- **Lưu trữ Cục bộ Không cần Cấu hình:**
  - Sử dụng SQLite nhúng lưu tại `/app/data/app.db`. Không cần cài thêm bất kỳ cơ sở dữ liệu ngoài nào.

---

## 🧠 Thuật toán Điều tốc Thông minh (Smart Thermal Auto)

Dòng máy chủ HPE ProLiant Gen9 sử dụng thuật toán giám sát nhiệt độ đa điểm khắt khe (*Sea of Sensors*). Khi cắm bất kỳ linh kiện bên thứ ba nào (như cạc mạng 10GbE SFP+ Intel/Mellanox, adapter PCIe NVMe, cạc đồ họa GPU hay ổ SSD chuẩn thường), iLO 4 không thể nhận dạng được chip cảm biến độc quyền của HPE và sẽ ngay lập tức kích hoạt cơ chế an toàn: **ép toàn bộ 6 quạt chạy 80% - 100% (hú to như động cơ máy bay phản lực)**.

Mặc dù bản mod `ilo4_unlock` cho phép gửi lệnh SSH (`fan p <bay> max <0-255>`) để hãm trần quạt xuống mức êm ái, nhưng việc ghim tốc độ quạt cố định (như 25% hay 30%) sẽ khiến máy chủ dễ bị quá nhiệt khi chạy tác vụ nặng, hoặc bắt người dùng phải vào web chỉnh tay thủ công.

**Smart Thermal Auto** giải quyết triệt để bài toán này bằng cơ chế đánh giá nhiệt độ tự động chu kỳ 15 giây chạy trực tiếp trong máy chủ Node.js:

```mermaid
flowchart TD
    A[iLO 4 Redfish API] -->|Đọc nhiệt độ 15s/chu kỳ| B[Smart Auto Thermal Evaluator]
    B --> C{Phân loại đường cong phần cứng}
    C -->|Xeon E5 v3/v4| D[Đường cong nhiệt CPU]
    C -->|Smart Array P440ar| E[Đường cong Controller SAS RAID]
    C -->|10GbE SFP+ / NVMe| F[Đường cong cạc mở rộng PCIe]
    C -->|Cảm biến khí nạp Inlet| G[Bù nhiệt độ phòng máy]
    D --> H[Lấy mức quạt yêu cầu cao nhất]
    E --> H
    F --> H
    G --> H
    H --> I[Bộ điều phối Hysteresis & Chống rú giật]
    I -->|Nhiệt độ tăng| J[Tăng tốc quạt tức thì]
    I -->|Nhiệt độ hạ| K[Giữ nhiệt 30s Dwell + Hạ mượt tối đa -3%/chu kỳ]
    I -->|Dao động vi mô <= 1%| L[Deadband Filter - Chống spam SSH]
    J --> M[Gửi lệnh SSH tuần tự tới iLO]
    K --> M
    M --> N[6 Quạt Chassis được điều tốc hoàn hảo]
```

### Đường cong Nhiệt độ Theo Đặc Tính Phần Cứng

Khác với các công cụ điều khiển thông thường chỉ lấy 1 mức nhiệt chung, Smart Thermal Auto đánh giá từng linh kiện dựa trên ngưỡng chịu nhiệt thực tế của chúng:

| Linh kiện Phần cứng | Dải Nhiệt Hoạt Động Bình Thường | Ngưỡng Kích Hoạt Tăng Quạt | Hành Vi Điều Tốc Quạt |
| :--- | :---: | :---: | :--- |
| **CPU Intel Xeon E5 v3/v4** | $35^\circ\text{C} - 55^\circ\text{C}$ | $> 42^\circ\text{C}$ | $\le 42^\circ\text{C}$: Mức an toàn tối thiểu (15% - 20%), êm ái tuyệt đối (~30 dB)<br>$43^\circ\text{C} - 55^\circ\text{C}$: Tăng nhẹ $20\% \rightarrow 28\%$ (môi trường văn phòng)<br>$56^\circ\text{C} - 65^\circ\text{C}$: Tải trung bình $28\% \rightarrow 42\%$ (luồng khí tĩnh dồi dào)<br>$66^\circ\text{C} - 75^\circ\text{C}$: Tải nặng $42\% \rightarrow 65\%$ (giải nhiệt tích cực)<br>$76^\circ\text{C} - 82^\circ\text{C}$: Rất nóng $65\% \rightarrow 85\%$<br>$> 82^\circ\text{C}$: 100% Phản lực khẩn cấp |
| **SAS Smart Array P440ar (RAID)** | $50^\circ\text{C} - 65^\circ\text{C}$ | $> 60^\circ\text{C}$ | Chip LSI ROC trên cạc SAS tỏa nhiệt tự nhiên ấm (an toàn tới $85^\circ\text{C}$). Chỉ kích hoạt quạt bổ sung khi vượt $60^\circ\text{C}$, tăng lên 35% tại $72^\circ\text{C}$ và 65% tại $80^\circ\text{C}$. |
| **Cạc mạng 10GbE SFP+ / Khe NVMe** | $45^\circ\text{C} - 58^\circ\text{C}$ | $> 58^\circ\text{C}$ | Không làm quạt hú vô cớ khi module quang SFP+ ở nhiệt độ nhàn rỗi thông thường (~50°C). Chỉ tăng mượt quạt khi nhiệt độ khe cắm vượt $58^\circ\text{C}$. |
| **RAM DDR4 Registered (DIMMs)** | $35^\circ\text{C} - 50^\circ\text{C}$ | $> 50^\circ\text{C}$ | Điều tiết quạt mượt mà từ min speed lên 35% trong khoảng nhiệt $50^\circ\text{C} - 68^\circ\text{C}$. |
| **Khí nạp Phòng máy (Ambient Inlet)** | $18^\circ\text{C} - 28^\circ\text{C}$ | $> 30^\circ\text{C}$ | Khi phòng máy bị bí nhiệt ($> 30^\circ\text{C}$), hệ thống tự động bù thêm sàn quạt ($+1.5\%$ cho mỗi $1^\circ\text{C}$ tăng thêm) để đẩy nhanh tốc độ đối lưu khí. |

### Cơ Chế Chống Rú Giật (Anti-Hunting), Dwell Time & Hysteresis

Quạt chassis 2U của máy chủ doanh nghiệp có áp suất tĩnh rất lớn. Nếu tốc độ quạt thay đổi liên tục sẽ tạo ra âm thanh hú rít "lên bổng xuống trầm" cực kỳ khó chịu. Thuật toán tích hợp các tiêu chuẩn bảo vệ chuyên sâu:

1. **Phản Ứng Tức Thì Khi Nhiệt Tăng:** Khi CPU hoặc linh kiện gặp tác vụ nặng đột ngột, quạt được tăng tốc ngay trong chu kỳ hiện tại để tránh tích nhiệt.
2. **Thời Gian Giữ Nhiệt Ổn Định (Dwell Time 30 Giây):** Khi tải kết thúc và nhiệt độ hạ, quạt được duy trì nguyên tốc độ trong ít nhất 2 chu kỳ (30 giây) để tản sạch nhiệt dư thừa trong phiến tản nhiệt đồng và thanh dẫn nhiệt trước khi hạ tốc.
3. **Giảm Tốc Từ Từ Theo Từng Nấc:** Khi hạ tốc độ, quạt chỉ giảm tối đa **3% PWM mỗi chu kỳ 15 giây**, loại bỏ hoàn toàn hiện tượng tụt sốc âm thanh.
4. **Bộ Lọc Vùng Chết (Deadband $\le 1\%$ PWM):** Bỏ qua các dao động nhiệt vi mô nhỏ hơn hoặc bằng 1% để tránh việc gửi lệnh SSH liên tục lên card iLO.

---

## 🛠️ Yêu cầu Hệ thống

1. **Phần cứng:**
   - Máy chủ HPE ProLiant DL380 Gen9 (hoặc dòng Gen8 tương thích) có cổng quản trị iLO 4.
2. **Firmware:**
   - Đã cài bản vá mở khóa quạt iLO 4 (ví dụ: [kendallgoto/ilo4_unlock](https://github.com/kendallgoto/ilo4_unlock) v2.77 Fan Hack).
3. **Môi trường:**
   - [Docker](https://docs.docker.com/get-docker/) & [Docker Compose](https://docs.docker.com/compose/install/) (Node.js 22+ & pnpm nếu biên dịch từ nguồn).

---

## 🚀 Triển khai Nhanh với Docker

Bạn **không cần** phải lộ mật khẩu hay địa chỉ IP vào file compose. Toàn bộ thông tin được cấu hình trực quan qua giao diện web lần đầu khởi chạy và lưu vào thư mục `./data`.

### 1. Sử dụng Docker Compose (Khuyến nghị)

Tạo file `docker-compose.yml`:

```yaml
services:
  ilo-fan-controller:
    image: ghcr.io/vietnamvps/ilo-fan-controller:latest
    container_name: ilo-fan-controller
    restart: unless-stopped
    ports:
      - "3000:3000"
    volumes:
      - ./data:/app/data
```

> **Lưu ý phân quyền thư mục trên Linux Host:**  
> Container chạy bằng người dùng không đặc quyền `node` (`uid: 1000`, `gid: 1000`). Nếu mount thư mục trên Linux, hãy chạy lệnh sau trên máy host để cấp quyền ghi cho SQLite:  
> ```bash
> mkdir -p ./data && chown -R 1000:1000 ./data
> ```

Khởi động ứng dụng:

```bash
docker compose up -d
```

### 2. Sử dụng Docker CLI

```bash
docker run -d \
  --name ilo-fan-controller \
  --restart unless-stopped \
  -p 3000:3000 \
  -v $(pwd)/data:/app/data \
  ghcr.io/vietnamvps/ilo-fan-controller:latest
```

---

## 🧭 Hướng dẫn Cài đặt Lần đầu

1. Mở trình duyệt và truy cập:
   ```text
   http://<IP_MÁY_CHỦ>:3000
   ```
2. **Thiết lập Quản trị (`/setup`):**
   - Tạo tài khoản quản trị (Tên đăng nhập & Mật khẩu).
   - Nhập thông tin kết nối iLO 4 (Địa chỉ IP cổng iLO, cổng SSH 22, tài khoản và mật khẩu iLO).
   - Bấm **Hoàn tất Thiết lập & Vào Bảng Điều Khiển**.
3. **Cài đặt & Kiểm tra (`/settings`):**
   - Bấm **Test Kết nối iLO** để kiểm tra đồng thời Redfish REST API (443) và SSH Fan Hack (22).
   - Nếu đang ở chế độ Giả lập (Mock Mode), gạt tắt sau khi test thành công.

---

## ⚙️ Biến Môi trường Tùy chọn (Environment Variables)

| Tên biến | Mặc định | Mô tả |
| :--- | :---: | :--- |
| `PORT` | `3000` | Cổng lắng nghe HTTP của giao diện web. |
| `ILO_ENCRYPTION_KEY` | *(Tự sinh)* | Chuỗi hex 32-byte dùng mã hóa AES-256-GCM cho mật khẩu iLO. Nếu để trống, key tự sinh và lưu vào `data/.secret_key`. |
| `ILO_REJECT_UNAUTHORIZED` | `false` | Đặt `true` nếu muốn bắt buộc kiểm tra chứng chỉ SSL iLO 4 (giữ `false` cho chứng chỉ tự ký mặc định của iLO). |
| `COOKIE_SECURE` | `auto` | Cờ bảo mật cookie HTTPS: `auto` (tự nhận diện qua HTTPS / proxy headers), `true` (ép cookie HTTPS), `false` (cho phép HTTP mạng nội bộ LAN). |
| `TRUST_PROXY` | `false` | Bật `true` **CHỈ KHI** triển khai sau một Reverse Proxy đáng tin cậy (Nginx, Caddy, Cloudflare Tunnel). **Cảnh báo bảo mật:** Tuyệt đối không bật `TRUST_PROXY` nếu ứng dụng mở trực tiếp cho client mà không qua reverse proxy, vì kẻ xấu có thể làm giả header `X-Forwarded-For` và `X-Forwarded-Host`. |

---

## 🔒 Kiến trúc Bảo mật

- **Xác thực Đa tầng:** Bảo vệ 2 lớp kết hợp giữa `proxy.ts` và helper `requireAuth()` ở đầu mọi API quản trị. Token phiên làm việc dùng JWT ký bằng thuật toán HS256 với secret ngẫu nhiên bảo mật.
- **Chống Dò quét Mật khẩu (Rate Limiting):** Khóa tạm thời 15 phút sau 5 lần đăng nhập thất bại theo địa chỉ IP và tài khoản, trả về mã lỗi HTTP 429 (`Retry-After`).
- **Mã hóa Mật khẩu iLO Chuẩn AES-256-GCM:** Mật khẩu iLO được mã hóa trước khi lưu vào SQLite. Mật khẩu không bao giờ được gửi trả về frontend.
  - *Vị trí khóa & Hạn chế cần lưu ý:* Khóa mã hóa lưu tại `data/.secret_key` (quyền hạn `0600`). **Hạn chế quan trọng:** Nếu bạn sao lưu (backup) toàn bộ thư mục `./data`, bản sao lưu sẽ chứa cả database (`app.db`) lẫn khóa bí mật (`.secret_key`), dẫn đến việc ai có bản backup đều có thể giải mã được mật khẩu. Trong môi trường yêu cầu bảo mật cao, hãy truyền `ILO_ENCRYPTION_KEY` từ biến môi trường bên ngoài thay vì dùng file key cục bộ.
- **Xác thực Tham số Nghiêm ngặt:** Giới hạn index quạt trong tập số nguyên `0..5`, tốc độ `0..100` và IP/hostname hợp lệ nhằm ngăn chặn hoàn toàn nguy cơ chèn mã độc vào SSH.
- **Bảo vệ CSRF:** Kiểm tra `Origin` và `Host` (hoặc `X-Forwarded-Host` khi bật `TRUST_PROXY`) trên toàn bộ các request thay đổi dữ liệu (POST, PUT, PATCH, DELETE).
- **Phân quyền Non-Root Linux:** Container chạy dưới user `node` (`uid: 1000`, `gid: 1000`). Chạy lệnh `mkdir -p ./data && chown -R 1000:1000 ./data` trên máy host để cấp quyền ghi cho SQLite.
- **Khuyến cáo Triển khai:** Chỉ nên chạy dịch vụ trong mạng LAN/VLAN quản trị riêng. Nếu mở ra Internet, bắt buộc đặt sau Reverse Proxy có HTTPS và bảo vệ xác thực đa yếu tố (MFA).

---

## ⚠️ Cảnh Báo An Toàn Phần Cứng & Miễn Trừ Trách Nhiệm

> [!WARNING]
> **VUI LÒNG ĐỌC KỸ TRƯỚC KHI SỬ DỤNG:**  
> Việc can thiệp giảm tốc độ quạt của máy chủ xuống thấp hơn mức thiết kế mặc định của nhà sản xuất hoặc nạp firmware mod bên thứ ba có thể gây quá nhiệt linh kiện, tụt hiệu năng (thermal throttling), giảm tuổi thọ phần cứng hoặc gây hỏng hóc vật lý nếu cấu hình không đúng cách.  
> Ứng dụng này được cung cấp "nguyên trạng" (as is) và hoàn toàn không có bảo hành. Bạn hoàn toàn tự chịu trách nhiệm về an toàn thiết bị và giám sát nhiệt độ của hệ thống. Tác giả và những người đóng góp không chịu bất kỳ trách nhiệm pháp lý nào đối với hỏng hóc phần cứng, mất mát dữ liệu hoặc việc bị từ chối bảo hành từ nhà sản xuất.

---

## ⚖️ Tuyên Bố Về Nhãn Hiệu

> [!NOTE]
> **HPE, ProLiant, và iLO** là các nhãn hiệu đã được đăng ký của **Hewlett Packard Enterprise Company**.  
> Dự án này là công cụ nguồn mở độc lập do cộng đồng phát triển và **không liên kết, không được chứng thực, không được tài trợ bởi Hewlett Packard Enterprise Company**.

---

## 🤝 Lời Cảm Ơn & Ghi Công (Credits)

- Đặc biệt cảm ơn tác giả **Kendall Goto** với dự án nghiên cứu firmware mã nguồn mở: [`kendallgoto/ilo4_unlock`](https://github.com/kendallgoto/ilo4_unlock).
- Cảm ơn cộng đồng home lab và các thành viên sáng kiến *"Silence of the Fans"* đã chia sẻ các tài liệu về tập lệnh CLI iLO 4.

---

## 📄 Giấy phép Bản quyền

Dự án phát hành theo giấy phép mã nguồn mở [MIT License](LICENSE).  
Xem danh sách bản quyền của các thư viện bên thứ ba tại [THIRD_PARTY_LICENSES.md](THIRD_PARTY_LICENSES.md).
