       Sau khi thực hiện một top-N truy vấn để nhận trang đầu tiên một cách hiệu quả, bạn thường sẽ cần một câu truy vấn khác để lấy các trang tiếp theo. Thách thức ở đây là CSDL phải bỏ qua các hàng từ các trang trước đó. Có hai phương pháp khác nhau để vượt qua thách thức này: thứ nhất là dùng offset​, bằng cách đánh số các dòng từ đầu và sử dụng một bộ lọc cho số dòng để loại bỏ các hàng trước khi gửi yêu cầu lấy một trang. Cách thứ hai, mà tôi gọi là phương pháp seek,​ tìm kiếm đầu vào (entry) cuối cùng của trang trước và chỉ lấy các dòng sau đó.
       Các ví dụ sau cho thấy sự sử dụng rộng rãi của phương pháp dùng offset. Lợi thế chính của nó là dễ xử lý - đặc biệt với các CSDL mà có từ khóa dành riêng cho nó (offset).​ Từ khóa này đã được đưa vào chuẩn SQL như là một phần của tiện ích fetch​​ first​.

MYSQL
MySQL và PostgreSQL cung cấp biểu thức offset cho​ việc loại bỏ các hàng cụ thể khi bắt đầu câu truy vấn top-N. Mệnh đề limit​ được áp dụng sau đó.


CSDL​​ ORACLE
CSDL Oracle cung cấp cột giả ROWNUM mà số hàng trong kết quả được đặt tự động. Tuy nhiên, không thể áp dụng bộ lọc lớn hơn hoặc bằng (>=) trên cột giả này. Để sử dụng cột giả này, trước hết bạn cần phải "meterialize" số hàng bằng cách đổi tên cột bằng một bí danh.

POSTGRESQL
	Tiện ích fetch ​first cũng​	 định nghĩa một mệnh đề offset ​... ​	​rows​.​​Tuy​ ​nhiên​	 PostgreSQL chỉ dùng offset mà không​	 có từ khóa rows​.​ Cú​​ pháp limit/offset​ sử	 dụng trong ví dụ MySQL dùng được trong PostgreSQL.


