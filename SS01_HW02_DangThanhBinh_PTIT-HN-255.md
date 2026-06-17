# BÀI 2: Tối ưu Prompt (Giải nghĩa logic code Java)

## Prompt sau khi tối ưu

Hãy giải thích ngắn gọn logic nghiệp vụ của hàm `checkLevel(int points)`. Mô tả rõ các điều kiện rẽ nhánh, giá trị đầu vào tương ứng với từng kết quả trả về và ý nghĩa của các mức thành viên được xác định trong hàm.

## Phản hồi nhận được từ AI

Hàm `checkLevel(int points)` dùng để xác định hạng thành viên dựa trên số điểm tích lũy của khách hàng.

- Nếu `points >= 1000`, hàm trả về `"VIP"`, nghĩa là khách hàng đạt hạng thành viên VIP.
- Nếu `points < 1000`, hàm trả về `"Standard"`, nghĩa là khách hàng thuộc hạng thành viên tiêu chuẩn.

Ví dụ:

- `checkLevel(1200)` → `"VIP"`
- `checkLevel(1000)` → `"VIP"`
- `checkLevel(800)` → `"Standard"`

Tóm lại, điều kiện rẽ nhánh duy nhất của hàm là kiểm tra xem số điểm tích lũy có từ 1000 điểm trở lên hay không để phân loại khách hàng thành VIP hoặc Standard.
