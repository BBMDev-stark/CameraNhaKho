# Warehouse Camera Manager (Demo)

## Chạy dự án
1) Mở thư mục bằng VS Code
2) Cài extension **Live Server**
3) Right click `index.html` -> **Open with Live Server**

> Lưu ý: Vì project dùng ES Modules (`type="module"`), bạn cần chạy qua HTTP (Live Server), không mở trực tiếp bằng file://

## Tính năng đã có
- Giám sát camera nhà kho (video demo xe cộ) + phóng to (modal)
- Báo cáo thống kê (KPI, biểu đồ mini)
- Lịch sử ghi hình (lọc, bảng, playback modal)
- Cảnh báo (lọc, xác nhận/đã xử lý, mở camera)
- Quản lý người dùng (CRUD, phân quyền)
- Cài đặt hệ thống (đổi tên hệ thống, kho, theme, auto refresh - demo)
- Quản lý thiết bị (CRUD, test kết nối - demo)
- Hỗ trợ (FAQ, export logs, reset demo)

## Lưu dữ liệu
Toàn bộ dữ liệu demo được lưu vào `localStorage` để mô phỏng database.

