# Build & test Kerosene (bản Việt) trên Windows

Hướng dẫn ngắn nhất: build plugin, lấy ViceHook, copy vào mods, vào game thử.

## 1. Chuẩn bị (một lần)

1. Cài **Visual Studio 2022** (Community, miễn phí) hoặc **Build Tools**, tick workload **Desktop development with C++**.  
   Tải: https://visualstudio.microsoft.com
2. Copy cả thư mục project `Kerosene-0.14.0-alpha-vi` lên máy Windows.
3. Đảm bảo game **GTA VI (Xbox Series build 1.0.2.1)** và emulator (VIctory / foxhound / darner / Ocean Drive / larp…) đã cài và chạy được **trước** khi gắn mod.

## 2. Build `Kerosene.asi`

1. Đóng game.
2. Vào thư mục project, **double-click** `build.bat` (hoặc mở CMD trong thư mục đó, gõ `build.bat`).
3. Lần đầu cần internet (tải SafetyHook). Chờ đến khi thấy dòng kiểu **Built build\Kerosene.asi**.

Nếu lỗi: mở `build\cl.log` xem chi tiết.

> **Không** dùng `build.bat lab` để test thường ngày (bản lab dễ bị antivirus gắn cờ).

## 3. Lấy `ViceHook.dll` (bắt buộc)

`build.bat` chỉ tạo **Kerosene.asi**. Game cần thêm **ViceHook.dll** (script hook).

Cách đơn giản nhất trong project:

1. Double-click **`update_vicehook.cmd`** (cần internet).
2. Script đặt file vào `build\ViceHook.dll` (và `build\xinput1_4.dll` nếu bạn dùng larp/Nerr/Vodka sau này).

Hoặc copy `ViceHook.dll` từ bản Kerosene/ViceHook đã tải sẵn vào `build\`.

## 4. Copy vào thư mục mods (test trên game thật)

### Emulator VIctory / foxhound / Ocean Drive

1. Mở Explorer, dán vào thanh địa chỉ: `%LOCALAPPDATA%\victory\mods`  
   (chưa có thì tạo folder `mods`).
2. Copy vào đó:

| Từ project | Vào `...\victory\mods\` |
|------------|-------------------------|
| `build\Kerosene.asi` | `Kerosene.asi` |
| `build\ViceHook.dll` | `ViceHook.dll` |
| **Toàn bộ** nội dung `data\` | folder tên **`Kerosene`** (đổi tên: `data` → `Kerosene`) |

### Emulator darner

- Mods: `%LOCALAPPDATA%\darner\mods` (cấu trúc giống bảng trên).
- Thêm một dòng vào `%LOCALAPPDATA%\darner\darner-settings.txt` (tạo file nếu chưa có):

  `DARNER_MODS=1`

### Emulator larp / Nerr / Vodka / …

- Thường dùng bản zip `*-larp.zip` và `bin\xinput1_4.dll`. Để test nhanh từ source: sau `update_vicehook.cmd`, copy `mods\` như trên vào thư mục mods của layer (xem `release/INSTALL-larp.txt`).

## 5. Vào game & kiểm tra

1. Mở game qua emulator.
2. Đợi thông báo kiểu **Kerosene … ready**.
3. Mở menu (phím tùy emulator, ví dụ F7 trên VIctory, F6 trên darner — xem `release/INSTALL.txt`).
4. Menu mặc định **Tiếng Việt**. Muốn đổi: **Cài đặt > Ngôn ngữ**, sau đó **tải lại plugin** (reload) như trong game/README.

Sau khi sửa code hoặc locale: chạy lại `build.bat`, chỉ cần **thay** `Kerosene.asi` (và `Kerosene\` nếu bạn đổi file trong `data\`).

## 6. Đóng gói zip (tùy chọn, không cần để test)

Khi đã có `build\Kerosene.asi`, `build\ViceHook.dll`, `build\xinput1_4.dll`:

1. Double-click **`release.bat`**.
2. Lấy file trong **`dist\`** (zip cài đặt + `SHA256SUMS.txt`).

Chỉ cần test trên máy mình thì **bước 2–5 là đủ**.

## Tóm tắt một dòng

`build.bat` → `update_vicehook.cmd` → copy `Kerosene.asi` + `ViceHook.dll` + folder `Kerosene` (từ `data\`) vào `%LOCALAPPDATA%\victory\mods` → mở game.