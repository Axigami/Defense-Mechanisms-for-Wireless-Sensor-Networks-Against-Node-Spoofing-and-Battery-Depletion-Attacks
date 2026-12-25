# Cơ chế Phòng thủ Mạng Cảm biến Không dây (WSN) Chống Tấn công Giả mạo Node (Sybil/Spoofing) và Rút cạn Năng lượng (Vampire Attack)

Dự án xây dựng, mô phỏng và đánh giá hệ thống phát hiện – ngăn chặn tấn công theo thời gian thực trên **Contiki-NG / Cooja** (giao thức **TSCH + Orchestra + RPL-Lite**), kết hợp hai lớp phòng thủ:
1. **Phòng thủ Tấn công Giả mạo Node (Sybil / Node Spoofing / VNA / FDI)** tại trạm giám sát dựa trên **RSSI Profiling, Điểm tin cậy (Trust Score) và kiểm tra tính nhất quán vật lý**.
2. **Phòng thủ Tấn công Rút cạn Năng lượng (Vampire Attack: Carousel, Stretch, Stealth, Coordinated)** bằng mô hình **Decision Tree học máy (ML)** biên dịch trực tiếp thành mã nhúng C (`int16_t`) chạy trên sensor node kết hợp **ACL Blacklist** và bảng điều khiển giám sát **ML Supervisor Console**.

---

## 1. Kiến trúc Topology & Cấu trúc Thư mục

### Topology mạng chuẩn
* **2 Cluster × 25 Sensor Nodes = 50 Sensor Nodes** (cộng thêm các Sink và Attacker node tùy kịch bản):
  * **Cluster 1**: Sink `ID:1`, các node cảm biến `ID:2 → 26`.
  * **Cluster 2**: Sink `ID:27`, các node cảm biến `ID:28 → 52`.
* **Năng lượng khởi tạo mỗi node**: `15,000 mJ`, theo dõi tiêu thụ qua mô-đun **Energest** (`CPU`, `LPM`, `TX`, `RX`).

### Cấu trúc thư mục chính
```text
Defense-Mechanisms-for-Wireless-Sensor-Networks-Against-Node-Spoofing-and-Battery-Depletion-Attacks/
├── README.md
└── src/
    ├── contiki-ng/                  # Mã nguồn Contiki-NG & bộ mô phỏng Cooja
    │   └── tools/cooja/             # Thư mục chạy Cooja (./gradlew run)
    ├── nodes/                       # Firmware các node (node.c, sink.c, hijacked_node.c, distraction_node.c, burning_node.c)
    ├── attacks/                     # Các kịch bản .csc & firmware Vampire Switchable (Carousel/Stretch/Stealth/Coordinated)
    │   └── vampire_attack/          # vampire_switchable.c (gắn trên node 29, 30, 31, 32)
    ├── defense/                     # Mã nguồn phòng thủ
    │   ├── defense.py               # Hệ thống phát hiện Sybil / Spoofing / FDI (tích hợp trong monitor_server.py)
    │   ├── vampire_defense_ml.c/.h  # Logic phòng thủ ML + ACL nhúng trên Contiki-NG
    │   ├── vampire_detector.h       # Cây quyết định C rút gọn tự động sinh từ Python ML
    │   └── rpl_acl_integration.patch# Patch tích hợp kiểm tra ACL vào tầng RPL (rpl-icmp6.c)
    ├── monitoring/                  # Hệ thống Web Dashboard & Attack Controller (Flask)
    │   ├── start_monitor.bat        # Dashboard chính + Sybil Defense (http://localhost:5000)
    │   ├── start_attacker.bat       # Bảng điều khiển tấn công Sybil/VNA/Distraction (http://localhost:5001)
    │   ├── start_attacker_vampire.bat # Bảng điều khiển tấn công Vampire (http://localhost:5002)
    │   ├── start_ml_monitor.bat     # Dashboard giám sát ML Vampire & ACL (http://localhost:5003)
    │   └── requirements.txt
    ├── ml/                          # Pipeline trích xuất đặc trưng, huấn luyện LORO, vẽ 8 biểu đồ & xuất mã C
    │   ├── collect_training_data.py # Parse log Contiki-NG -> CSV theo cửa sổ 60s
    │   ├── train_and_export.py      # Huấn luyện LORO CV, đánh giá 4 baselines, xuất Excel + 8 biểu đồ + vampire_detector.h
    │   └── output/                  # Kết quả Excel (WSN_Vampire_ML_Evaluation.xlsx) & scientific_charts/
    ├── data/
    │   ├── logs/                    # Thư mục chứa log mô phỏng (run_1.log...) và file cầu nối lệnh (attack.cmd, block.cmd)
    │   └── results/                 # Kết quả phân tích năng lượng, 4 chỉ số bổ sung & biểu đồ từ analyze.py
    ├── analyze.py                   # Script phân tích log mô phỏng (xuất 16 biểu đồ + file Excel 4 chỉ số)
    ├── compare_scenarios.py         # Script so sánh hiệu năng giữa các kịch bản log
    ├── wsn-2sink-full-with-vampire.csc # File mô phỏng 2 Sink + Vampire Switchable (đường dẫn tương đối)
    └── wsn-2sink-full-with-sybil.csc   # File mô phỏng 2 Sink (lưu ý xem mục Troubleshooting trước khi chạy)
```

