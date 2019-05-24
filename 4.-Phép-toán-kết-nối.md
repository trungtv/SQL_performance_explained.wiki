Phép kết nối biến đổi dữ liệu từ mô hình chuẩn hóa về định dạng không chuẩn hóa nhằm phù hợp với một mục đích sử lý cụ thể. Phép kết nối khá nhạy cảm với việc tìm kiếm trên bộ nhớ vì nó gộp các mảnh dữ liệu. Đánh chỉ mục là phương pháp tốt nhất để giảm thời gian trả về kết quả. Một phương pháp chỉ mục đúng còn phụ thuộc vào kiểu kết nối nào được dùng để truy vấn trong 3 thuật toán kết nối phổ biến.

Dù vậy, tất cả các thuật toán kết nối đều chỉ thực hiện trên hai bảng trong cùng một khoảng thời gian. Một câu truy vấn SQL với nhiều bảng (lớn hơn 2) sẽ yêu cầu nhiều bước: đầu tiên kết nối hai bảng tạo kết quả trung gian, sau đó kết nối kết quả đó với bảng tiếp theo và tiếp tục.

Cho dù kết thứ tự kết nối các bảng không ảnh hưởng tới kết quả cuối cùng, nó vẫn ảnh hưởng tới hiệu suất. Bộ tối ưu sẽ đánh giá tất cả các kết nối với thứ tự khác nhau và chọn ra thứ tự tốt nhất. Điều này có nghĩa chỉ tối ưu một truy vấn phức tạp đã là một bài toán hiệu suất. Nhiều bảng để kết nối, tức là nhiều phương pháp thực thi cần đánh giá, thuật toán này có độ phức tạp n! Dù vậy, sử dụng “bind parameters” có thể giải quyết vấn đề này.

> **QUAN TRỌNG**
Các truy vấn càng phức tạp thì việc dùng “bind parameters” càng trở nên quan trọng.
Không sử dụng “bind parameters” giống như việc biện dịch lại một chương trình nhiều lần.

> **SỬ DỤNG CƠ CHẾ ĐƯỜNG ỐNG (PIPELINE) CHO KẾT QUẢ TRUNG GIAN**
Mặc dù kết quả trung gian giải thích thuật toán rất tốt, nhưng không có nghĩa rằng cơ sở dữ liệu phải thực hiện nó một cách cụ thể. Cơ sở dữ liệu không cần lưu kết quả trung gian của lần kết nối đầu tiên trước khi kết nối với các bảng tiếp theo. Thay vào đó cơ sở dữ liệu sử dụng cơ chế đường ống để giảm bộ nhớ lưu trữ. Mỗi dòng từ kết quả trung gian được chuyển ngay đến bước kết nối tiếp theo – việc này tránh lưu trữ kết quả trung gian








# NESTED LOOP
Vòng lặp lồng nhau là thuật toán cơ bản nhất. Cơ chế của nó giống như việc sử dụng 2 câu truy vấn lồng nhau: câu truy vấn ngoài và câu truy vấn trong. Câu truy vấn ngoài lấy kết quả từ bảng một bảng và với mỗi dòng trong kết quả này câu truy vấn trong quét từng dòng trong bảng còn lại để lấy ra dòng tương ứng. 

Chúng ta có thể dùng “câu lệnh SELECT lồng nhau” (Nested selects) để cài đặt thuật toán truy vấn lồng. Tuy nhiên, đây là cách tiếp cận có nhiều vấn đề, vì độ trễ mạng xảy ra do độ trễ ổ đĩa – điều này khiến thời gian phản hồi tổng thể thậm trí còn tệ hơn. “Câu lênh SELECT lồng nhau” vẫn rất phổ biến vì nó dễ dàng cài đặt mà không cần hiểu rõ về nó. Nested Selects gặp một vấn đề gọi là “N+1 Selects Problem” hay nói một cách ngắn gọn “N+1 Problem”. Để diễn giải vấn đề này, ta có thể sử dụng công cụ ánh xạ đối tượng – quan hệ ORM (Object relational mapping).

