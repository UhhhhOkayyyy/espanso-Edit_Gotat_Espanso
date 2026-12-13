# Edit Gõ tắt Espanso — ghi chú dự án

Trang web 1 file (`index.html`, bản sao y hệt `Edit_Gotat_Espanso.html`) để sửa file gõ tắt Espanso `Go_Tat_by_Canh.yml` (OneDrive…/Espanso/match). Chạy trên Chrome/Edge (File System Access API), host bằng GitHub Pages.

## Cấu trúc
- `index.html` = HTML + CSS + thư viện js-yaml (nhúng sẵn, dòng dài ở giữa file — đừng đọc/sửa) + script chính ở cuối file.
- Sau khi sửa `index.html`, luôn copy sang `Edit_Gotat_Espanso.html` cho giống hệt.
- Favicon mặc định = icon app Espanso, nhúng base64 trong `<link id="fav">`.

## Tính năng hiện có
- KHÔNG tự lưu. Lưu bằng nút 💾 Lưu hoặc Ctrl+S. Thêm dòng mới (nút 💾 ở dòng trống) và xoá thì ghi file ngay.
- Luôn có 2 dòng trống ở đầu bảng để thêm nhanh; lưu xong tự bù lại đủ 2 dòng. Ctrl+Enter = lưu dòng trống.
- Không còn sao lưu .yml.bak.
- Ghim 📌 (không giới hạn), nhớ trong localStorage `gotat-pins:<tên file>` theo từ tắt; dòng ghim hiện trên cùng.
- Xoá cần bấm 2 lần (lần 1 hiện "❓ Xoá?", 3 giây).
- Âm thanh báo sau mỗi thao tác xong (Web Audio, hàm `ding`).
- Theme: Dim, Dracula, Luxury, Business, Silk, Classic, Indigo, Neon, Glass, Sky, Dark, Night — sắp xếp / ghim / xoá (2 lần bấm) / khôi phục.
- Favicon đổi được bằng nút 🖼️ (dán link ảnh), nút ↺ về mặc định.
- Cả trang rộng tối đa 950px. Hàng thông tin: đường dẫn thư mục (bấm để copy) + tên file + số mục trên 1 dòng.
- Tự mở lại file lần trước (handle lưu trong IndexedDB), nạp dần 20 dòng khi cuộn.

## Quy tắc khi sửa
- Mọi thao tác xoá phải có xác nhận (bấm 2 lần hoặc nút xác nhận).
- Mọi thao tác xong và đã lưu phải có âm thanh báo.
- Trước khi push: `node --check` phần script chính và chạy thử bằng Playwright (giả lập showOpenFilePicker).
