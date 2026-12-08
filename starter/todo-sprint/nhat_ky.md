# Nhật ký giao việc: màn hình việc theo trạng thái

Mỗi lượt gửi yêu cầu cho agent (phần A, B, C) ghi một dòng; cột Lượt đánh số 1, 2, 3... theo thứ tự gửi. Phần D tự làm: ghi một dòng, cột Lượt ghi `-`, cột Chế độ ghi `Không dùng agent`.

| Lượt | Phần | Commit trước khi giao | Chế độ | Tệp agent đổi | Kết quả npm test | Quyết định | Lý do và bằng chứng |
|---|---|---|---|---|---|---|---|
| 1 | A | `10657ab` | AI-2 | Chưa đổi (mới lên kế hoạch) | Chưa chạy | Chờ duyệt kế hoạch | Đã lập kế hoạch triển khai `filterByStatus(tasks, status)` trong `src/filters.js`. |
| 2 | A | `10657ab` | AI-2 | `src/filters.js` | 7/14 đạt (3/3 test phần A đạt; 7 test phần B, C, D chưa làm) | Chấp nhận | Đã cài đặt `filterByStatus(tasks, status)` theo kế hoạch; `node --test test/status.test.js` đạt 3/3 và kiểm tra các trường hợp biên (`' Done '`, `'ACTIVE'`, `undefined`, `null`, số, `done: 'false'`, `done: 1`, thiếu `done`, trả mảng mới) đều đạt. |
| 3 | B | `10657ab` | AI-2 | Chưa đổi (mới lên kế hoạch) | Chưa chạy | Chờ duyệt kế hoạch | Đã phân tích và lập kế hoạch triển khai `countOverdueByAssignee(tasks, now)` trong `src/report.js`. |
| 4 | B | `10657ab` | AI-2 | `src/report.js` | 9/14 đạt (2/2 test phần B đạt; 5 test phần C, D chưa làm) | Chấp nhận | Đã cài đặt `countOverdueByAssignee(tasks, now)` dùng `todayLocal(now)` từ `./filters`; `node --test test/report.test.js` đạt 2/2 và kiểm tra các trường hợp biên (`now` không hợp lệ, `due` rỗng/null/thiếu/`today`, `done: 'false'`/1, `assignee` thừa khoảng trắng/toàn dấu cách, `{}` khi rỗng, giữ nguyên `tasks`) đều đạt. |
| 5 | C | `10657ab` | AI-2 | `src/tasks.js` | 12/14 đạt (3/3 test phần C đạt; 2 test phần D chưa làm) | Chấp nhận | Đã cài đặt `renameTask(list, id, newTitle)` trong `src/tasks.js`; `node --test test/rename.test.js` đạt 3/3 và kiểm tra các trường hợp biên (`'   '`, `null`/`undefined`/số, trim hai đầu, đúng 60 ký tự, >60 ký tự, `id` không tồn tại, giữ nguyên `tasks` gốc) đều đạt. |



## Yêu cầu đã gửi

Chép nguyên văn từng yêu cầu đã gửi cho agent, mỗi lượt một mục `### Lượt n`.

### Lượt 1
```text
Bối cảnh
Sáng thứ Hai nào nhóm chị Linh cũng họp sprint quanh màn hình Todo. Tuần này chị Linh cần ba thứ: lọc việc theo trạng thái, báo cáo mỗi người đang có bao nhiêu việc quá hạn, và nút đổi tên việc. Dữ liệu của nhóm không sạch: có việc chưa có hạn, có việc chưa giao cho ai, tên người gõ thừa khoảng trắng, và các việc nhập từ biểu mẫu cũ lưu trạng thái xong là chuỗi 'false'. Tuần trước có người đổi tên việc thành toàn dấu cách, cả nhóm không biết đó là việc gì.

Nhóm đã viết sẵn test cho cả bốn phần; mã của bốn hàm mới mới có chữ ký.
Quy ước chung của cả bốn phần. Một việc đã xong khi và chỉ khi done === true; mọi giá trị khác (false, không có trường done, chuỗi 'false', số 1) là chưa xong. Không hàm nào được đổi danh sách hay việc truyền vào.

yêu cầu: Triển khai từng phần chức năng bổ sung 
trước hết, lên kế hoạch cho triển khai 
Lọc việc theo trạng thái
Mức AI: AI-2. Tệp được sửa: src/filters.js.
Hàm filterByStatus(tasks, status) trả các việc theo status: 'all' là mọi việc, 'active' là việc chưa xong, 'done' là việc đã xong.
status bỏ khoảng trắng hai đầu, không phân biệt chữ hoa chữ thường (' Done ' như 'done'). Giá trị khác ba giá trị trên, kể cả không truyền, null, số, thì lấy mọi việc, không báo lỗi.
Luôn trả một mảng mới, giữ thứ tự của danh sách.
```

