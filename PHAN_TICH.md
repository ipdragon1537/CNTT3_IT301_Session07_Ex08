# Phân tích lỗi: nút "Bài trước" và "Bài tiếp theo"

## 1. current ở đâu sau play_first() và next_song()? prev_song() hiện tại dời theo liên kết nào?

- Sau play_first(), current trỏ đến node ZM001.
- Sau next_song(), current trỏ đến node ZM002.
- Trong prev_song() hiện tại, chương trình sử dụng current.next nên vẫn di chuyển về phía trước, từ ZM002 sang ZM003, thay vì lùi về ZM001.

## 2. Dòng lệnh cần sửa trong prev_song

self.current = self.current.next

 --> Chỉ cần thay .next thành .prev

## 3. Lần bấm "Bài trước" thứ hai: current thành gì? Vì sao AttributeError?

- Sau lần bấm "Bài trước" thứ nhất, current đang ở ZM003 do sử dụng sai liên kết next.
- Khi bấm lần thứ hai, chương trình thực hiện self.current = self.current.next.
- Vì ZM003 là node cuối nên current.next có giá trị None.
- Khi đó current trở thành None.

Dòng return tiếp tục truy cập self.current.value nên gây ra lỗi AttributeError

## 4. Vì sao phải kiểm tra biên trước khi dời current?

Phải kiểm tra biên trước khi di chuyển để tránh current trở thành None khi đang ở bài đầu hoặc bài cuối.

Nếu không kiểm tra, trình phát sẽ mất vị trí bài đang phát và không thể truy cập thuộc tính value.

Khi không thể di chuyển, cần giữ nguyên current và trả về thông báo tương ứng.

## 5. Điều kiện "đang ở bài cuối", "đang ở bài đầu" chỉ dùng current

- Đang ở bài cuối: self.current.next is None.
- Đang ở bài đầu: self.current.prev is None.

## 6. Trình phát mới mở: current là gì? next_song() báo lỗi gì?

- Khi khởi tạo Player, current có giá trị None vì chưa phát bài nào.
- Khi gọi next_song(), chương trình truy cập self.current.next trong khi current là None.
- Do đó, chương trình sẽ báo lỗi AttributeError

## 7. play_first() khi danh sách chưa có bài: hiện tại làm gì, sửa thế nào?

- Khi danh sách trống, self.head có giá trị None.
- Lệnh self.current = self.head khiến current vẫn là None.
- Dòng return truy cập self.current.value nên gây lỗi AttributeError.

Cần kiểm tra xem danh sách có rỗng hay không trước khi hát

## 8. Số bước mỗi lần bấm nút; nếu là danh sách liên kết đơn thì nút "Bài trước" tốn bao nhiêu?

- Với danh sách liên kết đôi, mỗi lần bấm "Bài trước" hoặc "Bài tiếp theo" chỉ cần kiểm tra điều kiện và di chuyển qua một liên kết.
- Độ phức tạp thời gian: O(1), không phụ thuộc số lượng bài hát.
- Nếu sử dụng danh sách liên kết đơn, thao tác "Bài trước" phải duyệt từ đầu danh sách để tìm node đứng trước current.
- Độ phức tạp thời gian: O(n).

## Bảng trạng thái (nên điền)

| Thao tác            | current trước | current sau | Thông báo trả về                     |
| ------------------- | ------------- | ----------- | ------------------------------------ |
| play_first()        | None          |ZM001        |Đang phát: ZM001                      |
| next_song()         | ZM001         |ZM002        |Đang phát: ZM002                      |
| prev_song()         | ZM002         |ZM001        |Đang phát: ZM001                      |
| prev_song()         | ZM001         |ZM001        |Đã ở bài đầu, không thể lùi.          |
| next_song() ở ZM003 | ZM003         |ZM003        |Đã ở bài cuối, không thể chuyển tiếp. |
