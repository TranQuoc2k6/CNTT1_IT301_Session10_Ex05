# Phân tích Bài 5 – Lỗi chồng phiếu xuất kho Tiki cài bằng chuỗi nút
 
## 1. Vì sao `pop` ra mãi PX03?
 
Sau ba lần `push("PX01")`, `push("PX02")`, `push("PX03")`, chuỗi nút là:
 
```
head
 |
PX03 -> PX02 -> PX01 -> None        _size = 3
```
 
(Mỗi `push` tạo nút mới trỏ tới đỉnh cũ rồi cho `head` trỏ vào nút mới, nên phiếu in sau cùng nằm ở `head`.)
 
Mã hiện tại của `pop` chỉ đọc `value = self.head.value` rồi `return value`. Nó **không bao giờ đổi `head`** và **không giảm `_size`**. Vì vậy sau lần `pop` đầu tiên `head` vẫn trỏ tới nút **PX03**, và `_size` vẫn là 3. Lần `pop` tiếp theo lại đọc `head.value`, tức PX03 lần nữa. Mọi lần sau đều như thế, nên Console in `PX03 PX03`, còn 3 phiếu, chồng không bao giờ rỗng. Lỗi thứ ba cũng cùng gốc: chồng không bao giờ rỗng nên `peek()` luôn thấy `head` và trả PX03. Ngoài ra `peek` cũ trả `None` khi rỗng, trái với đặc tả.
 
## 2. Sửa `pop`: những dòng nào, theo thứ tự nào?
 
```python
def pop(self):
    if self.head is None:
        raise IndexError("ngăn xếp rỗng")
    value = self.head.value      # 1. đọc giá trị phiếu trên cùng TRƯỚC
    self.head = self.head.next   # 2. chuyển head sang nút thứ hai
    self._size -= 1              # 3. giảm số phiếu
    return value
```
 
So với mã cũ, thêm hai dòng: `self.head = self.head.next` và `self._size -= 1`, đặt **sau** dòng đọc giá trị và **trước** `return`.
 
**Đổi thứ tự "đọc giá trị" và "chuyển head" thì sao?** Nếu chuyển `head` trước rồi mới đọc `self.head.value`, ta đọc nhầm phiếu **kế tiếp**: ba phiếu PX01, PX02, PX03 thì lần `pop` đầu trả `PX02` thay vì `PX03` (đã chạy thử). Với chồng chỉ còn một phiếu, `head.next` là `None`, nên `self.head.value` lúc đó là `None.value` và báo `AttributeError: 'NoneType' object has no attribute 'value'` (đã chạy thử). Phải lưu giá trị vào biến `value` trước khi dời `head`.
 
## 3. Nút PX03 cũ sau khi sửa `pop`
 
Sau khi sửa, nút PX03 **không còn được tham chiếu từ đâu cả**: `head` đã trỏ sang PX02, biến `value` chỉ giữ chuỗi `"PX03"` (một chuỗi, không phải nút), và không nút nào khác trỏ tới PX03 (nút PX03 chỉ trỏ *ra* PX02, không ai trỏ *vào* nó). Python đếm số tham chiếu tới mỗi đối tượng; khi con số về 0 thì giải phóng bộ nhớ của nó. Tôi đã kiểm tra bằng `weakref`: trước `pop` nút PX03 còn sống, sau `pop` nút PX03 đã bị thu dọn. Vì vậy không cần tự "xóa" nút.
 
## 4. Vì sao `peek()` trả `None` là sai đặc tả?
 
Đặc tả quy định chồng rỗng thì `peek()` phải báo `IndexError("ngăn xếp rỗng")`. Trả `None` là nhập nhằng: người gọi không phân biệt được "chồng rỗng" với "có một phiếu mà giá trị là `None`", và `None` lẳng lặng đi tiếp trong chương trình. Hai tình huống lỗi ở màn hình quầy:
 
