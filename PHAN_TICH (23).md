# Phân tích lỗi: hàng chờ đóng gói cài bằng chuỗi nút

## 1. Chuỗi nút sau ba lần enqueue (mã hiện tại)

Trong mã hiện tại (enqueue thiếu self.tail = node ở nhánh else):

* Lần 1 (enqueue("TK101")): self.tail is None đúng -> head và tail cùng trỏ tới nút \[TK101 | None\].
* Lần 2 (enqueue("TK102")): self.tail is None sai -> tail.next trỏ tới nút \[TK102 | None\], nhưng self.tail không được cập nhật nên vẫn trỏ tới nút TK101.
* Lần 3 (enqueue("TK103")): self.tail is None sai -> tail.next bị ghi đè để trỏ tới nút \[TK103 | None\], còn self.tail vẫn trỏ tới nút TK101.

Sơ đồ liên kết sau 3 lần enqueue:

```
head ──► [TK101 | next] ──► [TK103 | None]
  ▲
tail

         [TK102 | None]   (mồ côi, không nút nào trỏ tới)
```

* head trỏ tới nút TK101.
* tail vẫn trỏ tới nút TK101 (lẽ ra phải trỏ tới TK103).
* Nút TK102 nằm ở đâu? Nút TK102 bị ghi đè tham chiếu khi thực hiện self.tail.next = node ở lần thêm TK103 vì tail vẫn đang đứng ở TK101. Nút TK102 không còn được tham chiếu từ chuỗi nút và sẽ được bộ thu gom rác (garbage collector) giải phóng.
* Vì sao TK102 bị mất? Vì enqueue không cập nhật self.tail = node khi thêm phần tử vào cuối danh sách (nhánh else), khiến tail đứng yên tại TK101 và lần thêm sau ghi đè TK101.next từ TK102 thành TK103. Khi dequeue chạy: lần 1 lấy TK101 (head sang TK103), lần 2 lấy TK103 (head thành None), lần 3 gặp head is None nên báo IndexError("hàng đợi rỗng") dù \_size vẫn là 1 (do \_size chỉ đếm số lần enqueue/dequeue chứ không phản ánh số nút thực tế).

## 2. Sửa enqueue; vì sao peek lộ lỗi; sửa peek

* Sửa enqueue: Trong nhánh else, sau khi gắn self.tail.next = node, cần cập nhật self.tail = node.
* Vì sao sau khi sửa enqueue, peek() lại trả sai đơn? Vì peek() hiện tại đang viết return self.tail.value (trả về đơn ở cuối hàng), trong khi hàng đợi FIFO lấy ra và xem trước ở đầu hàng (self.head). Khi hàng có từ 2 đơn trở lên (TK101 vào trước, TK102 vào sau), self.tail.value trả về đơn mới vào (TK102) thay vì đơn đứng đầu (TK101).
* Sửa peek: Trả về self.head.value (sau khi đã kiểm tra if self.head is None: raise IndexError("hàng đợi rỗng")).

## 3. Hàng rỗng rồi thêm 2 đơn

Giả sử đã sửa enqueue và peek, nhưng chưa sửa dequeue (dequeue chỉ gán self.head = self.head.next mà không đưa self.tail về None khi self.head trở thành None). Bắt đầu từ trạng thái có TK101 -> TK102 -> TK103 (head ở TK101, tail ở TK103):

| Bước | head | tail | Chuỗi nút |
| --- | --- | --- | --- |
| dequeue() lấy TK101 | TK102 | TK103 | TK102 -> TK103 -> None |
| dequeue() lấy TK102 | TK103 | TK103 | TK103 -> None |
| dequeue() lấy TK103 | None | TK103 (lỗi: chưa về None) | (rỗng, nhưng tail vẫn trỏ TK103) |
| enqueue("TK104") | None | TK104 | TK103 -> TK104 -> None (gắn sau nút cũ) |
| enqueue("TK105") | None | TK105 | TK103 -> TK104 -> TK105 -> None |

