Cơ sở dữ liệu quan hệ (SQL Database) sử dụng hai thuật toán hoàn toàn khác nhau để thống kê dữ liệu (GROUP BY):
- Thuật toán đầu tiên, thuật toán băm, tổng hợp các bản ghi đầu vào trong một bảng băm tạm thời. Khi tất cả các bản ghi đầu vào được xử lý, bảng băm được trả về là kết quả.
- Thuật toán thứ hai, thuật toán sắp xếp/gom nhóm (sort/group), ban đầu dữ liệu đầu vào sẽ được sắp xếp theo khóa nhóm để có được dữ liệu liên tiếp theo khóa nhóm. Sau đó, cơ sở dữ liệu chỉ cần tổng hợp chúng.

Nhìn chung, cả hai thuật toán đều cần cụ thể hóa một trạng thái trung gian, vì vậy chúng không được thực hiện theo cách thức đường ống (pipeplined). Mặc dù vậy, thuật toán thứ hai (sort/group) có thể sử dụng một chỉ mục để tránh phải sắp xếp. Nhờ đó, nó có thể giúp GROUP BY theo kiểu pipelined.

    NOTE: MySQL 5.6 không sử dụng thuật toán băm. Dù vậy, việc tối ưu hóa thuật toán sort/group hoạt động nhự sau.

Xem xét câu truy vấn dưới đây, nó đưa ra doanh thu của ngày hôm qua được gom nhóm theo mã sản phẩm:

![1](https://user-images.githubusercontent.com/32707885/58025328-68537700-7b3e-11e9-8441-e7e22a67fa4c.png)

Khi đã có chỉ mục ở cột sale_date và product_id, thuật toán **sort/group** sẽ hợp lý hơn vì **INDEX RANGE SCAN** sẽ tự động trả về các bản ghi theo thứ tự yêu cầu. Nó có nghĩa là cơ sở dữ liệu không cần thực hiện công việc sắp xếp – GROUP BY được thực hiện theo kiểu pipelined.

![2](https://user-images.githubusercontent.com/32707885/58026197-1f042700-7b40-11e9-9b3f-c866574b05fa.png)

Kế hoạch thực hiện của cơ cở dữ liệu Oracle đánh dấu một quá trình **SORT GROUP BY** (theo kiểu pipelined) bằng mục lục **NOSORT**. Kế hoạch thực hiện của các cơ sở dữ liệu khác không đề cập tới bất kì quá trình sắp xếp nào cả.
GROUP BY theo kiểu pipelined cần những điều kiện tương tự như ODER BY theo kiểu pipelined, ngoại trừ không có tùy chọn **ASC** và **DESC**. Điều này có nghĩa là việc tạo ra một chỉ mục với tùy chọn **ASC/DESC** sẽ không ảnh hưởng tới việc thực thi GROUP BY. Điều tương tự cũng đúng cho **NULLS FIRST/LAST**. Mặc dù vậy, vẫn có các cơ sở dữ liệu không thể sử dụng chỉ mục **ASC/DESC** cho GROUP BY theo kiểu pipelined.

       WARNING: Với PostgreSQL, phải thêm một mệnh đề ORDER BY nhằm tạo chỉ mục theo kiểu NULLS LAST để GROUP BY theo kiểu pipelined mới được sử dụng. Cơ sở dữ liệu Oracle không thể đọc ngược thứ tự chỉ mục, vì vậy không thể thực thi GROUP BY theo kiểu pipelined mà theo sau bằng mệnh đề ORDER BY.

Giả sử muốn mở rộng câu truy vấn để lấy được tất cả các mua bán kể từ ngày hôm qua, điều này sẽ ngăn chặn GROUP BY theo kiểu pipelined vì INDEX RANGE SCAN không đưa ra các bản ghi được sắp xếp bởi khóa nhóm (so sánh với hình 6.1).

![3](https://user-images.githubusercontent.com/32707885/58026447-bcf7f180-7b40-11e9-8a31-43a0f21d8df1.png)

Thay vào đó, cơ sở dữ liệu Oracle sử dụng thuật toán băm. Lợi thế của thuật toán băm là nó chỉ cần lưu lại kết quả sau khi đã gộp, còn thuật toán sort/group phải lưu lại toàn bộ đầu vào. Nói cách khác, thuật toán băm tốn ít bộ nhớ hơn.
Giống như ORDER BY theo kiểu pipelined, thực thi nhanh không phải là điều quan trọng nhất trong việc thực hiện GROUP BY theo kiểu pipelined. Điều quan trọng hơn là cơ sở dữ liệu thực thi theo kiểu pipelined và trả về kết quả đầu tiên trước khi đọc song toàn bộ đầu vào. Đây là điều kiện bắt buộc cho các phương án tối ưu được giải thích trong các chương sau.

     THINK ABOUT IT: Bạn có nghĩ các hoạt động khác của cơ sở dữ liệu – bên cạnh sắp xếp và thống kê – có thể sử dụng chỉ mục để tránh phải sắp xếp?
