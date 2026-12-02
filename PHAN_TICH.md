# Phân tích và thiết kế: số cách chọn hộp quà

## 1. Input / Output

| Hàm | Đầu vào (kiểu dữ liệu) | Trả về khi hợp lệ | Trả về trong các bẫy |
|---|---|---|---|
| `choose_count_v1(n, k)` | n (số nguyên int), k (số nguyên int) | Số nguyên không âm là số cách chọn k ô trong n ô (ví dụ n=5, k=2 trả về 10) | Bẫy 1 (k=0 hoặc k=n): trả về 1; Bẫy 2 (k<0 hoặc k>n): trả về 0; Bẫy 4 (n=300, k=150): quá chậm do đệ quy mũ |
| `choose_count_v2(n, k)` | n (số nguyên int), k (số nguyên int) | Số nguyên không âm là số cách chọn k ô trong n ô (cùng kết quả với v1) | Bẫy 1 (k=0 hoặc k=n): trả về 1; Bẫy 2 (k<0 hoặc k>n): trả về 0; Bẫy 4 (300, 150): trả về đúng số nguyên lớn 89 chữ số không qua số thực; Bẫy 5: chạy dưới 2 giây, không lỗi RecursionError |
| `prize_message(n, k)` | n (số nguyên int), k (số nguyên int) | Chuỗi Có <số cách> cách chọn <k> ô trong <n> ô. | Bẫy 2 (k > n với n > 0, k > 0): Không đủ ô: cần chọn <k> ô nhưng chỉ có <n> ô.; Bẫy 3 (n <= 0 hoặc k <= 0): Dữ liệu trò chơi không hợp lệ. |

## 2. Giải pháp 1

Ý tưởng: Dùng đệ quy thuần theo công thức Pascal. Với hộp cuối cùng trong n hộp, ta có hai lựa chọn: chọn nó (còn phải chọn k - 1 hộp trong n - 1 hộp còn lại) hoặc không chọn nó (chọn k hộp trong n - 1 hộp còn lại), rồi cộng hai kết quả.

Minh họa trên ví dụ ở mục 1: Với 5 hộp chọn 2 (C(5, 2)):
- Hoặc chọn hộp thứ 5 -> cần chọn 1 trong 4 hộp đầu: C(4, 1) = 4 cách.
- Hoặc không chọn hộp thứ 5 -> cần chọn 2 trong 4 hộp đầu: C(4, 2) = 6 cách.
- Tổng cộng: 4 + 6 = 10 cách.

Mã giả:
- Nếu k < 0 hoặc k > n: trả về 0.
- Nếu k == 0 hoặc k == n: trả về 1.
- Trả về choose_count_v1(n - 1, k - 1) + choose_count_v1(n - 1, k).

Ba câu hỏi kiểm tra (nếu là đệ quy); độ sâu call stack lớn nhất:
- Trường hợp cơ sở: k < 0 hoặc k > n (trả về 0), và k == 0 hoặc k == n (trả về 1).
- Phần ghép: Cộng hai bài toán con nhỏ hơn là choose_count_v1(n - 1, k - 1) và choose_count_v1(n - 1, k).
- Tiến về cơ sở: Mỗi lần gọi giảm n đi 1 (và giảm k đi 1 hoặc giữ nguyên k) nên chắc chắn chạm k == 0 hoặc k == n.
- Độ sâu call stack lớn nhất: n lời gọi (ví dụ với n = 5 là 5 tầng; với n = 300 là 300 tầng).

## 3. Giải pháp 2

Ý tưởng: Dùng quy hoạch động 1 chiều (vòng lặp) tính từng hàng của tam giác Pascal từ dưới lên trên mảng dp có kích thước min(k, n - k) + 1. Khi tính hàng thứ i, cập nhật từ phải sang trái để tái sử dụng kết quả của hàng trước mà không cần lưu cả bảng 2 chiều và không dùng đệ quy.

Minh họa trên ví dụ ở mục 1: Với n = 5, k = 2, khởi tạo dp = [1, 0, 0] rồi lặp i từ 1 đến 5:
- i = 1 -> [1, 1, 0]; i = 2 -> [1, 2, 1]; i = 3 -> [1, 3, 3]; i = 4 -> [1, 4, 6]; i = 5 -> [1, 5, 10].
- Kết quả là dp[2] = 10.

Mã giả:
- Nếu k < 0 hoặc k > n: trả về 0.
- Nếu k == 0 hoặc k == n: trả về 1.
- Nếu k > n - k: gán k = n - k.
- Tạo mảng dp gồm k + 1 phần tử bằng 0, đặt dp[0] = 1.
- Với i từ 1 đến n:
  - Đặt j = min(i, k).
  - Trong khi j >= 1: gán dp[j] = dp[j] + dp[j - 1], giảm j đi 1.
