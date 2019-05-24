## INDEXING ASC , DESC và NULLS FIRST/LAST

Cơ sở dữ liệu có thể đọc các chỉ mục theo _**"cả hai hướng"**_. Điều đó có nghĩa là khi CSDL đánh index cho 1 trường theo thứ tự tang dần, thì trong mệnh đề **Order By** nếu khai báo trường đó theo thự tự giảm dần thì CSDL vẫn thực hiện truy vấn mà không tốn chi phí sắp xếp lại. Mặc dù, **ASC** và **DESC** trong mệnh đề **Order By** có thể làm cho việc thực thi theo đường ống không thể thực hiện, tuy nhiên hầu hết các cơ sở dữ liệu cung cấp một cách đơn giản để thay đổi thứ tự chỉ mục để chỉ mục có thể được sử dụng cho mệnh đề **order by** theo đường ống.

Ví dụ sau sử dụng một chỉ mục theo thứ tự ngược. Nó cung cấp doanh số kể từ ngày hôm qua được sắp xếp theo điều kiện giảm dần theo trường **DATE** và giảm dần theo trường **PRODUCT_ID**.

![query1](https://user-images.githubusercontent.com/24623796/57984431-f4559800-7a85-11e9-93a8-4a0abf99825f.png)

Sử dụng execution plan đưa ra chi phí của câu truy vấn khi sử dụng index. 

![execution1](https://user-images.githubusercontent.com/24623796/57984418-d5570600-7a85-11e9-99da-490181f27bbf.png)

Trong trường hợp này, cơ sở dữ liệu sử dụng _**"cây chỉ mục"**_ để tìm mục phù hợp cuối cùng. Từ đó trở đi, nó đi theo chuỗi nút lá hướng lên trên, như Hình 6.2. Vì vậy, đây là lý do tại sao cơ sở dữ liệu sử dụng _**"danh sách liên kết đôi"**_ để xây dựng chuỗi nút lá.
Tất nhiên, điều quan trọng là phạm vi chỉ mục được quét theo thứ tự ngược lại chính xác khi cần cho mệnh đề order by.

     Quan trọng: "Cơ sở dữ liệu có thể đọc index theo 2 hướng".

![6 2](https://user-images.githubusercontent.com/24623796/57984395-a345a400-7a85-11e9-8338-cef4bc8bae25.png)

Ví dụ sau không đáp ứng điều kiện tiên quyết này vì nó mixed các bộ sửa đổi **ASC** và **DESC** trong mệnh đề order by.

![query2](https://user-images.githubusercontent.com/24623796/57984466-38489d00-7a86-11e9-9fef-a39eb99199b4.png)

Câu truy vấn trên sẽ lấy ra doanh thu của ngày hôm qua và được sắp xếp giảm dần theo product_id, sau đó mới đến ngày hôm nay và cũng được sắp xếp giảm dần theo product_id. Tuy nhiên để lấy được doanh thu được sắp xếp theo yêu cầu, database sẽ phải _**“nhảy”**_ trong quá trình quét chỉ mục (hình bên dưới). 

![6 3](https://user-images.githubusercontent.com/24623796/57984507-9bd2ca80-7a86-11e9-8c88-9cbab9b21296.png)

Hình vẽ trên thể hiện rằng, sau khi sắp xếp doanh thu của ngày hôm trước (‘**yesterday**’) giảm dần theo **PRODUCT_ID** thì sẽ liên kết với danh thu của ngày hôm nay (today) giảm dần theo **PRODUCT_ID**. Tuy nhiên chỉ mục index không có liên kết tử sản phẩm có **PRODUCT_ID** nhỏ nhất bán ngày hôm qua tới sản phẩm có **PRODUCT_ID** lớn nhất bán ngày hôm nay, do đó không thể sử dụng index trong trường hợp này. 

Đối với trường hợp như vậy, cơ sở dữ liệu đưa ra một phương pháp đơn giản để chỉnh sửa thứ tự index đối với thứ tự trong **Order By**, cụ thể là ta sẽ sử dụng **ASC** và **DESC** trong phần khai báo chỉ mục: 

![query3](https://user-images.githubusercontent.com/24623796/57984522-c755b500-7a86-11e9-9999-8391051aa562.png)

     Chú ý: "Đối với MySql, cơ sở dữ liệu sẽ bỏ qua ASC và DESC đối với việc định nghĩa chỉ mục ".

Bây giờ thứ tự chỉ mục tương ứng với thứ tự cần sắp xếp trong mệnh đề **Order By** vì vậy cơ sở dữ liệu có thể bỏ qua hoạt động sắp xếp: 

![execution3](https://user-images.githubusercontent.com/24623796/57984550-10a60480-7a87-11e9-9aeb-7489b12d9691.png)

Hình 6.4 thể hiện một cấu trúc index mới, có thay đổi sự sắp xếp của cột thứ 2 (**product_id**) khi thực hiện câu lệnh khai báo chỉ mục trên: 

![6 4](https://user-images.githubusercontent.com/24623796/57984567-3af7c200-7a87-11e9-9b2e-d88eb1d478cf.png)


### Quan trọng: "Khi sử dụng hỗn hợp ASC và DESC trong mệnh đề order by bạn phải tạo các chỉ mục tương tự như vậy để có thể thử dụng (pipelined) order by." 

Việc **ASC/DESC** cho chỉ mục chỉ cần thiết cho việc phân loại các cột riêng lẻ trong các hướng ngược nhau. Không cần thiết phải đảo ngược thứ tự của tất cả các cột vì cơ sở dữ liệu vẫ có thể đọc các chỉ mục theo thứ tự dảm dần nếu cần thiết. Các chỉ mục thứ cấp trên bảng được tổ chức theo chỉ mục (**Index orgnized table**) là ngoại lệ duy nhất. Các chỉ mục thứ cấp ngầm bổ sung khóa, thuộc tính được gom cụm vào chỉ mục mà không cung cấp khả năng chỉ ra thứ tự sắp xếp. Nếu bạn cần săp xếp khóa gom cụm theo thứ tự dảm dần, bạn buộc phải sắp xếp tất cả các cột theo thứ tự dảm dần. Sau đó cơ sở dữ liệu mới có thể đọc chỉ mục theo chiều ngược lại để có được thứ tự mong muốn. 

Bên cạnh **ASC** và **DESC**, SQL chuẩn còn định nghĩa hai sửa đổi ít được sử dụng trong mệnh đề order by: **NULLS FIRST** và **NULLS LAST**. Việc điều khiển rành mạnh hơn với sắp xếp có **NULL** mới được giới thiệu như một tùy chọn mở rộng trong **SQL 2003**. Do đó, tính năng hỗ trợ là không phổ biến trong các hệ quản trị cơ sở dữ liệu. Điều này rất đáng lo ngại vì không có tiêu chuẩn xác định rõ ràng thứ tự sắp xếp của **NULL**. Nó chỉ cho biết là tất cả các **NULL** phải xuất hiện cùng nhau sau khi sắp xếp. Tuy nhiên không chỉ rõ là chúng nên xuất hiện trước hay sau các dòng dữ liệu khác trả về. Một cách nghiêm túc, bạn thực sự cần phải chỉ định rõ cách sắp xếp **NULL** cho tất cả các cột có thể **NULL** trong mệnh đề **order by** để có thứ tự trả về xác định rõ ràng. Tuy nhiên thực tế là phần tùy trọn mở rộng không được thực hiện trong **SQL Server 2012** hay trong **MySQL 5.6**. Ngược lại **Oracle** lại hỗ trợ việc sắp xếp **NULL** ngay cả khi chưa có tiêu chuẩn đưa ra, nhưng nó vẫn chưa chấp nhận điều đó trong bảng phát hành 11g (hình 6.5). Do đó cơ sở dữ liệu của **Oracle** không thể thực hiện một pipline (đường ống) order by khi sắp xếp với **NULLS FIRST**. Chỉ có **PostgreSQL** (kể từ phiên bản 8.3) là hỗ trợ công cụ tùy chỉnh **NULLS** trong cả hai lệnh: **order by** và **định nghĩa chỉ mục**. 

### Tóm tắt tính năng được cung cấp bởi các hệ quản trị cơ sở dữ liệu:

![Picture4](https://user-images.githubusercontent.com/24623796/57984587-75615f00-7a87-11e9-93ab-6a85380e3c4b.png)