### Lượt 2
```text
 Triển khai kế hoạch triển khai bổ sung chức năng
 từ bối cảnh và yêu cầu triển khai trước đó
 "Sáng thứ Hai nào nhóm chị Linh cũng họp sprint quanh màn hình Todo. Tuần này chị Linh cần ba thứ: lọc việc theo trạng thái, báo cáo mỗi người đang có bao nhiêu việc quá hạn, và nút đổi tên việc. Dữ liệu của nhóm không sạch: có việc chưa có hạn, có việc chưa giao cho ai, tên người gõ thừa khoảng trắng, và các việc nhập từ biểu mẫu cũ lưu trạng thái xong là chuỗi 'false'. Tuần trước có người đổi tên việc thành toàn dấu cách, cả nhóm không biết đó là việc gì.

Nhóm đã viết sẵn test cho cả bốn phần; mã của bốn hàm mới mới có chữ ký.
Quy ước chung của cả bốn phần. Một việc đã xong khi và chỉ khi done === true; mọi giá trị khác (false, không có trường done, chuỗi 'false', số 1) là chưa xong. Không hàm nào được đổi danh sách hay việc truyền vào.

yêu cầu: Triển khai từng phần chức năng bổ sung 
trước hết, lên kế hoạch cho triển khai 
Lọc việc theo trạng thái
Mức AI: AI-2. Tệp được sửa: src/filters.js.
Hàm filterByStatus(tasks, status) trả các việc theo status: 'all' là mọi việc, 'active' là việc chưa xong, 'done' là việc đã xong.
status bỏ khoảng trắng hai đầu, không phân biệt chữ hoa chữ thường (' Done ' như 'done'). Giá trị khác ba giá trị trên, kể cả không truyền, null, số, thì lấy mọi việc, không báo lỗi.
Luôn trả một mảng mới, giữ thứ tự của danh sách.
"
```

### Lượt 3
```text
tiếp tục vẫn bối cảnh sau khi đã triển khai chức năng Lọc việc theo trạng thái, phân tích và lập plan triển khai chức năng
Phần B. Việc quá hạn theo người phụ trách
Mức AI: AI-2. Tệp được sửa: src/report.js.
Hàm countOverdueByAssignee(tasks, now) trả một đối tượng: khóa là tên người phụ trách, giá trị là số việc quá hạn của người đó tại thời điểm now. Chỉ có người có ít nhất 1 việc quá hạn; không ai thì trả {}.
Việc quá hạn là việc chưa xong và có hạn (due, dạng YYYY-MM-DD) trước ngày của now theo giờ máy. Việc có hạn đúng ngày hôm nay chưa quá hạn. Hạn trống (null, chuỗi rỗng, không có trường due) không tính.
Tên người bỏ khoảng trắng hai đầu; trống hoặc không có (null, chuỗi rỗng, không có trường assignee) thì ghi là 'Chưa giao'.
Dùng đúng thời điểm now được truyền vào, cho kết quả đúng ở mọi múi giờ của máy. now không phải một ngày giờ hợp lệ thì ném lỗi Error với thông báo Thời điểm không hợp lệ
```

### Lượt 4
```text
Phân tích bối cảnh và lên kế hoạch triển khai 
Chức năng Đổi tên việc có kiểm tra dữ liệu nhập
Mức AI: AI-2. Tệp được sửa: src/tasks.js.
Hàm renameTask(list, id, newTitle) trả danh sách mới, trong đó việc có mã id mang tiêu đề mới đã bỏ khoảng trắng hai đầu; các trường khác của việc đó và các việc khác giữ nguyên.
Ném lỗi Error với đúng thông báo, danh sách gốc vẫn không đổi:
Khi	Thông báo
newTitle không phải chuỗi, hoặc rỗng sau khi bỏ khoảng trắng hai đầu	Tiêu đề phải là chuỗi khác rỗng
Dài hơn 60 ký tự sau khi bỏ khoảng trắng hai đầu	Tiêu đề tối đa 60 ký tự
Không có việc mã id	Không có việc T9 (chữ Không có việc, một khoảng trắng, rồi mã)