---

## 2. Yêu cầu Cài đặt

1. **Windows 10 / 11 + WSL2 (Ubuntu 20.04 / 22.04 khuyến nghị)** để chạy **Contiki-NG & Cooja**:
   * Đã cài Java JDK (JDK 17+ theo chuẩn Contiki-NG mới), `build-essential`, `gcc`, `git`.
   * Windows 11 hỗ trợ sẵn **WSLg** để mở cửa sổ đồ họa Cooja từ WSL. (Nếu dùng Windows 10, cần cài X-Server như VcXsrv và export biến `DISPLAY`).
   * Nếu mới clone repo và thư mục `src/contiki-ng` chưa đầy đủ submodule:
     ```bash
     git submodule update --init --recursive
     ```
2. **Python 3.8+** (chạy trực tiếp trên Windows cho các Web Monitor và phân tích dữ liệu):
   * Thư viện trong `src/monitoring/requirements.txt`: `Flask`, `flask-cors`, `aiocoap`, `pandas`.
   * Thư viện cho phân tích & ML (`analyze.py`, `train_and_export.py`): `numpy`, `pandas`, `matplotlib`, `seaborn`, `scikit-learn`, `openpyxl`, `joblib`.

---

## 3. Cách Mở Contiki-NG & Cooja từ WSL

Các bước mở trình mô phỏng Cooja trên Windows thông qua WSL:

### Bước 1: Mở Terminal WSL
Mở **Windows Terminal** (hoặc PowerShell / CMD) rồi gõ:
```powershell
wsl
```

