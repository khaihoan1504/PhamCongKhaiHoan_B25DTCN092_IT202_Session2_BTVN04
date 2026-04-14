-- 1. Phân tích
-- Giải pháp 1: sửa trực tiếp dùng alter
-- Giải pháp 2: tạo cột mới varchar rồi xóa cột cũ or đổi tên
-- 2. So sánh
-- Tốc độ: 1 nhanh hơn vì cần ít lệnh
-- Dung lượng: 1 tốn ít bộ nhớ
-- Rủi ro: 1 rủi ro cao hơn 2 vì sửa trực tiếp dữ liệu thì sẽ làm ứng dụng dễ bị treo
-- Lựa chọn cách 2 là tối ưu nhất
-- 3. Thực thi
ALTER TABLE USERS
MODIFY COLUMN Phone VARCHAR (15)