- Màn hình in `Phiếu trên cùng: None`, nhân viên tưởng có một phiếu tên "None" cần xử lý.
- Code của quầy viết `slip = stack.peek(); print(slip.upper())`: khi rỗng, `None.upper()` báo `AttributeError`, và lỗi xảy ra ở chỗ khác, xa nơi gây ra, rất khó truy ngược. Báo `IndexError` ngay tại `peek` thì lỗi lộ ra đúng chỗ và người gọi bắt buộc phải xử lý.
 
## 5. Độ phức tạp
 
| Thao tác | Thời gian | Ghi chú |
|---|---|---|
| `push` | **O(1)** | tạo một nút, đổi `head`, tăng `_size` |
| `pop` | **O(1)** | đọc `head`, dời `head`, giảm `_size` |
| `peek` | **O(1)** | đọc `head.value` |
| `size` | **O(1)** | trả về `_size` |
 
Cần `_size` vì nếu không có thì `size()` phải **duyệt từ `head` đếm từng nút**, tốn O(n). Màn hình quầy hiện số phiếu còn lại liên tục, nên đếm lại mỗi lần là lãng phí khi chồng lớn. Giữ `_size` thì cập nhật chỉ tốn một phép cộng/trừ mỗi `push`/`pop`, và đọc O(1). Đổi lại, phải nhớ cập nhật đúng chỗ (như lỗi quên giảm `_size` ở mã cũ).
 
## 6. Bộ dữ liệu thử
 
| # | Tình huống | Thao tác | Mong đợi (tính tay) | Chạy thật |
|---|---|---|---|---|
| 1 | Chồng 1 phiếu | `push("A")`, `size()`, `peek()`, `pop()`, `size()`, `is_empty()` | `1`, `A`, `A`, `0`, `True` | `1`, `A`, `A`, `0`, `True` |
| 2 | `pop` trên chồng rỗng | `pop()` khi rỗng | `IndexError("ngăn xếp rỗng")` | `IndexError('ngăn xếp rỗng')` |
| 3 | `push` sau khi `pop` hết | rỗng → `push("X")` | `peek()` là `X`, `size()` là 1, `head.next` là `None` | `X`, `1`, `None` |
| 4 | `peek` hai lần liên tiếp | chồng có `X` rồi `push("Y")`; `peek()`, `peek()` | `Y`, `Y`, `size()` vẫn 2 (`peek` không lấy phiếu ra) | `Y`, `Y`, `2` |
 
Ngoài ra `python chong_phieu.py` in đúng ba dòng của đề, và `pytest -q` đạt 4/4 test (mã cũ trượt cả 4).
 
## 7. So sánh `SlipStack` (chuỗi nút) với `ArrayStack` (list, đỉnh ở cuối)
 
| | `SlipStack` (chuỗi nút, đỉnh ở `head`) | `ArrayStack` (list, đỉnh ở cuối) |
|---|---|---|
| `push` | **O(1)** trong mọi trường hợp | **O(1) khấu trừ**: thường O(1), nhưng khi mảng đầy phải cấp mảng mới lớn hơn và sao chép, lần đó O(n) |
| `pop` | O(1) | O(1) (`list.pop()` ở cuối) |
| `peek` | O(1) | O(1) (`list[-1]`) |
| Bộ nhớ thêm | mỗi phiếu thêm một nút với một con trỏ `next` (và phần quản lý đối tượng), tổng O(n) con trỏ thêm; không có ô trống dự trữ | không có con trỏ `next`, nhưng giữ **chỗ trống dự trữ** (sức chứa lớn hơn số phiếu); các phần tử nằm liền nhau |
| Khi lớn lên | thêm từng nút, không sao chép | thỉnh thoảng phải sao chép cả mảng |
 
Hai cách cùng O(1) cho các thao tác chính. Chuỗi nút đảm bảo thời gian ổn định cho từng thao tác (không có lần chậm đột ngột do sao chép) nhưng tốn bộ nhớ hơn trên mỗi phần tử; mảng gọn hơn và nhanh hơn trong thực tế nhờ các phần tử nằm liền nhau, nhưng có những lần `push` tốn O(n).
 