Ví dụ dưới đây chỉ ra những vấn đề của phép kết nối “Nested selects” đã gây ra bằng các công cụ ORM khác nhau. Ví dụ tìm kiến những nhân viên có thêm bắt đầu bằng ‘WIN’ và lấy toàn bộ dữ liệu về SALES của những nhân viên này.

Những công cụ ORM không tạo ra câu truy vấn kết nối SQL – thay vào đó chúng truy vấn bảng SALES bằng các câu truy vấn SELECT lông nhau. Ảnh hưởng này được biết đến với tên “vấn đề N+1” vì nó thực thi tổng cộng N+1 câu SELECT nếu câu truy vấn ngoài trả về N dòng.

JAVA
	Ví dụ JPA sử dụng giao diện CriteriaBuilder:

![anh1](https://user-images.githubusercontent.com/32705148/58299479-738df780-7e09-11e9-9195-5205dcb5dce1.png)
 

Hibernate JPA 3.6.0 tạo ra N+1 câu truy vấn SELECT:
![anh2](https://user-images.githubusercontent.com/32705148/58299477-725cca80-7e09-11e9-9f3c-cb366db0b186.png)
PERL
	Ví dụ dưới đây mô tả Perl’s DBIx::Class framework:
![anh3](https://user-images.githubusercontent.com/32705148/58299475-725cca80-7e09-11e9-9b9a-9c4bd9884917.png)
	
	DBIx::Class 0.08192 tạo ra N+1 câu truy vấn SELECT:
![anh4](https://user-images.githubusercontent.com/32705148/58299472-6ffa7080-7e09-11e9-9c14-4899545ce249.png)

PHP
	Ví dụ mẫu về Doctrine sử dụng giao diện bộ tạo truy vấn:
![anh5](https://user-images.githubusercontent.com/32705148/58299471-6f61da00-7e09-11e9-9312-c6ebbaedbd40.png)

	Doctrine 2.0.5 tạo ra N+1  câu truy vấn SELECT:
![anh6](https://user-images.githubusercontent.com/32705148/58299470-6ec94380-7e09-11e9-89e8-e8cf7e006df7.png)

	BẬT CHẾ ĐỘ GHI NHẬT KÝ SQL
	Bật chế độ ghi nhật kí SQL trong suốt quá trình phát triển và kiểm soát các câu truy vấn SQL được sinh ra.
DBIx::Class
		export DBIC_TRACE=1 trên cửa sổ dòng lệnh
DOCTRINE
		Chỉ trên mức mã nguồn – đừng quên tắt chế độ ghi nhật kí SQL để tạo sản phẩm. Cấu hình cho bộ ghi nhật kí.
		$logger = new \Doctrine\DBAL\Logging\EchoSqlLogger; 
$config->setSQLLogger($logger);
HIBERNATE (NATIVE)
<property name="show_sql">true</property> trong App.config hoặc hibernate.cfg.xml
JPA
	Trong persistence.xml nhưng phụ thuộc vào nhà cung cấp JPA
	<property name="eclipselink.logging.level" value="FINE"/> 
<property name="hibernate.show_sql" value="TRUE"/> 
<property name="openjpa.Log" value="SQL=TRACE"/>
Hầu hết các ORM đề xuất một cách để bật chế độ ghi nhật kí SQL. Nó liên quen đến sự cố phát triển cài đặt trong sản phẩm.
Mặc dù cách tiếp cận “nested selects” là chưa thực sự chuẩn xác, nó vẫn giải thích phép kết nối “nested loop” khá tốt. Cơ sở dữ liệu thực thi phép kết nối chính xác như các công cụ ORM ở trên. Đánh chỉ mục cho một phép kết nối “nested loop” giống đánh chỉ mục cho câu truy vấn SELECT đã chỉ ra ở trên. Ở đây đánh chỉ mục dựa trên tính năng trên bảng EMPLOYEES và một chỉ mục kết nối cho bảng SALSE:

![anh7](https://user-images.githubusercontent.com/32705148/58299466-6d981680-7e09-11e9-83c9-a8838ecc762b.png)

Một phép kết nối SQL vẫn hiệu quả hơn cách tiếp cận “nested select” thậm chí nó tìm kiếm trên cùng một bộ chỉ mục vì nó tránh được rất nhiều giao tiếp trong mạng. Nó thậm trí vẫn nhanh hơn nếu tổng chi phí trao đổi dữ liệu lớn hơn vì sự trùng lặp của thuộc tính employee cho từng sale. Lý do là 2 chiều của hiệu năng: thời gian phản hồi và thông lượng; trong mạng máy tính chúng ta gọi chúng là độ chễ và băng thông. Băng thông chỉ có một ảnh hưởng nhỏ trong thời gian phản hồi nhưng độ chễ thì có ảnh hưởng to lớn. Điều này có nghĩa số lần truy suất cơ sở dữ liệu quan trọng hơn lượng dữ liệu cần truyền tải trong việc phản hồi.

> **MẸO**
Thực thi các phép kết nối trong cơ sở dữ liệu

Hầu hết các công cụ ORM đề suất cách để tạo phép kết nối SQL. Mô hình eager fetching được cấu hình ở mức thuộc tính trong kết nối thực thể. Ví dụ thuộc tính employees trong lớp Sales. Công cụ ORM sau đó sẽ luôn kết nối bẳng EMPLOYEES khi truy cập vào bảng SALES. Cấu hình eager fetching trong kết nối thực thể phù hợp nếu bạn luôn cần chi tiết employee cùng với dữ liệu sales.

Eager fetching không hiệu quả nếu bạn không cần những bản ghi con bất cứ khi nào bạn truy cập vào bản ghi cha. Với ví dụ ở trên, không cần thiết tải hết các bản ghi SALES khi lấy chi tiết về employees. Bạn có thể cần dữ liệu liên quan đến sales trong vài trường hợp khác – nhưng không phải thường xuyên. Một cấu hình tĩnh không phải là giải pháp.
Với việc tối ưu hiệu năng, bạn cần kiểm soát tất cả phép kết nối. Ví dụ dưới đây chỉ ra làm thế nào để có cách kiểm soát phép kết nối trong thời gian thực thi linh hoạt nhất.

JAVA

	Giao diện JPA CriteriaBuilder cung cấp phương thức Root <>.fetch() để kiểm soát kết nối. Nó cho phép chỉ định thời điểm và cách nối các đối tượng được tham chiếu đến truy vấn chính. Trong ví dụ này chúng tôi sử dụng một kết nối trái để tìm kiếm tất cả nhân viên thậm trí nếu một vài trong số họ không có dữ liệu sales.

	CHÚ Ý
	JPA và Hibernate trả về employees cho mỗi dòng sale
Nó có nghĩa rằng, một employee với 30 sales sẽ xuất hiện 30 lần. Mặc dù nó vẫn rất lộn xộn. Bạn có thể loại bỏ thủ công trùng lặp các bản sao ở quan hệ cha hoặc sử dụng hàm distinct() như trong ví dụ sau

![anh8](https://user-images.githubusercontent.com/32705148/58299463-6a9d2600-7e09-11e9-9304-e9ef47fff2fb.png)

Hibernate 3.6.0 tao ra câu lệnh SQL sau:
 
![anh9](https://user-images.githubusercontent.com/32705148/58299459-6a048f80-7e09-11e9-96fa-1d4489e53571.png)

# HASH JOIN

Thuật toán này nhằm khắc phục những điểm yếu của của phép kết nối lồng nhau, thay vì phải duyệt nhiều cây B-tree khi thực hiện câu truy vấn trong (inner query), hash join đưa các bản ghi của một bảng thuộc phép kết nối vào bảng băm theo trường được join, nhờ vậy việc duyệt mỗi hàng của bảng còn lại diễn ra rất nhanh. Cách tiếp cận trong việc tinh chỉnh hash join yêu cầu đánh chỉ mục hoàn toàn khác so với kết nối lồng nhau. Cũng có thể làm tăng hiệu năng của hash join bằng cách chọn ít cột hơn để băm– đây là một thách thức cho hầu hết các công cụ ORM

> **Chú ý:**
Việc đánh chỉ mục cho vị từ độc lập trong mệnh đề where giúp cải thiện hiệu năng của
thuật toán hash join

Quan sát ví dụ sau: Lấy ra doanh số bán hàng từ bảng sales trong 6 tháng gần nhất tương ứng với từng nhân viên
 
![anh10](https://user-images.githubusercontent.com/32705148/58299458-68d36280-7e09-11e9-9641-090593a92a03.png)

Trường sale_date là vị từ độc lập trong mệnh đề where – nghĩa là nó chỉ tham chiếu đến 1 bảng và không thuộc các vị từ kết nối

![anh11](https://user-images.githubusercontent.com/32705148/58299456-67a23580-7e09-11e9-9189-93392a109f1f.png)
 
Bước đầu tiên, quét toàn bộ bảng employees và đưa vào bảng băm. Bảng băm sử dụng vị từ nối như khóa. Tiếp theo, quét toàn bộ bảng sales và loại bỏ những bản ghi không thỏa mãn điều kiện SALE_DATE. Với những bản ghi còn lại trong bảng sales, database truy cập bảng băm lấy ra các bản ghi tương ứng trong bảng employees.

Mục đính duy nhất của bảng băm là hoạt động như một cấu trúc bộ nhớ tạm thời để tránh việc truy cập vào bảng EMPLOYEE nhiều lần (Vì việc truy cập vào ổ cứng lưu bảng tốn thời gian hơn). Vì tất cả các bản ghi được nạp vào bảng băm nên ta không cần đánh chỉ mục cho các bản ghi đó. Không có điều kiện nào được sử dụng trên bảng EMPLOYEE, câu truy vấn cũng không có bất kỳ vị từ độc lập nào trên bảng này

> **QUAN TRỌNG**
Việc đánh chỉ mục cho các vị từ kết nối không làm tăng hiệu năng của hash join

Điều này không có nghĩa là không thể đánh chỉ mục trong hash join. Các vị từ độc lập có thể được đánh chỉ mục. Có những 1 số các điều kiện được áp dụng trong suốt 1 trong 2 thao tác truy cập bảng.Trong ví dụ ở trên, đó là trường lọc sale_date
 
![anh12](https://user-images.githubusercontent.com/32705148/58299454-67099f00-7e09-11e9-8403-5a71918c386a.png)

Sau đây là kế hoạch thực thi sử dụng chỉ mục trên trường sale_date

![anh13](https://user-images.githubusercontent.com/32705148/58299452-67099f00-7e09-11e9-9c8f-a93e6d9e8ddd.png)

Việc đánh chỉ mục trong hash join là đối xứng, trái ngược với kết nối lồng nhau. Nghĩa là thứ tự kết nối không ảnh hưởng tới việc đánh chỉ mục. Chỉ mục SALES_DATE có thể được dùng để nạp bảng băm nếu thứ tự kết nối bị đảo ngược.

> **CHÚ Ý**
Đánh chỉ mục trong hash join không phụ thuộc vào thứ tự kết nối

Một cách tiếp cận khác để tối ưu hóa hiệu năng hash join là tối thiểu kịch thước bảng băm. Cách này hoạt động bởi hash join được tối ưu chỉ thỏa mãn nếu toàn bộ bảng băm được nạp vào trong bộ nhớ. Vì vậy, bộ tối ưu sẽ tự động sử dụng bảng có kích thước nhỏ hơn của phép kết nối để tiến hành băm. Trong kế hoạch thực thi ở trên, bảng EMPLOYEES cần 9MB và nó nhỏ hơn.
Có thể giảm kịch thước bảng băm bằng việc thay đổi câu truy vấn, ví dụ thêm một điều kiện vào mệnh đề where để database giảm số lượng các bản ghi cần nạp. Với ví dụ ở trên, có thể thêm một thuộc tính DEPARTMENT vào bảng sales. Điều này làm tăng hiệu năng của hash join ngay cả khi không đánh chỉ mục trên trường DEPARTMENT bởi vì database không cần lưu các nhân viên không có sales trong bảng băm.

Khi thu gọn kích thước bảng băm, điều quan trọng không phải số lượng các hàng mà là dung lượng bộ nhớ nó chiếm. Trong thực tế, cũng có thể giảm kích thước bảng băm bằng việc chọn ít cột hơn – chỉ những thuộc tính thực sự cần thiết.

![anh14](https://user-images.githubusercontent.com/32705148/58299451-66710880-7e09-11e9-80b6-a4c65bc417bc.png)
 
Phương pháp này hiếm khi có lỗi bởi việc loại bỏ sai 1 cột  có thể nhanh chóng đưa ra một thông báo lỗi. Tuy nhiên, có thể giảm đáng kể kích thước bảng băm, trong trường hợp này là từ 9MB xuống còn 234KB. Giảm 97%.

![anh15](https://user-images.githubusercontent.com/32705148/58299450-65d87200-7e09-11e9-8340-70018043888b.png)
 
> **CHÚ Ý**
Chọn ít cột hơn để cải thiện hiệu năng hash join

Mặc dù có vẻ như đơn giản khi loại bỏ một vài cột trong câu lệnh SQL. Nhưng đó là một thách thức lớn khi sử dụng công cụ ánh xạ quan hệ đối tượng (Object Relational Mapping - ORM). Vì khả năng xử lý dữ liệu trên từng phần của đối tượng rất hạn chế.

Ví dụ tiếp theo cho thấy một số khả năng.

JAVA
JPA định nghĩa FetchType.LAZY trong chú thích @Basic. Nó có thể áp dụng trên các lớp thuộc tính:

![anh16](https://user-images.githubusercontent.com/32705148/58299448-653fdb80-7e09-11e9-8710-ce4feb2a4ccf.png)
 
Chiến lược LAZY (lazily fetch): Trong lần lấy dữ liệu đầu tiên (ví dụ: nạp một thực
thể) chỉ một phần dữ liệu được nạp (một số thuộc tính của thực thể), phần dữ liệu còn
lại sẽ được nạp sau đó khi cần thiết bằng cách gọi phương thức tương ứng của đối
tượng (các thuộc tính còn lại của thực thể).

Hibernate 3.6 thực hiện nạp dữ liệu theo kiểu Lazy trong thời gian trình điều khiển
biên dịch. Trình điều khiển bổ xung code vào các lớp được biên dịch, các code này là
mặc định sẽ nạp dữ liệu theo kiểu Lazy. Phương pháp này là hoàn toàn trong suốt đối
với ứng dụng nhưng nó nảy sinh vấn đề “N+1 problems” (đã được định nghĩa ở phần
Nester Loops Join): mất một lệnh select cho mỗi bản ghi và thuộc tính. Sẽ vô cùng
nguy hiểm vì JPA không kiểm soát code lúc chạy nên nó không thể nạp thêm dữ liệu
bổ sung khi cần thiết (do Lazy chỉ nạp một phần).

Ngôn ngữ HQL (Hibernate’s native query language) có thể giải quyết được vấn đề này
với mệnh đề FETCH ALL PROPERTIES:
 
![anh17](https://user-images.githubusercontent.com/32705148/58299446-64a74500-7e09-11e9-99d2-54f2cceb140e.png)

Mệnh đề FETCH ALL PROPERTIES bắt buộc Hibernate nạp toàn bộ dữ liệu của
thực thể ngay cả khi sử dụng nhãn LAZY.

Một lựa chọn khác là chỉ tải duy nhất các cột đã chọn bằng cách sử dụng DTOs (data
transport objects) thay cho các thực thể. Phương pháp này có cách thức hoạt động như
nhau trong HQL và JPQL, bạn cần cài đặt một đối tượng trong câu truy vấn.

![anh18](https://user-images.githubusercontent.com/32705148/58299443-640eae80-7e09-11e9-8218-0faa38e51afe.png)
 
Câu truy vấn chọn những dữ liệu được yêu cầu và trả về một đối tượng SalesHeadDTO – một đối tượng Java, không phải thực thể.

PERL

Framework DBIx::Class được dùng để ánh xạ các hàng trong cơ sở dữ liệu quan hệ
thành đối tượng. Việc kế thừa từ lớp này không gây ra vấn đề aliasing (dữ liệu trong
bộ nhớ có thể được truy cập bởi các tên biểu tượng – symbolic name khác nhau gây
khó khăn trong việc phân tích và tối ưu chương trình). Lớp cookbook nằm trong
framework DBIx::Class hỗ trợ phương pháp này. Lược đồ sau đây định nghĩa lớp
Sales trên hai cấp độ:

![anh19](https://user-images.githubusercontent.com/32705148/58299442-63761800-7e09-11e9-8aed-c2a12e49f11d.png)

Lớp Sales được kế thừa từ SalesHead và thêm vào một thuộc tính bị thiếu. Bạn có thể sử dụng cả 2 lớp nếu cần.Chú ý: việc cài đặt trong lớp được kế thừa cũng là bắt buộc.

Có thể lấy thông tin toàn bộ nhân viên bảng Employee bằng cách chọn các cột như đoạn mã sau:

![anh20](https://user-images.githubusercontent.com/32705148/58299440-62dd8180-7e09-11e9-8b4a-abb125ff5fbd.png)
 
Không thể nạp chỉ những cột được chọn từ bảng gốc – SaleHead trong trường hợp này
DBIx::Class 0.008192 tạo ra mệnh đề SQL sau. Nó lấy tất các cột từ bảng SALES và
lấy các thuộc tính từ EMPLOYEES:

![anh21](https://user-images.githubusercontent.com/32705148/58299439-6244eb00-7e09-11e9-9306-bc45edca42d5.png)
 
PHP
Version 2 của framework Doctrine hỗ trợ việc chọn thuộc tính trong thời điểm
runtime. Tuy nhiên bạn cần phải chọn cột khóa chính một cách rõ ràng:

![anh22](https://user-images.githubusercontent.com/32705148/58299437-6244eb00-7e09-11e9-9a4c-fa6077adacfa.png)
 
Câu lệnh SQL được tạo ra chứa các cột yêu cầu cùng SUBSIDIARY_ID và
EMPLOYEE_ID từ bảng SALES.

![anh23](https://user-images.githubusercontent.com/32705148/58299435-61ac5480-7e09-11e9-981f-8f240a756dea.png)
 
Đối tượng trả về là tương thích với các đối tược đã được nạp đầy đủ, nhưng các cột còn thiếu vẫn chưa được khởi tạo. Việc truy cập chúng không đưa ra ngoại lệ

> **CẢNH BÁO**
MySQL không hỗ trợ hash join 
 
# SORT MERGE

Sort-merge join kết hợp 2 danh sách đã được sắp xếp, cả hai bảng cần được sắp xếp trước khi thực hiện kết nối.
Sort-merge join cần đánh chỉ mục giống như hash join, đó là: một chỉ mục cho vị từ độc lập để đọc tất cả các bản ghi thỏa mản điều kiện trong mệnh đề where. Việc đánh chỉ mục cho vị từ kết nối là không cần thiết. Mọi thứ đều trông giống với hash join. Tuy nhiên có một đặc điểm mà duy nhất sort-merge join sở hữu. Đó là tính đối xứng tuyệt đối (absolute symetric). Thứ tự kết nối không tạo ra bất kỳ khác biệt nào – thậm chí là hiệu năng. Tính chất này rất hữu ích với phép kết nối ngoài (outer join). Đối với các thuật toán khác việc thay đổi vị trí của phép kết nối ngoài, trái hay phải sẽ ảnh hưởng đến thứ tự kết nối. Sort-merge join thậm chí có thể thực hiện phép kết nối ngoài trái và kết nối ngoài phải tại cùng thời điểm – được gọi là kết nối ngoài đầy đủ (full outer join)

Mặc dù sort-merge join thực hiện khá tốt khi đầu vào đã được sắp xếp, tuy nhiên, nó hầu như không được sử dụng bởi chi phí sắp xếp cả 2 bảng trong phép kết nối là rất tốn kém. Nói cách khác, hash join chỉ cần tiền xử lý một bảng.

Sort-merge join thực sự mạnh mẽ khi đầu vào được sắp xếp. Điều này là có thể bằng việc khai thác thứ tự chỉ mục để tránh sử dụng thao tác sắp xếp. Chương 6, “Sắp xếp và gom nhóm”,  sẽ giải thích chi tiết về khái niệm này. Tuy nhiên, Hash join vượt trội trong trong nhiều trường hợp.



