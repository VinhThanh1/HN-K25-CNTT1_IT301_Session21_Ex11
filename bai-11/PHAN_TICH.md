1. Input / Output
Hàm	Đầu vào (kiểu dữ liệu)	Trả về khi hợp lệ	Trả về trong các bẫy
window_totals	nightly: list số nguyên/giá từng đêm; k: int	List tổng giá của mọi cửa sổ k đêm, theo thứ tự ngày nhận phòng	"k <= 0: ValueError(""số đêm phải lớn hơn 0""); k > len(nightly) hoặc sổ rỗng: []; k = 1: bản sao các giá trị; k = n: list có đúng một tổng"
cheapest_stay	nightly: list số; k: int	Tuple (ngày nhận phòng, tổng giá) có tổng nhỏ nhất	k <= 0: cùng ValueError; k > n hoặc không có cửa sổ: None; nếu nhiều cửa sổ bằng giá thấp nhất thì chọn ngày nhỏ nhất
stays_within	nightly: list số; k: int; budget: số	List chỉ số ngày nhận phòng có tổng <= budget, tăng dần	k <= 0: cùng ValueError; k > n hoặc sổ rỗng: []; tổng đúng bằng ngân sách vẫn được nhận
stay_report	nightly: list số; k: int; budget: số	List gồm hai chuỗi: dòng kỳ nghỉ rẻ nhất và dòng các ngày vừa ngân sách	"k <= 0: cùng ValueError; k > n: list một chuỗi ""{k} đêm: bảng giá chỉ có {n} đêm""; không có ngày vừa ngân sách: dòng hai ghi nhận ngày không có ngày nào"
Quy ước: n = len(nightly). Một cửa sổ hợp lệ tồn tại khi 1 <= k <= n. Số cửa sổ là n - k + 1.
2. Quy trình bốn bước
Bước 1 – Lời giải tính lại từ đầu. Với mỗi ngày nhận phòng d, cộng nightly[d] đến nightly[d + k - 1]. Cách này đúng nhưng mỗi cửa sổ đều cộng lại k giá trị.

Bước 2 – Phần việc lặp thừa. Hai kỳ nghỉ liền nhau có chung k - 1 đêm. Khi chuyển từ ngày nhận phòng d sang d + 1, chỉ có một đêm mới đi vào cửa sổ và một đêm cũ rời khỏi cửa sổ.

Bước 3 – Kỹ thuật bỏ phần lặp. Tính tổng cửa sổ đầu tiên một lần. Sau đó cập nhật:
total = total + nightly[i] - nightly[i - k]
Cộng giá đêm mới nightly[i], trừ giá đêm cũ nightly[i-k]. Mỗi lần trượt chỉ cần một phép cộng và một phép trừ, không tính lại toàn bộ cửa sổ.

Bước 4 – Cách đối chiếu. So sánh window_totals với cách vét cạn sum(nightly[d:d+k]) trên nhiều bộ dữ liệu nhỏ. Kiểm tra riêng các trường hợp rỗng, k = 1, k = n, k > n, k <= 0, các cửa sổ bằng giá và ngân sách bằng đúng tổng. Cuối cùng chạy bộ pytest, bao gồm dữ liệu 365.000 đêm để kiểm tra thời gian.
3. Giải thuật window_totals và lưu đồ
Các bước của giải thuật:
- B1: Nếu k <= 0, phát sinh ValueError("số đêm phải lớn hơn 0").
- B2: Gán n = len(nightly). Nếu k > n, trả về list rỗng.
- B3: Tính tổng k đêm đầu tiên bằng sum(nightly[:k]).
- B4: Tạo list kết quả và thêm tổng cửa sổ đầu tiên.
- B5: Duyệt i từ k đến n - 1.
- B6: Cập nhật tổng bằng cách cộng đêm mới nightly[i] và trừ đêm cũ nightly[i-k].
- B7: Thêm tổng mới vào list kết quả.
- B8: Hết vòng lặp thì trả về list kết quả.
Lưu đồ:
```mermaid
flowchart TD
    A([Bắt đầu]) --> B{ k <= 0? }
    B -- Có --> C[Phát sinh ValueError]
    B -- Không --> D[n = len nightly]
    D --> E{ k > n? }
    E -- Có --> F[Trả về []]
    E -- Không --> G[Tính tổng k đêm đầu]
    G --> H[Thêm tổng đầu vào kết quả]
    H --> I{i < n?}
    I -- Có --> J[Cộng đêm mới, trừ đêm cũ]
    J --> K[Thêm tổng mới]
    K --> L[i = i + 1]
    L --> I
    I -- Không --> M[Trả về danh sách tổng]
    C --> N([Kết thúc])
    F --> N
    M --> N
```
4. Chạy tay k = 3
Dữ liệu:
nightly = [800, 800, 950, 1200, 1200, 800, 750, 750, 800, 950, 1300, 1300, 850, 700]
k = 3
Tổng cửa sổ đầu tiên, nhận phòng ngày 0:
800 + 800 + 950 = 2550.
i	Thêm nightly[i]	Bớt nightly[i - 3]	Tổng mới	Ngày nhận phòng
3	1200	800	2950	1
4	1200	800	3350	2
5	800	950	3200	3
6	750	1200	2750	4
7	750	1200	2300	5
8	800	800	2300	6
Tại ngày 5 và ngày 6 đều có tổng 2300. Khi tìm kỳ nghỉ rẻ nhất, chỉ cập nhật nếu tổng mới nhỏ hơn tổng tốt nhất hiện tại, vì vậy ngày 5 được giữ lại do đến sớm hơn.