### Bước 2: Di chuyển vào thư mục `cooja` trong dự án
Trên WSL, ổ `D:\` của Windows được gắn (mount) tại `/mnt/d/`. Chạy lệnh sau để đi thẳng vào thư mục Cooja:
```bash
cd /mnt/d/52300244_52300246/Defense-Mechanisms-for-Wireless-Sensor-Networks-Against-Node-Spoofing-and-Battery-Depletion-Attacks/src/contiki-ng/tools/cooja
```

> **Mẹo nhanh**: Nếu bạn đang mở terminal sẵn tại thư mục `src` trên Windows và gõ `wsl`, bạn chỉ cần gõ:
> ```bash
> cd contiki-ng/tools/cooja
> ```

### Bước 3: Khởi chạy Cooja bằng Gradle
```bash
./gradlew run
```
*(Lần đầu chạy Gradle sẽ tải các gói Java phụ thuộc và biên dịch Cooja, có thể mất vài phút. Các lần sau sẽ mở rất nhanh).*

### Bước 4: Mở file kịch bản mô phỏng `.csc` trong Cooja
Khi cửa sổ **Cooja** hiện lên:
1. Vào menu **File → Open simulation → Browse...**
2. Chọn kịch bản muốn demo tại `/mnt/d/.../src/`:
   * **Demo Vampire Attack & ML Defense**: chọn `src/wsn-2sink-full-with-vampire.csc` *(khuyến nghị — đã cấu hình sẵn đường dẫn tương đối `../../../data/logs/` và node `29, 30, 31, 32` là `vampire_switchable.c`)*.
   * **Demo Sybil / Spoofing / Hijacked**: chọn `src/wsn-2sink-full-with-sybil.csc` hoặc các file trong `src/attacks/` (`wsn-2sink-sybil.csc`, `wsn-2sink-hijacked.csc`, `wsn-2sink-distraction.csc`). *(Xem **Mục 6** để sửa đường dẫn log trong ScriptRunner nếu chạy các file cũ này).*
3. Chờ Cooja biên dịch các mote (`sink.c`, `node.c`, `vampire_switchable.c`...).
4. Trong cửa sổ **Simulation Script Editor**, đảm bảo Script đang được **Active** (script này chịu trách nhiệm ghi log ra `src/data/logs/run_1.log` và đọc file cầu nối lệnh `attack.cmd`).
5. Nhấn **Start** trên bảng **Simulation Control** để mạng bắt đầu chạy.

---

## 4. Cách Mở Hệ thống Monitor & Điều khiển Tấn công

Tất cả các giao diện giám sát và điều khiển tấn công nằm trong thư mục `src/monitoring/`. Bạn chạy trực tiếp trên **Windows** (có thể mở nhiều cửa sổ Terminal hoặc nhấp đúp trực tiếp các file `.bat`).

### Bảng tổng hợp các Server & Cổng truy cập

| Thành phần | File khởi chạy (`.bat`) | Lệnh Python thủ công (tại `src/monitoring`) | URL Dashboard | Chức năng chính |
| :--- | :--- | :--- | :--- | :--- |
| **1. Main WSN & Sybil Monitor** | `start_monitor.bat` | `python monitor_server.py ..\data\logs\run.log` | `http://localhost:5000` | Giám sát toàn mạng (2 Cluster, Năng lượng, Nhiệt độ, Độ trễ), **Phát hiện Sybil / Spoofing / FDI / Trust Score**, đếm cảnh báo Vampire & ML |
| **2. ML Defense Monitor (Vampire)** | `start_ml_monitor.bat` | `python ml_monitor_server.py ..\data\logs\run.log` | `http://localhost:5003` | Giao diện **Supervisor Console** theo dõi `ML_ALERT`, xem các đặc trưng (`dio_rate`, `rank_delta`, `version_delta`), **ACL Auto-Approve** & duyệt chặn/mở chặn thủ công (`block.cmd`) |
| **3. Vampire Attack Controller** | `start_attacker_vampire.bat` | `python attacker_vampire_server.py` | `http://localhost:5002` | Web C&C bật/tắt các kiểu tấn công **Carousel, Stretch, Stealth, Coordinated** nhắm vào node `29` hoặc đa node `[29, 30, 31, 32]` |
| **4. Sybil / VNA Attack Controller** | `start_attacker.bat` | `python attacker_server.py` | `http://localhost:5001` | Web C&C gửi lệnh `START_SYBIL`, `START_VNA`, `START_DISTRACTION` tới file cầu nối `attack.cmd` |

> **Cơ chế hoạt động của Monitor**:
> * `monitor_server.py` và `ml_monitor_server.py` tự động tìm file log mới nhất theo mẫu `run_*.log` (hoặc `run.log`) trong `src/data/logs/` và hỗ trợ tự chuyển file khi Cooja xoay vòng log (mỗi `50,000` dòng).
> * Nếu không thấy dữ liệu cũ tự nạp, hãy kiểm tra xem Cooja đã chạy và đang ghi file vào đúng thư mục `src/data/logs/run_1.log` hay chưa.

---

## 5. Kịch bản Demo Chi tiết

### Kịch bản A: Demo Giám sát & Phòng thủ Vampire Attack (ML + ACL)

Đây là kịch bản hoàn chỉnh nhất để trình diễn khả năng phát hiện bằng Học máy nhúng và ngăn chặn:

1. **Khởi động 3 Web Server trên Windows** (nhấp đúp các file trong `src/monitoring/`):
   * `start_monitor.bat` → mở trình duyệt **`http://localhost:5000`** (Xem sức khỏe mạng & Sybil/Vampire tổng quan).
   * `start_ml_monitor.bat` → mở trình duyệt **`http://localhost:5003`** (Xem **ML Defense Monitor**).
   * `start_attacker_vampire.bat` → mở trình duyệt **`http://localhost:5002`** (Xem **Vampire Attack Controller**).
2. **Khởi chạy mô phỏng trên Cooja (WSL)**:
   * Mở `src/wsn-2sink-full-with-vampire.csc` và nhấn **Start**.
   * Đợi khoảng **3 phút thời gian mô phỏng** (`VAMPIRE_DEFENSE_GRACE_PERIOD = 180` giây trong `src/nodes/project-conf.h`) để cây định tuyến RPL hội tụ ổn định và hết giai đoạn ân hạn (Grace Period). Lúc này trên **`localhost:5000`**, các node ở 2 Cluster sẽ hiển thị trạng thái **Alive** ổn định.
