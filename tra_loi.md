# C2. Mở lại việc đã xong

## Giải thích từng dòng của hàm ban đầu

| Dòng | Giải thích |
| --- | --- |
| `function reopen(list, id) {` | Dòng này khai báo hàm nhận danh sách việc và mã việc cần mở lại, đúng với đầu vào của đề. |
| `const task = list.find(t => t.id === id);` | Dòng này tìm đúng việc theo mã và trả về chính đối tượng trong danh sách gốc nếu tìm thấy, hoặc `undefined` nếu mã vắng mặt. |
| `task.done = false;` | Dòng này mở lại được việc có mã khớp nhưng sửa trực tiếp đối tượng trong danh sách gốc, đồng thời gây `TypeError` nếu mã vắng mặt vì khi đó `task` là `undefined`. |
| `return list;` | Dòng này trả về chính mảng đầu vào khi việc được tìm thấy, sai yêu cầu trả về mảng mới. |
| `}` | Dòng này đóng thân hàm đúng cú pháp và không ảnh hưởng đến hai yêu cầu xử lý dữ liệu. |

## Cách sửa

`list.map(...)` tạo mảng mới, giữ nguyên số lượng và thứ tự các việc. Với việc có mã khớp, `{ ...task, done: false }` tạo đối tượng mới, sao chép các thuộc tính rồi đặt `done` thành `false`. Với các việc còn lại, hàm đưa đối tượng hiện có vào mảng mới và giữ nguyên dữ liệu của chúng.

- Với `T3`, kết quả có 8 việc và `done` của T3 là `false`, còn T3 trong danh sách gốc vẫn có `done` là `true`.
- Với `T9`, mọi việc đều đi qua nhánh `return task`, nên hàm trả về mảng mới có cùng nội dung và không báo lỗi.
