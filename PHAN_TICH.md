# Phân tích lỗi: lịch trực tài xế

## 1. Sơ đồ tham chiếu của make_board(3) (mã hiện tại)

```
board --> [ ô0, ô1, ô2 ]
            |    |
            -----------> cùng một list con []
```

List ngoài có 3 ô, cả 3 ô trỏ tới đúng 1 list con vì `[[]] * 3` chỉ sao chép tham chiếu, không tạo list con mới

Kiểm chứng: `board[0] is board[1]` cho `True`, nên `assign(board, 0, "An")` thêm An vào cả ba ngày

## 2. make_board sau khi sửa; kiểm chứng bằng is

```python
board = []
for _ in range(days):
    board.append([])
return board
```

Mỗi vòng lặp tạo một list `[]` mới nên `board[0] is board[1]` cho `False`, lịch in ra `[['An'], ['Bình'], []]`

## 3. Chạy tay remove_absent

`drivers = ["An", "Bình", "Chi", "Dũng", "Em"]`, `absent = ["Bình", "Chi"]`

| Lượt | Chỉ số đang xét | Tên đang xét | List sau lượt                       |
| ---- | --------------- | ------------ | ----------------------------------- |
| 1    | 0               | An           | ["An", "Bình", "Chi", "Dũng", "Em"] |
| 2    | 1               | Bình         | ["An", "Chi", "Dũng", "Em"]         |
| 3    | 2               | Dũng         | ["An", "Chi", "Dũng", "Em"]         |
| 4    | 3               | Em           | ["An", "Chi", "Dũng", "Em"]         |

Vì sao Chi bị bỏ qua: sau khi xóa Bình ở chỉ số 1, Chi dồn từ chỉ số 2 xuống chỉ số 1, còn vòng lặp tiến tới chỉ số 2 nên xét Dũng, Chi không bao giờ được xét

## 4. Danh sách có tên trùng

`["An", "An", "Bình", "An"]`, vắng An: mã hiện tại cho `["Bình", "An"]`, vẫn còn An

Lượt đầu xóa An ở chỉ số 0, An thứ hai dồn xuống chỉ số 0 nên bị bỏ qua; lượt sau gặp An ở chỉ số 2 thì `remove` xóa lần khớp đầu tiên chứ không phải phần tử đang xét

## 5. remove_absent sau khi sửa; kiểm chứng sửa tại chỗ; Big-O

```python
kept = []
for name in drivers:
    if name not in absent:
        kept.append(name)
drivers[:] = kept
```

Duyệt `drivers` chứ không sửa nó trong lúc duyệt, cuối cùng `drivers[:] = kept` thay nội dung của chính list truyền vào

Kiểm chứng: `id(drivers)` trước và sau khi gọi giống nhau, `same is drivers` cho `True`

Big-O: O(n·m) với n là số tài xế, m là số tên trong `absent` (do `name not in absent` duyệt list), nếu `absent` là set thì còn O(n)

## 6. Bộ dữ liệu thử

| Dữ liệu                                                                 | Kết quả mong đợi     | Sau khi sửa          |
| ----------------------------------------------------------------------- | -------------------- | -------------------- |
| drivers = ["An", "Bình", "Chi", "Dũng", "Em"], absent = ["Bình", "Chi"] | ["An", "Dũng", "Em"] | ["An", "Dũng", "Em"] |
| drivers = ["An", "An", "Bình", "An"], absent = ["An"]                   | ["Bình"]             | ["Bình"]             |
| drivers = ["An", "Bình"], absent = []                                   | ["An", "Bình"]       | ["An", "Bình"]       |
| drivers = ["An", "Bình"], absent = ["An", "Bình"]                       | []                   | []                   |
