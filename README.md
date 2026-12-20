# Kerosene v0.14.0-alpha

<p align="center">
  <img src="https://github.com/user-attachments/assets/eb4a60bf-39e7-4843-a749-6da4acd803c0" alt="Kerosene.gg" width="55%">
</p>

<p align="center">
  <img src="https://github.com/user-attachments/assets/aadce566-5bf6-4934-87b0-90f92bcfca14" alt="Menu Kerosene 0.13.0: Menu chính, Tìm mọi thứ, Yêu thích, Cấp vũ khí và Triệu hồi vật phẩm" width="100%">
</p>

<p align="center">
  <a href="https://www.youtube.com/watch?v=_8GTZNQ_laI"><b>▶ Xem video giới thiệu Kerosene 0.9.0</b></a>
</p>

<p align="center">Menu chế độ cốt truyện miễn phí, mã nguồn mở cho <b>GTA VI</b>, xây trên SDK <b>ViceHook</b>.</p>

<p align="center">
  <b><a href="https://kerosene.gg/download/">Tải bản phát hành mới nhất</a></b> · <a href="https://kerosene.gg">kerosene.gg</a> · <b>Mã nguồn:</b> <a href="https://github.com/ACDevkit/Kerosene">GitHub</a> (bản sao: <a href="https://git.kerosene.gg/ACDevKit/Kerosene">git.kerosene.gg/ACDevKit/Kerosene</a>)
</p>

<p align="center">
  <b>Cộng đồng:</b> <a href="https://discord.gg/sDN7XhsYy7">Discord</a> · <a href="https://fluxer.gg/FzUNNmdM">Fluxer</a> · <a href="https://www.youtube.com/@GetKerosene">YouTube</a> · <a href="https://x.com/KEROSENEGG">X</a>
</p>

Chọn file tải: Kerosene chạy trên GTA VI 1.0.2.1, bản build Xbox Series. Tìm trình giả lập của bạn bên dưới.