- Trả về dp[k].

Ba câu hỏi kiểm tra (nếu là đệ quy); độ sâu call stack lớn nhất: Giải pháp 2 không dùng đệ quy nên không phát sinh call stack đệ quy (độ sâu call stack là 1).

## 4. Đo thời gian và số lời gọi

| Kích thước | Giải pháp 1 (giây) | Giải pháp 2 (giây) | Số lời gọi GP1 | Số lời gọi GP2 |
|---|---|---|---|---|
| n = 16, k = 8 | 0.003067 | 0.000012 | 25.739 lời gọi | 0 lời gọi đệ quy (100 ô cập nhật) |
| n = 18, k = 9 | 0.007941 | 0.000018 | 97.239 lời gọi | 0 lời gọi đệ quy (126 ô cập nhật) |
| n = 20, k = 10 | 0.022485 | 0.000008 | 369.511 lời gọi | 0 lời gọi đệ quy (155 ô cập nhật) |
| n = 22, k = 11 | 0.092631 | 0.000010 | 1.410.863 lời gọi | 0 lời gọi đệ quy (187 ô cập nhật) |

Phiên bản Python và máy đo: Python 3.14.6 (64-bit), Windows.

## 5. So sánh

| Tiêu chí | Giải pháp 1 | Giải pháp 2 |
|---|---|---|
| Thời gian (Big-O) | O(2^n) | O(n * min(k, n - k)) |
| Bộ nhớ phụ, kể cả call stack (Big-O) | O(n) | O(min(k, n - k)) |
| Kết quả đo | Tăng rất nhanh theo cấp số nhân, n=22 đã mất ~0.093 giây | Gần như tức thì (~0.00001 giây cho n=22) |
| Dễ đọc, dễ bảo trì | Rất ngắn và dễ đọc, sát định nghĩa toán học | Dễ đọc với vòng lặp cơ bản, dễ bảo trì |
| Phù hợp với bối cảnh | Không phù hợp, 40 chọn 20 hoặc 300 chọn 150 sẽ treo màn hình | Rất phù hợp, xử lý 300 chọn 150 trong vài mili-giây, không sợ RecursionError |

Giải pháp được chọn và lý do: Chọn Giải pháp 2 cho prize_message vì thời gian chạy O(n * k) cực nhanh (đạt yêu cầu dưới 2 giây với bản đồ 300 chọn 150), bộ nhớ phụ nhỏ O(k), chỉ dùng phép cộng số nguyên nên không bị sai số làm tròn số thực với số 89 chữ số, và không dùng đệ quy nên tránh hoàn toàn lỗi RecursionError trên thiết bị cấu hình thấp.

## 6. Chạy tay

| Bước | Giải pháp 1 | Giải pháp 2 |
|---|---|---|
| 1 | Gọi C(5,2) -> tách thành C(4,1) + C(4,2) | Khởi tạo dp = [1, 0, 0] |
| 2 | C(4,1) -> C(3,0)[1] + C(3,1); C(3,1) -> C(2,0)[1] + C(2,1); C(2,1) -> C(1,0)[1] + C(1,1)[1] (kết quả 4) | i = 1: cập nhật dp[1] = 1 -> [1, 1, 0] (1 ô) |
| 3 | C(4,2) -> C(3,1) + C(3,2) | i = 2: cập nhật dp[2] = 1, dp[1] = 2 -> [1, 2, 1] (2 ô) |
| 4 | Trong C(3,1) tính lại C(2,0), C(2,1), C(1,0), C(1,1) (kết quả 3) | i = 3: cập nhật dp[2] = 3, dp[1] = 3 -> [1, 3, 3] (2 ô) |
| 5 | Trong C(3,2) -> C(2,1) + C(2,2)[1], lại tính lại C(2,1), C(1,0), C(1,1) (kết quả 3) | i = 4: cập nhật dp[2] = 6, dp[1] = 4 -> [1, 4, 6] (2 ô) |
| 6 | Cộng C(4,1) + C(4,2) = 4 + 6 = 10 | i = 5: cập nhật dp[2] = 10, dp[1] = 5 -> [1, 5, 10] (2 ô), kết quả 10 |

Bài toán con bị tính lặp lại; tổng số lời gọi:
- Giải pháp 1: Các bài toán con bị tính lặp lại gồm C(3,1) (2 lần), C(2,1) (3 lần), C(2,0) (2 lần), C(1,0) (3 lần), C(1,1) (3 lần). Tổng số lời gọi hàm là 19 lần.
- Giải pháp 2: Không có bài toán con nào bị tính lặp lại; tổng số ô được tính là 9 ô.