Toàn bộ kết quả window_totals(nightly, 3):
[2550, 2950, 3350, 3200, 2750, 2300, 2300, 2500, 3050, 3550, 3450, 2850].
5. Bộ dữ liệu thử
Đầu vào	Kết quả mong đợi	Kết quả chạy thật
window_totals(NIGHTLY, 3) với bảng giá trong đề	[2550, 2950, 3350, 3200, 2750, 2300, 2300, 2500, 3050, 3550, 3450, 2850]	Đúng như mong đợi
cheapest_stay([500, 300, 300, 500, 300, 300], 2)	(1, 600); ngày 1 và ngày 4 cùng rẻ nên lấy ngày 1	(1, 600)
window_totals(NIGHTLY, 1)	Trả lại các giá từng đêm; k = 1	Trả đúng NIGHTLY
cheapest_stay([700], 2) và window_totals([], 2)	None và []; bảng giá không đủ đêm/rỗng	None và []
window_totals(NIGHTLY, 0) hoặc cheapest_stay(NIGHTLY, -1)	"Phát sinh ValueError(""số đêm phải lớn hơn 0"")"	Đúng loại lỗi và thông báo
stay_report(NIGHTLY, 3, 2500)	"[""3 đêm rẻ nhất: nhận ngày 5, tổng 2300"", ""Vừa ngân sách 2500: nhận ngày 5, 6, 7""]"	Đúng như mong đợi
stay_report(NIGHTLY, 15, 9999)	"[""15 đêm: bảng giá chỉ có 14 đêm""]"	Đúng như mong đợi
stays_within(NIGHTLY, 3, 2000)	[], vì không cửa sổ nào có tổng không vượt 2000	[]
Ngoài các trường hợp trên, test đối chiếu ngẫu nhiên tạo 300 bộ dữ liệu nhỏ và so sánh với cách tính lại từ đầu. Test dữ liệu lớn kiểm tra cheapest_stay trên 365.000 đêm với k = 90.000 trong giới hạn 2 giây.
6. Độ phức tạp, số phép cộng
Đặt n = len(nightly) và m = n - k + 1 là số cửa sổ khi 1 <= k <= n.

Cách tính lại từ đầu:
- Mỗi cửa sổ cộng k giá trị, cần k - 1 phép cộng.
- Có m cửa sổ nên cần m * (k - 1) phép cộng.
- Độ phức tạp thời gian: O((n-k+1)k), thường viết O(nk).
- Bộ nhớ kết quả của window_totals: O(n-k+1).
Cách cửa sổ trượt:
- Tính cửa sổ đầu tiên cần k - 1 phép cộng.
- Có n-k lần trượt; mỗi lần có một phép cộng giá đêm mới và một phép trừ giá đêm cũ.
- Tổng số phép cộng: (k - 1) + (n - k) = n - 1.
- Tổng số phép trừ khi trượt: n - k.
- Độ phức tạp thời gian: O(n); bộ nhớ list kết quả là O(n-k+1).
Với n = 365.000, k = 90.000:
- Số cửa sổ: 365.000 - 90.000 + 1 = 275.001.
- Cách tính lại: 275.001 * 89.999 = 24.749.814.999 phép cộng.
- Cửa sổ trượt: 89.999 phép cộng để tính cửa sổ đầu; 275.000 phép cộng để thêm đêm mới; tổng 364.999 phép cộng và 275.000 phép trừ.
Như vậy, cửa sổ trượt giảm số phép cộng từ khoảng 24,75 tỷ xuống còn 364.999, đồng thời thời gian chạy giảm từ O(nk) xuống O(n).