* Sau lần dequeue lấy TK103: head trỏ tới None, còn tail vẫn trỏ tới nút cũ TK103 (vì dequeue chưa đặt self.tail = None khi self.head is None).
* Lần enqueue("TK104") gắn nút vào đâu? Do enqueue kiểm tra if self.tail is None: (đang là False vì tail vẫn trỏ tới nút TK103), enqueue đi vào nhánh else và gắn TK104 vào sau nút cũ TK103 (self.tail.next = node, rồi self.tail = node). Trong khi đó self.head vẫn là None, nên khi gọi dequeue() để lấy đơn mới vào, chương trình báo IndexError("hàng đợi rỗng") và đơn mới không bao giờ đóng gói được.

## 4. Sửa dequeue; tail is None

* Sửa dequeue: Sau khi cập nhật self.head = self.head.next và self.\_size -= 1, kiểm tra if self.head is None: self.tail = None.
* Vì sao enqueue dựa vào tail is None để nhận biết hàng rỗng? Vì khi hàng đợi rỗng hoàn toàn, không có phần tử đầu lẫn phần tử cuối nên cả head và tail đều phải là None. Kiểm tra self.tail is None giúp xác nhận không còn nút cuối nào tồn tại; tuy nhiên điều này chỉ đúng khi bất biến (invariant) của cấu trúc dữ liệu được giữ vững: mỗi khi head trở thành None trong dequeue, tail cũng phải được đưa về None.

## 5. Big-O; nếu không có tail

| Thao tác | Độ phức tạp thời gian (có head và tail) | Độ phức tạp không gian phụ |
| --- | --- | --- |
| enqueue(order) | $O(1)$ | $O(1)$ |
| dequeue() | $O(1)$ | $O(1)$ |
| peek() | $O(1)$ | $O(1)$ |
| size() | $O(1)$ | $O(1)$ |

* Nếu không có tail, enqueue(order) phải duyệt từ self.head dọc theo con trỏ .next đến cuối danh sách liên kết đơn để gắn nút mới, nên độ phức tạp thời gian tăng từ $O(1)$ thành $O(n)$ (với $n$ là số phần tử hiện có trong hàng đợi).

## 6. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi | Sau khi sửa |
| --- | --- | --- |
| Hàng 1 đơn: enqueue("TK1"), peek(), size(), dequeue(), size() | peek() == "TK1", size() == 1; dequeue() == "TK1", size() == 0, q.head is None, q.tail is None | Đạt (khớp kết quả mong đợi) |
| Lấy hết rồi thêm lại: enqueue("A"), dequeue(), enqueue("X"), enqueue("Y"), dequeue(), dequeue() | dequeue() lần 1 là "A", q.tail is None; sau đó dequeue() trả "X" rồi "Y", size() == 0 | Đạt (khớp kết quả mong đợi) |
| peek khi rỗng: hàng mới tạo hoặc đã dequeue hết, gọi q.peek() | Báo IndexError("hàng đợi rỗng"), size() giữ nguyên 0 | Đạt (khớp kết quả mong đợi) |
| Thêm xen kẽ lấy: enqueue("1"), enqueue("2"), dequeue(), enqueue("3"), peek(), dequeue(), dequeue() | dequeue() lấy "1", peek() thấy "2", sau đó dequeue() lấy "2" rồi "3", size() == 0 | Đạt (khớp kết quả mong đợi) |

## 7. Vì sao test có sẵn kiểm tra q.tail is None ngay sau khi lấy hết?

Dù kết quả trả về của dequeue() (giá trị "A") lúc vừa lấy hết phần tử cuối cùng vẫn đúng, nhưng nếu q.tail không được đưa về None thì trạng thái nội bộ của hàng đợi đã vi phạm bất biến (head is None nhưng tail vẫn trỏ tới nút cũ). Lỗi này sẽ bộc lộ ngay ở thao tác enqueue tiếp theo khi hàng đang rỗng, làm nút mới bị gắn vào sau nút cũ đã bị loại bỏ trong khi head vẫn là None. Kiểm tra assert q.tail is None giúp bắt sớm lỗi quên reset tail khi dequeue phần tử cuối ngay tại thời điểm phát sinh.