3. **Kích hoạt tấn công Vampire**:
   * Mở **`http://localhost:5002`**, chọn chế độ tấn công muốn demo (ví dụ: **Carousel Attack**, **Stretch Attack**, **Stealth Attack**, hoặc **Coordinated Multi-Node Attack** chọn các node `29, 30, 31, 32`) và nhấn **Start**.
   * Server port `5002` sẽ ghi lệnh vào `src/data/logs/attack.cmd`. ScriptRunner trong Cooja đọc file này và đẩy qua UART vào mote mục tiêu để kích hoạt tấn công.
4. **Quan sát Monitor phát hiện & ACL xử lý**:
   * Trên **`http://localhost:5000`**: Quan sát chỉ số tiêu thụ năng lượng tăng vọt, xuất hiện sự kiện `CAROUSEL` / `STRETCH` / `ML_ALERT` và `Global Repair`.
   * Trên **`http://localhost:5003`** (**ML Defense Monitor**):
     * Theo dõi bảng **ML Alerts** cập nhật theo thời gian thực khi các node lân cận phát hiện bất thường bằng cây quyết định `vampire_detector.h`.
     * Các trường hợp vượt ngưỡng rõ ràng (`>= 4` cảnh báo liên tiếp, `dio_rate >= 50`, `rank_delta >= 500`, `version_delta >= 5`) sẽ được **ACL Auto-Approve Engine** tự động đưa vào danh sách chặn; các trường hợp mấp mé nằm ở mục **Pending Alerts** để người giám sát bấm **Approve Block** hoặc **Reject**.
     * Lệnh chặn được ghi ra `src/data/logs/block.cmd`, đồng thời node chạy `vampire_defense_ml.c` cũng tự đưa kẻ tấn công vào **ACL Blacklist** sau `3` lần phát hiện liên tiếp (`REQUIRED_CONSECUTIVE_ALERTS = 3`) để drop gói DIO độc hại.

---

### Kịch bản B: Demo Giám sát & Phòng thủ Sybil / Node Spoofing

1. **Khởi động 2 Web Server trên Windows** (trong `src/monitoring/`):
   * `start_monitor.bat` → mở **`http://localhost:5000`**.
   * `start_attacker.bat` → mở **`http://localhost:5001`** *(lưu ý: `start_attacker.bat` chạy `attacker_server.py` ở cổng **`5001`**)*.
2. **Kiểm tra file mô phỏng trước khi chạy trên WSL**:
   * Do các file `.csc` Sybil cũ (`src/wsn-2sink-full-with-sybil.csc`, `src/attacks/wsn-2sink-sybil.csc`) có chứa đường dẫn cứng của máy cũ (như `E:/Projects/...` hoặc `/home/user/...`), hãy kiểm tra/chỉnh sửa trước trong Cooja **Simulation Script Editor** (xem **Mục 6** bên dưới) để trỏ đúng về `../../../data/logs/run_1.log` và `../../../data/logs/attack.cmd` (hoặc dùng `src/attacks/wsn-2sink-hijacked.csc` / `wsn-2sink-distraction.csc`).
3. **Quan sát quá trình học & phát hiện Sybil trên `http://localhost:5000`**:
   * **Giai đoạn Learning**: Ở góc phòng thủ trên Dashboard, trạng thái hiển thị **`LEARNING...`** (đếm số gói tin học baseline RSSI của từng node hợp lệ).
   * **Giai đoạn Armed**: Sau khi học xong baseline, hệ thống chuyển sang **`ARMED (SYSTEM ONLINE)`**.
   * **Khi kích hoạt tấn công** (từ `localhost:5001` hoặc node giả mạo hoạt động):
     * `DefenseSystem` (`src/defense/defense.py`) đối chiếu RSSI thực tế với baseline RSSI của node ID đó, kiểm tra bất thường nhiệt độ (FDI) và hành vi hai mặt (Bipolar).
     * Trên Dashboard `http://localhost:5000`, các mục **Spoof Blocked / Bipolar Detected / FDI Blocked**, **Blocked RSSI Zones**, **Inference Feed**, và cột **Trust Score** của node giả mạo sẽ cập nhật cảnh báo đỏ (`BLOCKED`) theo thời gian thực.

---

## 6. Lưu ý Quan trọng & Xử lý Lỗi Thường gặp (Troubleshooting)

