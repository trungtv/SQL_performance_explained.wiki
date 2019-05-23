# 3.1. Khối lượng dữ liệu ảnh hưởng đến hiệu năng

Lượng dữ liệu được lưu trong cơ sở dữ liệu có ảnh hưởng lớn đến hiệu năng của hệ thống. Thông thường, một câu truy vấn trở lên chậm hơn khi dữ liệu mới được bổ sung vào cơ sở dữ liệu. Nhưng nếu tập dữ liệu được tăng gấp đôi sẽ có ảnh hưởng lớn như thế nào đến hiệu năng? Làm thế nào để cải thiện tỷ lệ này? Đây là những câu hỏi quan trọng khi thảo luận về khả năng mở rộng cơ sở dữ liệu.

Ví dụ chúng tôi phân tích thời gian phản hồi của câu truy vấn sau khi sử dụng hai cách đánh chỉ mục khác nhau. Các định nghĩa về chỉ mục tạm thời chưa được đề cập – chúng sẽ được tiết lộ trong quá tình thảo luận.

![hinh3 4](https://user-images.githubusercontent.com/37148424/58251463-e8235080-7d8d-11e9-820b-e8f0d37f44cc.PNG)

Trường SELECTION có một vai trò quan trọng trong câu truy vấn: nó quyết định khối lượng dữ liệu. Số SECTION được chọn càng nhiều thì số bản ghi được chọn càng lớn. Hình 3.1 cho thấy thời gian phản hồi cho một SECTION nhỏ. 

**Figure 3.1. Sự so sánh hiệu năng**

![hinh3 1](https://user-images.githubusercontent.com/37148424/58250994-ce353e00-7d8c-11e9-931c-5a71d3a14cc7.PNG)

Có một sự khác biệt hiệu năng quan trọng giữa hai cách đánh chỉ mục này. Trong cả hai trường hợp thời gian phản hồi vẫn dưới 1/10 giây do đó ngay cả câu truy vấn chậm hơn có thể vẫn đủ nhanh trong hầu hết các trường hợp. Tuy nhiên biểu đồ hiệu năng chỉ hiển thị một điểm kiếm tra. Khả năng mở rộng đang được thảo luận ở đây có nghĩa là xem xét tác động đến hiệu năng khi thay đổi thông số môi trường – chẳng hạn như khối lượng dữ liệu. 

| Quan trọng |
| ------------------------------------------ |
| Khả năng mở rộng cho thấy sự phụ thuộc của hiệu năng vào các yếu tố như khối lượng dữ liệu. Một giá trị hiệu năng chỉ là một điểm dữ liệu duy nhất trên biểu đồ thể hiện khả năng mở rộng |

Hình 3.2 thể hiện thời gian phải hồi khi tăng dần số SECTION – đồng nghĩa với việc lượng dữ liệu tăng dần.

**Figure 3.2. Khả năng mở rộng theo khối lượng dữ liệu**

![hinh3 2](https://user-images.githubusercontent.com/37148424/58251151-32f09880-7d8d-11e9-823b-cf32f152b7bd.PNG)

Biểu đồ cho thấy sự gia tăng thời gian phản hồi của cả hai cách đánh chỉ mục. Ở phía bên phải của biểu đồ, khi tập dữ liệu nhiều gấp hàng trăm lần, câu truy vấn nhanh hơn cần nhiều hơn gấp đôi thời gian so với lúc đầu trong khi  khi thời gian phản hồi của truy vấn chậm hơn tăng thêm 20 lần, nhiều hơn 1 giây.

Thời gian phản hồi của một câu truy vấn SQL phụ thuộc vào nhiều yếu tố. Khối lượng dữ liệu chỉ là một trong số đó. Nếu một câu truy vấn đủ nhanh trong các điều kiện kiểm thử nhất định không có nghĩa là nó đủ nhanh trong thực tế. Đó chỉ là một trường hợp đặc biệt trong môi trường phát triển mà chỉ có một phần dữ liệu của hệ thống sản xuất thực tế được đưa vào.
Tuy nhiên, không ngạc nhiên rằng những câu truy vấn sẽ trở nên chậm hơn khi mà tập dữ liệu tăng. Nhưng sự khác biệt nổi bật giữa hai chỉ mục này là hơi bất ngờ. Đâu là lý do cho tỉ lệ khác nhau lớn như vậy?

Dễ dàng để nhận ra lý do đó bằng việc so sánh hai những phương án thực thi:

![hinh3 3](https://user-images.githubusercontent.com/37148424/58251418-c9bd5500-7d8d-11e9-8619-7c1eae96772e.PNG)

Hai phương án thực thi này gần như giống nhau – chúng chỉ sử dụng một cách đánh chỉ mục khác nhau. Mặc dù các giá trị chi phí phản ánh sự khác biệt về tốc độ, nhưng lý do không được hiển thị trong kế hoạch thực thi.

Dường như chúng ta đang phải đối mặt với “slow index experience”( kinh nghiệm cho việc truy vấn chậm với chỉ mục); câu truy vấn chậm mặc dù nó sử dụng một chỉ mục.  Chúng ta nên đặt nghi vấn vào hai thành phần làm cho việc tra cứu chỉ mục bị chậm: (1) truy cập bảng, và (2) việc quét một phạm vi rộng trên chỉ mục.

Nếu phương án thực thi không chỉ ra một thao tác TABLE ACCESS BY INDEX ROWID thì các phương án thực thi cần phải quét một phạm vi chỉ mục rộng hơn. Vậy kế hoạch thực thi sẽ hiển thị phạm vi chỉ mục được quét ở đâu? Tất nhiên là trong phần thông tin dự tính!

| Lời khuyên |
| ------------------------------------------ |
| Chú ý vào các thông tin dự tính                                                                                        |

Các thông tin dự tính không phải là một chi tiết không quan trọng mà bạn có thể bỏ qua. Một phương án thực thi mà không có thông tin dự tính là không hoàn thiện. Điều đó có nghĩa là bạn không thể nhận ra lý do cho cho sự khác biệt về hiệu suất trong các biểu đồ được trình bày ở trên. Nếu chúng ta nhìn vào kế hoạch thực thi đầy đủ, chúng ta có thể thấy sự khác biệt.

![hinh3 5](https://user-images.githubusercontent.com/37148424/58251884-09d10780-7d8f-11e9-9e9a-b4cfcd5f9407.PNG)

| Chú ý |
| ------------------------------------------ |
| Phương án thực thi được đơn giản hóa để cho rõ ràng hơn. Phụ lục ở trang ? giải thích chi tiết cho phần “Predicate Information” trong một phương án thực thi của Oracle. |

Bây giờ, sự khác biệt rõ ràng: chỉ có điều kiện trên SECTION là một thuộc tính truy cập khi sử dụng chỉ mục SCALE_SLOW. Cơ sở dữ liệu đọc tất cả các hàng từ section và loại bỏ những cái không khớp với vị từ lọc (filter predicate) trên ID2. Thời gian phản hồi tăng với số hàng trong section. Với chỉ mục SCALE_FAST, cơ sở dữ liệu sử dụng tất cả các điều kiện như các vị từ truy cập. Thời gian phản hồi tăng với số hàng đã được chọn.

| Quan trọng |
| ------------------------------------------ |
| Các vị từ lọc giống như các thiết bị bom mìn chưa nổ. Chúng có thể phát nổ bất cứ lúc nào - nó có thể rất hiệu quả nhưng lại có thể làm truy vấn rất chậm. |

Những phần cuối cùng còn thiếu trong phần này là các định danh chỉ mục. Chúng ta có thể cấu trúc lại định nghĩa chỉ mục từ các phương án thực thi hay không?

Định nghĩa của chỉ mục SCALE_SLOW phải bắt đầu với cột SECTION – nếu không nó không thể được sử dụng như vị từ truy cập. Điều kiện trên ID2 không phải một vị từ truy cập vì nó không thể thực hiện theo SECTION trong định danh chỉ mục. Điều đó có nghĩa rằng chỉ mục SCALE_SLOW phải có tối thiểu 3 cột trong đó SECTION là phần thứ nhất và ID2 không phải phần thứ 2. Đó chính xác là cách chỉ mục được định nghĩa trong phân tích này: 

![hinh3 6](https://user-images.githubusercontent.com/37148424/58252202-bad7a200-7d8f-11e9-9c09-2ec8e77fd062.PNG)

Cơ sở dữ liệu không sử dụng ID2 như thuộc tính truy cập vì cột ID1 nằm ở vị trí thứ 2.

Định danh của chỉ mục SCALE_FAST phải có các cột SECTION và ID2 trong 2 vị trí đầu tiên bởi vì cả 2 được sử dụng như các vị từ truy cập. Dù sao chúng tôi cũng không thể nói bất cứ điều gì về câu lệnh của họ. Chỉ mục đã được sử dụng để phân tích trong ví dụ bắt đầu với cột SECTION và có bổ sung thêm cột ID1 vào vị trí thứ 3: 

![hinh3 7](https://user-images.githubusercontent.com/37148424/58252243-d347bc80-7d8f-11e9-8898-9f41c37b1fc3.PNG)

Cột ID1 được thêm vào để chỉ mục này có cùng kích thước như SCALE_SLOW- nếu không bạn có thể có ấn tượng rằng kích thước chỉ mục khác nhau tạo ra ảnh hưởng khác nhau. 