SQL​​SERVER
SQL Server không có tiện ích “offset” cho top dữ​ liệu mà sử dụng tiện ích fetch ​first​ với​ SQL Server 2012 (“Denali”). Mệnh đề offset​ là bắt buộc mặc dù trong định nghĩa chuẩn nó là tùy chọn.



	Bên cạnh sự đơn giản, một lợi thế khác của phương pháp này là bạn chỉ cần bỏ qua số hàng không cần để lấy một trang tùy ý. Tuy nhiên, CSDL phải đếm tất cả các hàng từ đầu cho đến khi tới trang được yêu cầu. Hình 7.2 cho thấy phạm vi chỉ mục được quét trở nên lớn hơn khi nạp nhiều trang ​​hơn.


	Phương pháp offset này có hai nhược điểm: (1) các trang trôi dạt khi chèn thêm sales mới​ bởi vì việc đánh số luôn luôn được thực hiện lại từ đầu; (2) thời gian đáp ứng tăng khi duyệt ngược lại.
	Phương ​​pháp​ seek​ tránh được cả hai vấn đề vì nó sử dụng các giá trị của trang trước như một mốc phân cách. Điều đó có nghĩa là nó tìm kiếm các giá trị phải nằm sau mục cuối cùng từ trang trước đó. Điều này có thể được thể hiện bằng một mệnh đề where đơn​ giản. Nói theo cách khác: ​​phương​ pháp​ seek chỉ​ đơn giản là không chọn các giá trị đã được hiển thị.
	Ví dụ tiếp theo giới thiệu phương thức seek.​ Để thuận tiện cho việc diễn giải, chúng ta sẽ bắt đầu với giả định rằng chỉ có một lần bán mỗi ngày. Điều này làm cho SALE_DATE là khóa duy nhất. Để chọn các lần bán sau một ngày cụ thể bạn phải sử dụng một điều kiện ít hơn (<) do thứ tự sắp xếp giảm dần của thời gian. Đối với thứ tự tăng dần, bạn sẽ phải sử dụng điều kiện lớn hơn (>). Mệnh đề fetch ​​first​ chỉ được sử dụng để giới hạn kết quả đến mười hàng.

	Thay vì dùng số hàng, bạn sử dụng giá trị cuối cùng của trang trước để xác định giới hạn dưới. 
	Điều này có một lợi ích rất lớn về mặt hiệu suất vì CSDL có thể sử dụng điều kiện SALE_DATE < ?​  để truy cập index. Điều đó có nghĩa là CSDL thực sự có thể bỏ qua các hàng từ trang trước đó. Trên hết, bạn luôn luôn nhật được dữ liệu trả về theo một trật tự nhất quán, ổn định ngay cả khi có các hàng mới chèn vào.
	Tuy nhiên, phương pháp này không dùng được nếu có nhiều hơn một lần bán hàng được thực hiện mỗi ngày - như thể hiện trong hình 7.2 - vì sử dụng ngày cuối cùng từ trang đầu tiên ("Yesterday") sẽ bỏ qua tất cả các kết quả từ ngày hôm qua - không chỉ là bỏ qua những bản ghi đã được hiển thị trên trang đầu tiên. 
	Nếu không có mệnh đề order​​ by xác định một thứ tự nhất định,​ theo định nghĩa CSDL không trả về thứ tự các dòng cũng theo một thứ tự nhất định. Lý do duy nhất bạn thường nhận được một dãy các hàng thống nhất theo thứ tự khi thực hiện truy vấn là do CSDL thường thực hiện truy vấn theo cách tương tự nhau. Tuy nhiên, CSDL trên thực tế có thể xáo trộn các hàng có cùng SALE_DATE và vẫn thực hiện theo mệnh đề order ​​by​.​​ Trong​​ các bản phát hành gần đây của CSDL bạn có thể nhận được kết quả theo một thứ tự khác nhau mỗi khi bạn chạy câu truy vấn, không phải vì CSDL xáo trộn kết quả một cách cố ý mà vì CSDL có thể truy vấn một cách song song. Điều đó có nghĩa là với cùng một kế hoạch thực thi có thể cho ra một kết quả là một dãy hàng khác nhau vì các luồng thực thi kết thúc theo thứ tự không xác định.

