
     Các truy vấn câu lệnh TOP-N là dạng truy vấn giới hạn số lượng các kết quả lấy về. Đây là dạng truy vấn thường được sử dụng khi người dùng muốn lấy về các kết quả tốt nhất theo một tiêu chí nào đó trong 1 tập kết quả. Để thực hiện câu lệnh có hiệu quả, việc xếp hạng bản ghi phải được hoàn thành bằng cách thực hiện order by theo phương pháp đường ống.
TIP

     Cách đơn giản nhất để chỉ trả về các hàng đầu tiên của truy vấn là tìm nạp các hàng được yêu cầu và sau đó đóng câu truy vấn. Thật không may, bộ tối ưu hóa không thể đoán trước rằng khi nào cần chuẩn bị kế hoạch thực thi. Để chọn kế hoạch thực thi tốt nhất, bộ tối ưu hóa phải biết ứng dụng liệu có tìm nạp tất cả các dòng trả về hay không. 
     Các chuẩn SQL loại trừ yêu cầu này trong một thời gian dài. Tiện ích fetch ​​first​ đã được giới thiệu trong SQL:2008 và hiện chỉ có trong IBM DB2, PostgreSQL và SQL Server 2012.
     Các ví dụ sau cho thấy việc sử dụng cú pháp top-N sẽ hủy bỏ việc thực thi sau khi tìm nạp đủ 10 hàng.

MySQL:
MySQL và PostgreSQL dùng từ khóa limit​ để giới hạn số bản ghi lấy về.


ORACLE ​​DATABASE:
Oracle cung cấp một cột giả tên là ROWNUM​ để đếm số bản ghi một cách tự động. Để dùng cột này, chúng ta sẽ đặt câu lệnh cần thực thi vào trong một câu lệnh lồng:


Postgre​​SQL
Gần đây Postgre câu lệnh fetch​​first ​từ phiên bản 8.4. Trước đó hệ quản trị này sử dụng limit ​giống MySQL.


SQL​​Server
SQL Server cung cấp từ khóa top ​để giới hạn số bản ghi lấy về.


     Bắt đầu từ bản phát hành 2012, SQL Server cũng hỗ trợ tiện ích mở rộng​ fetch​ first​. Những câu lệnh trên đều được hệ quản trị CSDL nhìn nhận như một câu lệnh top-N query.
IMPORTANT
CSDL chỉ có thể tối ứu hóa truy vấn cho một câu truy vấn trả về kết quả một phần nếu nó biết điều này ngay từ đầu.

     Nếu trình tối ưu hóa nhận thức được thực tế kết quả trả về chỉ cần mười bản ghi, nó sẽ ưu tiên sử dụng một đường ống lệnh order​​by​ nếu áp dụng:

      Kế hoạch thực thi câu truy vấn của Oracle cho thấy nó kết thúc với thao tác COUNT STOPKEY. Điều đó có nghĩa là CSDL đã nhận ra cú pháp của câu truy vấn top-N.

      Sử dụng đúng cú pháp chỉ là một phần bởi vì việc kết thúc thực thi câu truy vấn một cách hiệu quả còn yêu cầu sự thực thi của các thao tác nằm phía dưới trong một phương pháp đường ống lệnh. Có nghĩa là mệnh đề order​ by phải được bao phủ bởi một chỉ mục (covered by an index) - ví dụ chỉ mục SALE_DT_PR trên cột SALE_DATE và PRODUCT_ID trong ví dụ này. Bằng việc sử dụng chỉ mục, CSDL có thể tránh một hoạt động sắp xếp tường minh và do đó ngay lập tức có thể gửi các bản ghi đến cho ứng dụng thông qua việc đọc từ chỉ mục. Việc thực thi bị hủy bỏ sau khi lấy ra mười bản ghi ,vì vậy CSDL không đọc nhiều bản ghi hơn số bản ghi cần lấy.

IMPORTANT
        Truy vấn top-N sử dụng đường ống không cần đọc và sắp xếp toàn bộ kết quả.


	Nếu không có chỉ mục thích hợp trên bảng SALE_DATE cho lệnh order ​by,​ CSDL phải đọc và sắp xếp toàn bộ bảng. Bản ghi đầu tiên chỉ lấy được sau khi đọc hết bản ghi cuối cùng từ bảng.

	Kế hoạch thực thi câu truy vấn không có ​order by bằng đường ống chậm như việc hủy bỏ thực thi từ phía client (sau khi mà CSDL đã làm mọi công việc và trả về mọi kết quả, client lọc lấy kết quả mong muốn). Sử dụng cú pháp top-N vẫn là tốt hơn bởi vì CSDL không cần thực hiện đầy đủ kết quả mà chỉ trên mười bản ghi gần nhất. Điều này đòi hỏi ít bộ nhớ hơn đáng kể. Kế hoạch thực thi của Oracle cho thấy sự tối ưu hóa này với sự sửa đổi STOPKEY trên thao ​ ​tác ​​SORT​​ ORDER​​BY.
	Những ưu điểm của một câu đường ống lệnh truy vấn top-N bao gồm: không chỉ tăng hiệu suất ngay lập tức mà còn tăng cường khả năng mở rộng. Nếu không sử dụng phương pháp thực thi theo đường ống, thời gian phản hồi của truy vấn top-N sẽ tăng lên phụ thuộc vào kích thước bảng. Trong khi đó, thời gian phản hồi khi sử dụng một thực thi trên đường ống lệnh chỉ tăng lên phụ thuộc vào số lượng các bản ghi cần lấy. Nói cách khác, thời gian đáp ứng của một truy vấn top-N trên đường ống là luôn luôn là như nhau; điều này hầu như là độc lập với kích thước của bảng. Chỉ khi độ sâu của cây B-tree tăng thì truy vấn trở nên chậm hơn một chút.

	Hình 7.1 cho thấy khả năng mở rộng của cả hai biến thể (materialized và pipelined) đối với sự gia tăng của khối lượng dữ liệu. Dễ thấy sự tăng lên của thời gian phản hồi là tuyến tính đối với việc thực thi mà không có order by qua đường ống. Thời gian phản hồi cho việc thực thi trên đường ống lệnh vẫn không đổi.



	Mặc dù thời gian phản hồi của một truy vấn top-N không phụ thuộc vào kích thước bảng, nó vẫn tăng lên nếu số lượng bản ghi cần lấy tăng lên. Thời gian phản hồi do đó sẽ tăng gấp đôi khi chọn hai lần trên nhiều bản ghi. Điều này đặc biệt đáng kể đối với các truy vấn "phân trang", các truy vấn dạng này thường bắt đầu ở dòng đầu tiên của trang đầu tiên khi cần lấy dữ liệu cho một trang mới; chúng sẽ đọc các bản ghi đã được hiển thị trên trang trước và loại bỏ các bản ghi đó trước khi cuối cùng đưa ra kết quả cho trang thứ hai. Tuy nhiên, có một giải pháp cho vấn đề này mà chúng ta sẽ thấy trong phần tiếp theo.