1. **Cooja không ghi được file log khi chạy `wsn-2sink-full-with-sybil.csc` hoặc `wsn-2sink-sybil.csc`**:
   * *Nguyên nhân*: Bên trong plugin `ScriptRunner` của `src/wsn-2sink-full-with-sybil.csc` đang để đường dẫn cũ `E:/Projects/Projects/WSN_dacntt/...`, còn `src/attacks/wsn-2sink-sybil.csc` đang trỏ tới `/home/user/defense-project/src/data/logs` và `../nodes/sybil_node.c`.
   * *Cách sửa*: Khi mở file `.csc` trong Cooja, mở cửa sổ **Simulation Script Editor**, đổi đường dẫn `logFile` và `cmdFile` thành đường dẫn tương đối giống file `wsn-2sink-full-with-vampire.csc` (hoặc đường dẫn WSL `/mnt/d/.../src/data/logs/run_1.log`):
     ```javascript
     var logFile = new FileWriter("../../../data/logs/run_" + fileIndex + ".log", false);
     var cmdFile = new File("../../../data/logs/attack.cmd");
     ```
   * Ngoài ra, trong `src/defense/defense.py` dòng 51 có đường dẫn `FileHandler` log debug cũ (`e:\Projects\...`) — nếu gặp lỗi `FileNotFoundError` khi chạy `monitor_server.py` trên máy khác, hãy đổi dòng 51 của `src/defense/defense.py` thành đường dẫn tương đối (ví dụ `defense_debug.log`).

2. **Monitor (`localhost:5000` / `5003`) mở lên nhưng trống trơn, không có node**:
   * Đảm bảo bạn đã chạy mô phỏng Cooja và file `src/data/logs/run_1.log` đang được ghi mới.
   * Nếu trong `src/data/logs/` có file `run_1.log` cũ từ lần chạy trước, `monitor_server.py` sẽ tự đọc file có thời gian tạo mới nhất (`os.path.getctime`). Hãy xóa hoặc dọn các file `run_*.log` cũ trước khi bắt đầu phiên demo mới để tránh lẫn dữ liệu.

3. **Cooja trên WSL báo lỗi không mở được giao diện đồ họa (GUI / X11 / Headless error)**:
   * Kiểm tra trên Windows 11 xem WSLg đã hoạt động chưa bằng lệnh `echo $DISPLAY` trong WSL (thường là `:0`). Nếu trống hoặc lỗi trên Windows 10, hãy bật VcXsrv (chọn *Disable access control*) và chạy `export DISPLAY=$(cat /etc/resolv.conf | grep nameserver | awk '{print $2}'):0`.

4. **Cách nạp lại mô hình ML mới vào firmware Contiki-NG**:
   * Khi cập nhật hoặc train lại mô hình bằng `src/ml/train_and_export.py`, file `vampire_detector.h` sẽ được tự động cập nhật vào `src/defense/vampire_detector.h`. Sau đó bạn chỉ cần **Reload / Recompile** lại các mote trong Cooja (hoặc chạy `make clean && make TARGET=cooja` trong `src/nodes/`) để firmware sử dụng mô hình mới.

---

## 7. Quy trình Phân tích Log & Huấn luyện Mô hình ML (Offline)

Sau khi kết thúc mô phỏng và thu được các file log trong `src/data/logs/`:

1. **Phân tích hiệu năng mạng & 4 chỉ số bổ sung** (tạo 16 biểu đồ độc lập + Excel báo cáo tại `src/data/results/`):
   ```powershell
   cd src
   python analyze.py data/logs/run_1.log
   ```
   *So sánh hai file log kịch bản khác nhau:*
   ```powershell
   python compare_scenarios.py data/logs/run_normal.log data/logs/run_vampire.log
   ```

2. **Trích xuất tập đặc trưng từ log thô để train ML** (`src/ml/collect_training_data.py`):
   ```powershell
   cd src/ml
   python collect_training_data.py --log ../data/logs/run_1.log --scenario vampire --out-dir ./data/results
   ```

3. **Huấn luyện & Đánh giá mô hình chuẩn LORO CV** (`src/ml/train_and_export.py`):
   ```powershell
   cd src
   python ml/train_and_export.py --data-dir ml/data/results --output-dir ml/output
   ```
   *Kết quả sinh ra:*
   * **8 biểu đồ khoa học độc lập (300 DPI)** tại `src/ml/output/scientific_charts/` (Confusion Matrix, ROC/PR, Boxplot F1/FPR theo Run, Độ sâu cây vs Bộ nhớ, Feature Importance & Sơ đồ cây, Timeline tấn công, So sánh Không phòng thủ/Monitor/ACL, Ablation study).
   * **Báo cáo Excel 6 Sheets**: `src/ml/output/WSN_Vampire_ML_Evaluation.xlsx`.
   * **Mã nguồn C nhúng**: tự động cập nhật `src/ml/defense/vampire_detector.h` và `src/defense/vampire_detector.h`.