IMPORTANT
        Việc đánh số trang cần xác định một thứ tự nào đó.

	Ngay cả khi các hàm đặc tả chỉ yêu cầu sắp xếp "theo ngày, mới nhất đầu tiên", chúng ta phải đảm bảo rằng mệnh đề order ​by​ sinh​ ra một trình tự hàng xác định. Với mục đích này, chúng ta có thể cần mở rộng mệnh đề order ​by với​ các cột tùy ý chỉ để đảm bảo rằng chúng ta có thể nhận được kết quả thống nhất theo một thứ tự nhất định. Nếu chỉ mục được sử dụng cho đường ống lệnh order​​ by​ có thêm các cột khác, đó là một khởi đầu tốt để thêm chúng vào mệnh đề order ​by​ để​ chúng ta có thể tiếp tục sử dụng chỉ mục này cho các đường ống lệnh order ​by. Nếu điều này vẫn không mang lại một thứ tự sắp xếp xác định, chỉ cần thêm bất kỳ (các) cột unique (duy nhất) và mở rộng chỉ mục cho phù hợp.
	Trong ví dụ sau, chúng ta mở rộng mệnh đề order ​​by bằng chỉ mục cho​ khóa ​chính​	SALE_ID​ để có được dữ liệu trả về theo thứ tự nhất quán. Hơn nữa ​ chúng ta phải áp dụng logic "comes after" cho cả hai cột với nhau để có được​ kết quả như ý:


	Mệnh đề where​ sử dụng cú pháp "row values" ít được biết đến (xem "SQL Row Values"). Nó kết hợp nhiều giá trị vào một đơn vị logic áp dụng cho các toán tử so sánh thông thường. Như với giá trị vô hướng, điều kiện “<=” tương ứng với "comes after" khi phân loại​ theo thứ tự giảm dần. Điều đó có nghĩa là truy vấn chỉ xem xét doanh​​ thu​ đến sau một cặp SALE_DATE,​​ SALE_ID​.
	Mặc dù cú pháp các giá trị dòng (row values) là một phần của tiêu chuẩn SQL, chỉ có một ​vài CSDL hỗ trợ nó. SQL Server 2012 ("Denali") không hỗ trợ các giá trị dòng. Về nguyên tắc CSDL Oracle hỗ trợ các giá trị dòng, nhưng​ không thể áp dụng các toán tử điều khiển trên chúng (ORA-01796). MySQL đánh giá các biểu thức giá trị dòng một cách chính xác nhưng không thể sử dụng chúng làm vị từ truy cập trong quá trình truy cập chỉ mục. Tuy nhiên, PostgreSQL hỗ trợ cú pháp giá trị dòng và sử dụng chúng để truy cập vào chỉ mục nếu có một chỉ mục tương ứng có sẵn.
	Tuy nhiên, có thể sử dụng một phương pháp khác gần giống phương pháp seek với​ các CSDL không hỗ trợ đúng các giá trị dòng - mặc dù phương pháp này hay và hiệu quả như các giá trị dòng trong PostgreSQL. Với phương pháp này, chúng ta phải sử dụng các so sánh "thông thường" để sử dụng logic được áp dụng như trong ví dụ của Oracle:


	Mệnh đề where bao gồm hai phần. Phần đầu tiên chỉ sử dụng SALE_DATE và sử dụng điều kiện dưới (<=) - nó sẽ chọn nhiều hàng hơn nếu cần. Phần này của mệnh đề where​ là đủ đơn giản để tất cả các CSDL có thể sử dụng nó để truy cập vào chỉ mục. Phần thứ hai của mệnh đề where​ là loại bỏ các hàng thừa đã được hiển thị trên trang trước. Mục có tiêu đề "Indexing Equivalent Logic" phía dưới giải thích lý do tại sao mệnh đề where được dùng theo cách này. Kế hoạch thực thi cho thấy rằng CSDL sử dụng phần đầu tiên của mệnh đề where để truy cập.

	Việc tìm và duyệt trên các nút lá (access pridicate) sử dụng SALE_DATE cho phép CSDL bỏ qua những ngày đã được hiển thị đầy đủ trên các trang trước đó. Phần thứ hai của mệnh đề where là filter pridicate. Điều đó có nghĩa là CSDL kiểm tra một vài mục dòng trang trước đó, nhưng sẽ bỏ chúng ngay lập tức.

        Hình 7.3 cho thấy đường dẫn truy cập tương ứng
	Hình 7.4 so sánh hiệu năng của phương pháp offset​​ và​ ​seek​. Các thông số của phép đo không cho thấy sự khác biệt từ phía bên trái của biểu đồ, tuy nhiên có sự khác biệt rõ ràng có thể nhìn thấy được từ khoảng 20 trang trở đi.


        Hình 7.4 khả năng mở rộng khi tìm nạp các trang kế tiếp

	Tuy nhiên, phương pháp seek cũng có những hạn chế, sự khó khăn trong việc sử dụng nó là một trong những vấn đề quan trọng nhất. Bạn không chỉ phải xác định mệnh đề where​ một cách cẩn thận - bạn cũng không thể lấy các trang một cách tùy ý. Hơn nữa bạn cần phải đảo ngược tất cả các phép so sánh và sắp xếp để thay đổi hướng duyệt qua. Nói một cách chính xác, hai phương thức bỏ qua các trang (skipping pages) ​và ​​duyệt ​là ​không cần thiết khi sử dụng cơ chế cuộn vô tận cho giao diện người dùng.
   