| Bản build của bạn | Bạn tải |
|---|---|
| **VIctory**, **foxhound**, **Ocean Drive**, **darner** | [`Kerosene-<version>-victory-darner.zip`](https://kerosene.gg/download/victory-darner) |
| **larp** (CNF) và các nhánh: bản GIMZZY, **larp-amd**, **larp-more-better**, **Nerr**, **MiniXS**, LarpCity, **bandaid**; cùng **Vodka**, **vodka-rdna** và **SHADDER** | `Kerosene-<version>-larp.zip` từ [kerosene.gg/download](https://kerosene.gg/download/) |

Không chắc? Tải một trong hai gói rồi chạy `install.bat`: công cụ sẽ tìm game và báo nếu bạn tải nhầm file zip.

## Mới trong 0.14.0

- **Hệ thống truyền động & âm thanh** (Xe > Hệ thống truyền động & âm thanh, [#211](https://github.com/ACDevkit/Kerosene/pull/211) bởi
  [Daniel210191](https://github.com/Daniel210191)): hộp số sàn thủ công hoặc tự động nhanh hơn, launch control, kiểm soát lực kéo
  và ổn định, tiếng pô và lửa xả, đồng hồ vòng tua. Tất cả tắt cho đến khi bạn bật;
  [hướng dẫn lái xe](docs/DRIVETRAIN.md) có phím điều khiển.
- **Bỏ khu vực cấm** (Thế giới > Khu vực cấm, EXP, [#290](https://github.com/ACDevkit/Kerosene/pull/290) bởi
  [artinMirzay](https://github.com/artinMirzay)): vũ khí, đánh nhau với bất kỳ ai và trộm xe quanh nhà trong cốt truyện — mỗi mục một công tắc riêng.
- **Chạy nhanh trong nhà** (Người chơi > Di chuyển, [#296](https://github.com/ACDevkit/Kerosene/pull/296) bởi
  [Daniel210191](https://github.com/Daniel210191)): chạy và sprint trong cửa hàng, phòng và khu chỉ đi bộ.
- **Mặc diện mạo họ giữ sau chương nhà tù**: không còn nhấp nháy về mặt và thân hình Jason hay Lucia; Hoàn tác đưa họ về đúng bản thân.
- **Vệ sĩ** ([#90](https://github.com/ACDevkit/Kerosene/pull/90) bởi [atatotata](https://github.com/atatotata)):
  mang bộ trang bị bạn chọn, bám theo sau trận đánh, dùng được với hỗ trợ ngắm, có thể tấn công kẻ thù,
  đợi ở cửa khi bạn vào trong và leo khi bị kẹt.
- **Lái tự động theo tuyến GPS** ([#229](https://github.com/ACDevkit/Kerosene/pull/229) bởi
  [D-E-N-U](https://github.com/D-E-N-U), [#181](https://github.com/ACDevkit/Kerosene/pull/181) bởi
  [chendaleiQ](https://github.com/chendaleiQ)).
- **Dịch chuyển xuống đường, không còn mái nhà**, và khách sạn đi bộ vào đúng cửa
  ([#84](https://github.com/ACDevkit/Kerosene/pull/84) bởi [MaximiliumM](https://github.com/MaximiliumM)).
- **Đấm siêu mạnh ném người khi chạm** ([#227](https://github.com/ACDevkit/Kerosene/pull/227) bởi
  [codeApe-7](https://github.com/codeApe-7)).
- **Mặc lại quần áo trả lại từng món**, và Đang mặc giữ phần bạn cởi để mặc lại sau
  ([#83](https://github.com/ACDevkit/Kerosene/pull/83) bởi [MaximiliumM](https://github.com/MaximiliumM)).
- **Hỗ trợ ngắm hoạt động khi menu mở**, và **ảnh chủ đề đứng yên** khi cuộn.

## Mới trong 0.13.5

- **Workshop (Menu chính > Workshop):** [kerosene.gg/workshop](https://kerosene.gg/workshop/) ngay trong game. Thử chủ đề, rồi cài, cập nhật hoặc gỡ chủ đề/addon một nút. Chỉ liệt kê bản phát hành đã kiểm tra;
  không lên mạng cho đến khi bạn bật.
- **Theme Studio (Cài đặt > Giao diện > Theme Studio):** tạo chủ đề riêng trong menu, xem mọi thay đổi cùng lúc
  và xuất để chia sẻ.
- **Chủ đề tùy biến mọi phần menu:** góc, gradient, phát sáng, ảnh và GIF, font, âm thanh và hạt. Mọi khóa,
  và sân chơi để thử: [hướng dẫn chủ đề](https://kerosene.gg/docs/themes/).
- **Addon vẽ lên màn hình** (đồng hồ tốc độ, minimap, HUD) trong widget bạn di chuyển hoặc ẩn ở Cài đặt > Widget HUD,
  phím tắt đổi ở Cài đặt > Phím tắt > Phím tắt addon. Cách làm addon:
  [hướng dẫn addon](https://kerosene.gg/docs/addons/).

Các bản cũ hơn và mọi thay đổi kèm ghi nhận: [changelog](CHANGELOG.md).

## Cài đặt

1. Tải file zip đúng build (bảng trên) từ [kerosene.gg/download](https://kerosene.gg/download/).
2. Giải nén và chạy đôi **`install.bat`**: **[1]** tìm game, hoặc **[2]** kéo thả file .exe trình giả lập
   (`victory.exe`, `darner.exe`, `larp.exe`, `vodka.exe`, `Shadder.exe`...). Sao lưu file bị thay thế và không cần quyền admin.
3. Mở game và nhấn phím menu:

| Trình giả lập | Phím menu |
|---|---|
| VIctory, foxhound, Ocean Drive | **F7** |
| darner | **F6** |
| larp, bản GIMZZY, larp-amd, larp-more-better, LarpCity, MiniXS, bandaid, Vodka, vodka-rdna, SHADDER | **F4** |
| Nerr | **F5** |
| Bất kỳ, dùng tay cầm | **RB + d-pad trái** (R1 + trái) |

**Cập nhật:** tắt game rồi chạy **`update.bat`** (trong zip và trong thư mục `Kerosene`). Giữ nguyên cài đặt
và save. **Linux (Wine, Proton, Steam Deck):** cùng các gói zip; chạy **`bash install.sh`** và sau đó **`bash update.sh`**.

Cài thủ công, file .exe nào kéo vào, chi tiết Linux và xử lý lỗi: [tài liệu](https://kerosene.gg/docs/#install),
hoặc [release/INSTALL.txt](release/INSTALL.txt) (larp và nhánh: [release/INSTALL-larp.txt](release/INSTALL-larp.txt)),
có trong mỗi zip. Chỉ để **một** bản Kerosene trong thư mục mod.

## Tính năng

- **Người chơi:** Bất tử, hồi máu, giáp, Không ngã ragdoll, Không bị văng khỏi xe, Tốc độ chạy đến 5x, Chạy nhanh trong nhà, Super Jump (và tiếp đất nổ), Focus không giới hạn,
  tàng hình, mức truy nã (6 sao, khóa), Heat, Hồ sơ tội phạm, Cấp luyện tập và Quan hệ, Đổi nhân vật,
  Noclip, Góc nhìn thứ nhất, tiền mặt và BuckMe (có khóa)
- **Đổi model:** hóa thân bất kỳ trong 2.540 ped thuộc 27 danh mục (304 động vật, có điều khiển tấn công, nhảy, gọi và bay), Mặc diện mạo họ,
  Chơi với / Sao chép NPC gần nhất, NPC đã lưu, Diện mạo nhân vật đã lưu, Khôi phục nhân vật (Failsafe)
- **Tủ đồ:** toàn bộ 6.311 món trong game cho Jason, Lucia và mọi ped, cộng 10.001 món NPC (cảnh sát,
  SWAT, quân đội, mặt nạ, trang phục thú), outfit 1:1 giữ nguyên mọi món đang mặc, Diện mạo nhân vật, Cởi hết, Lớp cơ thể, Hình dáng cơ thể (EXP)
- **Vũ khí:** mọi vũ khí trong game (130, từ catalog riêng, theo danh mục hoặc hãng, 130 biến thể), Tùy chỉnh vũ khí (mọi phụ kiện, hoàn thiện, màu và ngụy trang, chỉ số, setup và build sẵn của game), Vũ khí đã lưu (200, 1:1), Không tản và Không giật kèm thanh spread và bloom, đạn vô hạn, Gỡ hết đạn, Hỗ trợ ngắm (silent aim), đạn nổ / cháy, một hit giết, Bộ trang bị (200 bộ, 1:1)
- **Xe:** cả 327 model theo tên thật, mỗi xe có ảnh từ game, mọi phiên bản và preset (cảnh sát, taxi, cứu hộ, bộ đặc biệt),
  Mod Shop đầy đủ ô và phụ tùng, Bánh & lốp, Xe đã lưu (1:1, tới 200), Lực phanh, sửa và hiệu năng,
  sơn tùy chỉnh, nitrous, Còi cảnh sát, Lái tự động, Bám đường, Nhảy xe, nhiên liệu và chìa khóa, không tracker;
  Hệ thống truyền động & âm thanh: hộp số sàn và côn, launch control, TCS và ESC, tiếng pô và burble, đồng hồ tua
- **Triệu hồi:** xe, ped và vệ sĩ bám theo và chiến đấu; Triệu hồi theo Hash: xe, ped, vật thể,
  quần áo, phụ tùng xe, vũ khí, preset hoặc vật phẩm túi đồ theo hash hoặc tên (Ctrl+V dán); Triệu hồi vật phẩm: 1.627
  món (mọi thẻ STAKS, kho báu, tạp chí, sách, thẻ thành viên, đồ quý và vật cốt truyện) vào túi, Chỉ món còn thiếu
- **Dịch chuyển:** điểm đánh dấu, hoàn tác, điểm đã lưu, 1.414 địa điểm có tên, tọa độ; luôn đáp xuống mặt đất
- **Thế giới:** thời gian và mọi kiểu thời tiết, tuyết rơi (EXP), Sửa thời tiết game (thời tiết kẹt trên 1.0.2.1), Bỏ khu vực cấm (EXP: vũ khí, bắn/đánh ai cũng được, ném và trộm xe nơi game cấm — mỗi mục một công tắc), Dọn khu vực, Lộ bản đồ, mật độ xe và người, bạo loạn, trọng lực
- **Công cụ đạo diễn:** freecam, Ghost Observer, Chế độ quay sạch, slow motion, đồng hồ tốc độ, ESP và blip minimap,
  1.424 hoạt ảnh, NPC Inspector
- **Spooner:** đặt, kéo, xoay, đóng băng và gắn vật thể, xe và ped từ camera tự do (Chế độ Spooner có
  phím tắt riêng), trình duyệt vật thể trong camera có tìm kiếm, khoảng 4.800 tên vật thể cộng mọi xe và ped;
  mọi phím có thể đổi, chạy đầy đủ trên tay cầm
- **Sandbox:** 24 đồ chơi: Lốc xoáy, Hố đen, Súng bắn xe, Đấm siêu mạnh, Đập sàn, Telekinesis, Sóng xung kích, Lá chắn lực,
  Đảo trọng lực, Mưa xe / ped, Mưa thiên thạch, Động đất, Xe trọng lực thấp, Súng đóng băng / trọng lực / ragdoll / tiền,
  Ghế phóng, Lao nhanh, Vệt lửa, Chạm bốc cháy, Chuỗi nổ, Chế độ zombie
- **Cấp luyện tập (game 1.0.2.1):** sức mạnh, cardio và focus từng nhân vật, điểm và bài tập, khóa
  giữ giữa các phiên, Max hóa luyện tập, và máu/stamina tối đa (+10 mỗi cấp như bài tập trong game).
  Lưu và tải lại sau khi đổi sức mạnh để thấy cơ thể mới.
- **Menu:** Tìm mọi thứ (toàn menu, xe, ped, vũ khí, địa điểm và hoạt ảnh theo tên khi gõ), Yêu thích
  (50 tùy chọn và trang riêng, danh sách xe/ped/vũ khí/vật phẩm/địa điểm/hoạt ảnh yêu thích), Ghi nhớ tùy chọn, Gán phím, phím tắt bàn phím hoặc tay cầm, 9 ngôn ngữ,
  chủ đề tùy chỉnh, addon, Workshop (chủ đề và addon từ kerosene.gg, cài và cập nhật trong menu), Đặt lại Kerosene (cài đặt và nhân vật về mặc định)

Mọi tính năng và trạng thái: [docs/FEATURES.md](docs/FEATURES.md) và [kerosene.gg](https://kerosene.gg/#status).

**Huy hiệu:** không huy hiệu = đã kiểm trong game; **EXP** = dựa trên native chưa xác nhận trong game (Cài đặt >
Tùy chọn thử nghiệm khóa chúng); **N/A** = chưa có native trên 1.0.2.1 (dòng ghi phương án thay thế).
*Cài đặt > Nâng cao > Chẩn đoán* kiểm tra native trực tiếp.

## Ngôn ngữ

Tiếng Việt (mặc định trong bản việt hóa này), English, 简体中文, Français, Deutsch, Polski, Español (Latinoamérica),
Português (Brasil), Русский và Türkçe: **Cài đặt > Ngôn ngữ**, rồi tải lại plugin. Tên quần áo, xe, vũ khí và vật phẩm dùng bản dịch của game theo ngôn ngữ;
phần chưa dịch (các dòng mới 0.13.0, 0.13.1 và 0.13.5, tạm thời) hiển thị tiếng Anh. Muốn đóng góp bản dịch:
[docs/TRANSLATING.md](docs/TRANSLATING.md).

## Điều khiển

| | Bàn phím | Tay cầm (Xbox / PlayStation) |
|---|---|---|
| Mở / đóng | F7 / F6 / F4 / F5 (xem Cài đặt)* | RB + d-pad trái (R1 + trái)* |
| Di chuyển / đổi giá trị | Mũi tên (hoặc Num 8 2 4 6) | d-pad |
| Chọn / Quay lại | Enter (Num 5) / Backspace hoặc - (Num 0) | A / B (cross / circle) |
| Tìm mọi thứ / Yêu thích | / trên mọi trang / = trên mọi dòng (Shift+= trang đó) | Menu chính > Tìm mọi thứ / Yêu thích > Thêm yêu thích |
| Noclip, freecam | WASD, Space/E lên, Ctrl/Q xuống, Shift nhanh, Alt chậm | cần gạt, trigger |
| Phím tắt và Gán phím | phím bạn chọn* | hai nút bạn chọn* |

\* Đổi trong **Cài đặt > Phím tắt** (addon riêng: **Cài đặt > Phím tắt > Phím tắt addon**). Phím mặc định tránh trùng từng trình giả lập; danh sách đầy đủ và
điều khiển Spooner: [tài liệu](https://kerosene.gg/docs/#hotkeys). Tay cầm Xbox, PlayStation và Switch Pro qua USB hoặc Bluetooth không cần cài thêm; WASD vẫn lái xe khi menu mở.

## Workshop, chủ đề và addon

- **Workshop:** Menu chính > Workshop cài và cập nhật chủ đề/addon từ
  [kerosene.gg/workshop](https://kerosene.gg/workshop/). Mọi file được kiểm với danh sách kerosene.gg ký;
  thay đổi cài đặt addon của bạn được giữ qua các bản cập nhật. Đăng tác phẩm:
  [docs/WORKSHOP.md](docs/WORKSHOP.md).
- **Chủ đề:** chọn trong Cài đặt > Giao diện > Chủ đề, tạo trong Theme Studio, hoặc viết file `.ini` thủ công:
  [hướng dẫn chủ đề](https://kerosene.gg/docs/themes/) (cũng có `Kerosene\themes\README.txt`).
- **Addon:** plugin khác thêm trang, triệu hồi, vẽ HUD và có phím tắt. Đặt `.asi` của addon
  cạnh `Kerosene.asi`, hoặc cài từ Workshop — chỉ cài addon bạn tin cậy. Làm addon chỉ cần một
  header C và hai hàm: [hướng dẫn addon](https://kerosene.gg/docs/addons/), [docs/ADDONS.md](docs/ADDONS.md)
  và `examples\` (API addon bởi [NaVAWU](https://github.com/NaVAWU), #30; triệu hồi bởi [Kyuhl](https://github.com/Kyuhl), #102).

## Giới hạn đã biết (alpha)

Phát một clip hoạt ảnh và bỏ qua nhiệm vụ chưa có native trên 1.0.2.1. Khi chơi model khác,
cốt truyện không tìm được Jason hay Lucia (dùng Mặc diện mạo họ thay vì đổi model). Tiền mặt chỉ cho build 1.0.2.1. Danh sách đầy đủ và lý do: [docs/KNOWN-LIMITS.md](docs/KNOWN-LIMITS.md).

## Build từ mã nguồn

Cài Visual Studio 2022+ (hoặc Build Tools) với **Desktop development with C++** rồi chạy đôi `build.bat`:
tạo `build\Kerosene.asi` (SDK ViceHook có sẵn trong `sdk\vicehook`). `release.bat` tạo hai file zip và
danh sách SHA-256 trong `dist\`. Trên Linux hoặc macOS, `make` build cùng `Kerosene.asi` bằng clang-cl và
[xwin](https://github.com/Jake-Shadle/xwin) (saucecode's #118). Lần build đầu tải zip mã nguồn SafetyHook 0.7.0 đã ghim
mà Hệ thống truyền động & âm thanh dùng (kiểm hash; đặt trong `build\` để build offline). Chi tiết,
cấu trúc mã và ghi chú nghiên cứu: [docs/DEVELOPING.md](docs/DEVELOPING.md).

## Ghi nhận

- [ViceHook](https://github.com/0x000NULL/vicehook) (MIT): script hook Kerosene chạy trên (có trong các gói zip).
  NativeDB GTA VI của ScriptHook VI
  (CC BY 4.0): tên native. Danh sách tên ViceViewerVI / OpenVI-CE (MIT). vicerpf: công cụ archive dữ liệu script. [bcpack-rs](https://github.com/Ahmet-Dedeler/bcpack-rs) của Ahmet Dedeler (MIT OR Apache-2.0): đọc kho texture game cho Vehicle
  Pictures (`src/ttpf.cpp` là bản port C++), kèm bảng rANS [silicon-rans](https://github.com/microsoft/silicon-rans) (MIT) của Microsoft. [GTA VI Landmarks Data](https://map.gtadb.org) (CC BY 4.0) bởi gtadb.org và cộng tác viên: vị trí trong
  `locations.txt` (định dạng lại, thêm vùng và danh mục). [SafetyHook](https://github.com/cursey/safetyhook) của
  cursey (BSL-1.0), với [Zydis](https://github.com/zyantific/zydis) và [Zycore](https://github.com/zyantific/zycore-c)
  (MIT): callback game của Hệ thống truyền động & âm thanh. [VIper Manual Transmission](https://github.com/viper-mods/mod-manual-transmission)
  của viper-community (GPL-3.0-or-later): nghiên cứu làm nền cho hộp số, côn, thiết bị xe tải và pô
  (không có mã của mod đó trong Kerosene); ghi nhận bobinson về yêu cầu, tuning và playtest.
- Mọi người gửi mã, nghiên cứu, bản dịch và báo lỗi, cùng nghiên cứu Kerosene dựa trên:
  **[docs/CREDITS.md](docs/CREDITS.md)**. Cảm ơn.

`release\THIRD-PARTY.txt` có chi tiết và giấy phép. Không liên kết với Rockstar Games hay Take-Two. Chỉ chế độ cốt truyện;
Kerosene không đụng chế độ online. Kho lưu trữ không chứa file game: script trong `tools/` đọc bản sao game của bạn.

## Giấy phép

Kerosene theo giấy phép MIT (`LICENSE`), bản quyền (c) 2026 ACDevkit và cộng tác viên Kerosene. Mã nguồn chính thức:
[github.com/ACDevkit/Kerosene](https://github.com/ACDevkit/Kerosene) (bản sao tại [git.kerosene.gg/ACDevKit/Kerosene](https://git.kerosene.gg/ACDevKit/Kerosene)) và trang chính thức [kerosene.gg](https://kerosene.gg).
Fork và build lại được chào đón theo MIT: giữ thông báo bản quyền và cho phép trong `LICENSE`, và giữ
ghi nhận bên thứ ba ở trên và trong `release\THIRD-PARTY.txt` (NativeDB và dữ liệu landmark cần ghi nguồn theo CC BY 4.0). Phần bên thứ ba giữ giấy phép riêng.