Những truy vấn SQL với một mệnh đề **order by** không cần sắp xếp kết quả rõ ràng nếu index liên quan đã đưa ra những bản ghi đã được sắp xếp theo yêu cầu. Có nghĩa là index được sử dụng trong mệnh đề where cũng phải phủ (cover) mệnh đề **order by**. 

Trong ví dụ sau, hãy xem xét truy vấn sau đây, truy vấn này trả về các đơn hàng ngày hôm qua sắp xếp theo **sale_date** và **product_id**: 

![query1](https://user-images.githubusercontent.com/23275042/57999596-20156400-7b00-11e9-962b-70964afc139a.png)

Đã có index trên trường **sale_date** và có thể được sử dụng trong mệnh đề **where**. Ở đây index đã đưa ra các bản ghi được sắp xếp theo trường sale_date nhưng mệnh đề order by cần phải sắp xếp theo cả trường **product_id** bởi vậy database vẫn phải thực hiện 1 hoạt động sắp xếp. 

![query1](https://user-images.githubusercontent.com/23275042/57999709-94e89e00-7b00-11e9-9337-fb72d1aa6cda.png)

Một phép toán **INDEX RANGE SCAN** đưa ra những bản ghi đã được sắp xếp chỉ theo trường sale_date. Và để tối ưu cho mệnh đề order by thì ta sẽ mở rộng index trên 2 trường **sale_date** và **product_id**, và khi đó việc truy vấn theo index đã đưa ra những bản ghi sắp xếp theo trường **sale_date** và **product_id**, khi đó database sẽ không cần 1 hoạt động sắp xếp nữa. 

![query1](https://user-images.githubusercontent.com/23275042/57999752-b77ab700-7b00-11e9-8bb1-7749f8f4bf63.png)

Toán tử sắp xếp **SORT ORDER BY** đã được loại bỏ sau khi tạo 1 index trên 2 trường **sale_date** và **product_id** mặc dù câu query vẫn có mệnh đề **order by**. Database đã khai thác việc index trên 2 trường **sale_date** và **product_id** đã đưa ra các bản ghi sắp thứ tự theo **sale_date** và **product_id** nên đã bỏ qua việc sắp xếp.

     Quan trọng: Nếu thứ tự của trường trong index phù hợp với thứ thự của trường trong mệnh đề order by thì database sẽ bỏ qua việc sắp xếp.

Mặc dù việc tạo ra index trên 2 trường **sale_date** và **product_id** loại bỏ được việc sắp xếp nhưng tổng chi phí thực thi cho cả câu truy vẫn lại tăng lên, nguyên nhân là do chỉ số nhóm cụm (clustering factor) trở nên tồi tệ, sẽ được giải thích trong trang 133: **_“Tự động tối ưu chỉ số nhóm cụm”_**. 

Sự tối ưu của index phù hợp với mệnh đề **order by** còn được thể hiện trong ví dụ sau: 

![query1](https://user-images.githubusercontent.com/23275042/57999886-3243d200-7b01-11e9-85d8-8fdb8c20e673.png)

Ở đây thì hoạt động sắp xếp theo **product_id** trong mệnh đề **order by** cũng sẽ được database bỏ qua. 

Trong hình 6.1 thì ta thấy phạm vi duyệt index chỉ là trong ngày hôm qua vì vậy index trên 2 trường **sale_date** và **product_id** sẽ đưa ra các sản phẩm đã sắp xếp theo trường **product_id** vì vậy database sẽ có cơ sở để bỏ qua việc sắp xếp. 

![query1](https://user-images.githubusercontent.com/23275042/57999979-8cdd2e00-7b01-11e9-9540-762688ea27b2.png)

Sự tối ưu khi sử dụng index để tránh việc sắp xếp cho mệnh đề **order by** có thể gây ra kết quả ngoài sự mong muốn khi mở rộng việc duyệt index. 

![query](https://user-images.githubusercontent.com/23275042/58000031-b5fdbe80-7b01-11e9-97da-9aa5411df9ec.png)

Câu truy vấn trên không chỉ trả về những mặt hàng bán ngày hôm trước mà là tất cả mặt hàng kể từ ngày hôm qua trở đi. Điều đó có nghĩa là câu truy vấn lấy về những mặt hàng bán trong nhiều ngày và việc duyệt index thì không phải chỉ sắp xếp theo trường **product_id** mà sắp xếp theo cả 2 trường **sale_date** và **product_id**. Bởi vậy index sẽ không được sử dụng trong trường hợp này mà database sẽ phải thực hiện một hoạt động sắp xếp để làm thỏa mãn mệnh đề **order by**. 

![query1](https://user-images.githubusercontent.com/23275042/58000077-e6ddf380-7b01-11e9-9401-c3aca98bd511.png)

Nếu cơ sở dữ liệu sử dụng 1 hoạt động sắp xếp mặc dù bạn bạn mong muốn thực thi theo cơ chế pipelined (tức là không có hoạt động sắp xếp) đó có thể là do 2 lý do : 

**(1)** Kịch bản thực thi cùng với hoạt động sắp xếp có chi phí là nhỏ nhất; 

**(2)** Thứ tự các trường trong mệnh đề order by không giống với thứ tự của các trường trong index. 

Để đơn giản ta sẽ định nghĩa 1 index đầy đủ, tức là 1 index gồm các trường theo thứ tự các trường trong mệnh đề order by để loại bỏ giả thiết số 2: “thứ tự các trường trong mệnh đề order by không giống thứ tự các trường trong index”. Nếu cơ sở dữ liệu vẫn sử dụng 1 hoạt động sắp xếp thì là do kế hoạch thực thi này có chi phí nhỏ hoặc là cơ sở dữ liệu không sử dụng index cho mệnh đề order by. 

      Ý tưởng: Định nghĩa một index đầy đủ cho mệnh đề order by để tìm ra nguyên nhân của hoạt động sắp xếp

Trong cả 2 trường hợp, có lẽ chúng ta sẽ tự hỏi rằng làm thế nào để có thể thực thi cơ chế pipelined ở mệnh đề order by. Muốn vậy, ta có thể thực thi câu truy vấn với index đầy đủ trong mệnh đề order by và kiểm tra kết quả. Khi thực thi câu truy vấn cùng 1 index đầy đủ và xem xét kĩ kết quả của nó thì ta sẽ nhận thấy được sự sai lầm trong việc hiểu về index rằng thứ tự của index trong order by là không cần thiết. Sai lầm này dẫn tới cơ sở dữ liệu sẽ không thể sử dụng index để tránh việc sắp xếp. 

Nếu bộ tối ưu hoá thực hiện một sắp xếp do chi phí thực thi, nó thường là bởi vì bộ tối ưu có kế hoạch thực thi tốt nhất để thực hiện câu truy vấn đầy đủ. Nói cách khác, bộ tối ưu hoá chọn kế hoạch thực thi tốt nhất để có được kết quả đến bản ghi cuối cùng. Còn nếu cơ sở dữ liệu phát hiện ra truy vấn chỉ cần trả về một vài bản ghi đầu tiên, nó có thể sẽ lựa chọn việc sử dụng thứ tự của index để dùng trong mệnh đề order by.

### Tự động tối ưu tham số gom cụm: 

Cơ sở dữ liệu của oracle sẽ cố gắng giữ tham số gom cụm là nhỏ nhất bằng việc xem xét **ROWID** khi lựa chọn thứ tự trong index. Vì vậy bất cứ khi 2 phần tử index mà có chung khóa giá trị thì **ROWID** sẽ quyết định thứ tự cuối cùng của chúng. Vì vậy chỉ mục được xây dựng cố gắng theo thứ tự các hàng trong bảng, bảng sẽ có hệ số phân cụm là nhỏ nhất (thứ tự index sẽ gần với thứ tự của bảng nhất) bởi vì **ROWID** là địa chỉ vật lý của dòng. 

Khi thêm 1 cột vào 1 index, chúng ta thêm 1 tiêu chí sắp xếp trước **ROWID** thì database sẽ có ít lựa chọn hơn cho việc sắp xếp 2 phần tử được index theo thứ tự lưu trữ vật lý bảng, vì vậy hệ số phân cụm có thể sẽ tồi tệ hơn (tức là thứ tự index chênh lệnh nhiều so với thứ tự bảng). 

Thực tế, thứ tự index có thể gần tương ứng với thứ tự bảng. Ví dụ, các sản phẩm bán trong 1 ngày sẽ được phân cụm cùng nhau ở trong bảng cũng như trong index, thậm chí thứ tự của của chúng là không thật sự giống nhau ở mọi nơi. Cơ sở dữ liệu phải đọc các khối lưu trữ nhiều lần khi sử dụng index **SALE_DT_PR** dù những khối bảng là giống như lần đọc trước. Do thường xuyên caching dữ liệu nên chi phí của việc đọc ghi cũng sẽ giảm đáng kể. 
