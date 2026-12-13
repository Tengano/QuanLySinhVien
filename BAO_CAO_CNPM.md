
## MỞ ĐẦU

Trong bối cảnh chuyển đổi số diễn ra mạnh mẽ trong giáo dục đại học, việc quản lý thông tin sinh viên, lớp học phần, điểm số và báo cáo học vụ bằng các công cụ thủ công như bảng tính Excel đang bộc lộ nhiều hạn chế. Dữ liệu bị phân tán ở nhiều tệp, khó tra cứu, dễ trùng lặp và mất mát; việc tính điểm, tính điểm trung bình tích luỹ hay tổng hợp số liệu cho báo cáo mất nhiều thời gian và dễ phát sinh sai sót. Vì vậy, một hệ thống quản lý tập trung, có phân quyền rõ ràng và tự động hoá các phép tính nghiệp vụ là nhu cầu cần thiết.

Đề tài **“Xây dựng hệ thống quản lý sinh viên”** hướng đến việc phát triển một ứng dụng web phục vụ bốn nhóm người dùng: Quản trị viên, Giáo vụ, Giảng viên và Sinh viên. Hệ thống cho phép quản lý khoa – ngành – lớp hành chính, hồ sơ sinh viên, môn học – học kỳ, lớp học phần, ghi danh, nhập điểm – tính điểm – chốt điểm, gửi thông báo nội bộ, thống kê và xuất báo cáo. Mỗi vai trò chỉ truy cập được những chức năng và dữ liệu thuộc phạm vi trách nhiệm của mình.

Hệ thống được xây dựng bằng ngôn ngữ PHP 8.3 với framework Laravel 13, hệ quản trị cơ sở dữ liệu MySQL 8, giao diện Blade kết hợp Tailwind CSS 4 và Vite. Quá trình phát triển được tổ chức theo mô hình Agile/Scrum, chia thành các sprint nhỏ theo từng nhóm chức năng, giúp nhóm kiểm soát tiến độ và bổ sung dần các tính năng.

Sản phẩm đã đáp ứng được các yêu cầu cơ bản của bài toán quản lý sinh viên. Tuy nhiên, do kiến thức và thời gian còn hạn chế, hệ thống không tránh khỏi những thiếu sót. Nhóm chúng em mong nhận được sự góp ý của thầy cô và các bạn để tiếp tục hoàn thiện sản phẩm.

## LỜI CẢM ƠN

Đầu tiên, nhóm chúng em xin gửi lời cảm ơn chân thành nhất đến thầy/cô .................., giảng viên học phần Công nghệ phần mềm, người đã tận tình hướng dẫn, góp ý và giúp đỡ nhóm trong suốt quá trình thực hiện đồ án. Những kiến thức chuyên môn và kinh nghiệm thực tiễn mà thầy/cô chia sẻ đã giúp chúng em hiểu rõ hơn về quy trình phân tích, thiết kế và phát triển một hệ thống phần mềm hoàn chỉnh.

Nhóm chúng em cũng xin cảm ơn quý thầy cô Viện Kỹ thuật và Công nghệ, Trường Đại học Vinh đã tạo điều kiện học tập, cung cấp tài liệu và môi trường thực hành thuận lợi để nhóm hoàn thành học phần. Những góp ý của thầy cô trong các buổi học và buổi báo cáo đã giúp nhóm kịp thời điều chỉnh hướng làm và nâng cao chất lượng sản phẩm.

Cuối cùng, chúng em xin cảm ơn gia đình, bạn bè và các thành viên trong nhóm đã luôn động viên, chia sẻ và hỗ trợ lẫn nhau trong quá trình làm đồ án. Chúng em xin chúc thầy/cô và các bạn luôn mạnh khoẻ, thành công trong công việc và học tập.

## DANH MỤC CÁC HÌNH

Hình 1.1. Giao diện hệ thống tham khảo ...............................................  
Hình 2.1. Biểu đồ ca sử dụng Sprint 1 ...................................................  
Hình 2.2. Biểu đồ tuần tự đăng nhập ......................................................  
Hình 2.3. Giao diện thiết kế màn hình đăng nhập .................................  
Hình 2.4. Biểu đồ ca sử dụng quản lý khoa, ngành, lớp .........................  
Hình 2.5. Biểu đồ tuần tự thêm mới khoa ................................................  
Hình 2.6. Giao diện thiết kế danh mục khoa ...........................................  
Hình 2.7. Biểu đồ ca sử dụng lớp học phần và ghi danh ........................  
Hình 2.8. Biểu đồ tuần tự ghi danh sinh viên ..........................................  
Hình 2.9. Giao diện thiết kế chi tiết lớp học phần ...................................  
Hình 2.10. Biểu đồ ca sử dụng môn học, học kỳ ......................................  
Hình 2.11. Giao diện thiết kế danh mục môn học ....................................  
Hình 2.12. Biểu đồ ca sử dụng nhập điểm ................................................  
Hình 2.13. Biểu đồ tuần tự nhập điểm .....................................................  
Hình 2.14. Giao diện thiết kế màn hình nhập điểm ...................................  
Hình 2.15. Biểu đồ ca sử dụng thống kê, báo cáo ....................................  
Hình 2.16. Giao diện thiết kế bảng điều khiển ..........................................  
Hình 3.1. Công cụ phát triển Visual Studio Code ....................................  
Hình 3.2. Bảng Product Backlog trên Trello ..............................................  
Hình 3.3. Mã nguồn xử lý đăng nhập .......................................................  
Hình 3.4. Giao diện đăng nhập .................................................................  
Hình 3.5. Giao diện danh sách tài khoản .................................................  
Hình 3.6. Mã nguồn cấu hình danh mục khoa ............................................  
Hình 3.7. Giao diện danh mục khoa ..........................................................  
Hình 3.8. Mã nguồn xử lý ghi danh ...........................................................  
Hình 3.9. Giao diện chi tiết lớp học phần .................................................  
Hình 3.10. Mã nguồn tính điểm .................................................................  
Hình 3.11. Giao diện nhập điểm ...............................................................  
Hình 3.12. Giao diện hộp thư ...................................................................  
Hình 3.13. Mã nguồn thống kê ..................................................................  
Hình 3.14. Giao diện bảng điểm sinh viên .................................................  
Hình 3.15. Bản in bảng điểm lớp học phần ...............................................

## DANH MỤC CÁC BẢNG

Bảng 2.1. Danh sách sprint và mục đích ...................................................  
Bảng 2.2. Các tác nhân và quyền hạn ........................................................  
Bảng 2.3. Thiết kế bảng lưu tài khoản (`nguoi_dung`) .............................  
Bảng 2.4. Thiết kế bảng lưu khoa (`khoa`) ...............................................  
Bảng 2.5. Thiết kế bảng lưu ngành (`nganh`) ............................................  
Bảng 2.6. Thiết kế bảng lưu lớp hành chính (`lop`) .................................  
Bảng 2.7. Thiết kế bảng lưu sinh viên (`sinh_vien`) ................................  
Bảng 2.8. Thiết kế bảng lưu lớp học phần (`lop_hoc_phan`) ......................  
Bảng 2.9. Thiết kế bảng ghi danh (`ghi_danh`) .........................................  
Bảng 2.10. Thiết kế bảng môn học (`mon_hoc`) ........................................  
Bảng 2.11. Thiết kế bảng học kỳ (`hoc_ky`) ..............................................  
Bảng 2.12. Thiết kế bảng điểm (`diem`) ....................................................  
Bảng 2.13. Bảng quy đổi điểm chữ và điểm hệ 4 ......................................  
Bảng 2.14. Thiết kế bảng thông báo (`thong_bao`) ....................................  
Bảng 2.15. Thiết kế bảng người nhận thông báo (`thong_bao_nguoi_dung`)  
Bảng 2.16. Nguồn dữ liệu cho các chỉ số thống kê ....................................  
Bảng 3.1. Kiểm thử chức năng đăng nhập, phân quyền ..............................  
Bảng 3.2. Kiểm thử chức năng quản lý khoa, ngành, lớp và sinh viên .........  
Bảng 3.3. Kiểm thử chức năng lớp học phần và ghi danh ...........................  
Bảng 3.4. Kiểm thử chức năng môn học, học kỳ .......................................  
Bảng 3.5. Kiểm thử chức năng nhập điểm và thông báo .............................  
Bảng 3.6. Kiểm thử chức năng thống kê, báo cáo .....................................

## MỤC LỤC

- [MỞ ĐẦU](#mở-đầu)
- [LỜI CẢM ƠN](#lời-cảm-ơn)
- [DANH MỤC CÁC HÌNH](#danh-mục-các-hình)
- [DANH MỤC CÁC BẢNG](#danh-mục-các-bảng)
- [CHƯƠNG 1. MÔ TẢ BÀI TOÁN QUẢN LÝ SINH VIÊN](#chương-1-mô-tả-bài-toán-quản-lý-sinh-viên)
  - [1.1. Mô tả tổng quan bài toán](#11-mô-tả-tổng-quan-bài-toán)
  - [1.2. Tìm hiểu bài toán quản lý sinh viên](#12-tìm-hiểu-bài-toán-quản-lý-sinh-viên)
    - 1.2.1. Quản lý đăng nhập và phân quyền
    - 1.2.2. Quản lý khoa, ngành, lớp hành chính
    - 1.2.3. Quản lý lớp học phần và ghi danh
    - 1.2.4. Quản lý môn học, học kỳ
    - 1.2.5. Quản lý điểm và thông báo
    - 1.2.6. Thống kê và báo cáo
  - [1.3. Một số ứng dụng liên quan đến đề tài](#13-một-số-ứng-dụng-liên-quan-đến-đề-tài)
  - [1.4. Các yêu cầu của hệ thống mới](#14-các-yêu-cầu-của-hệ-thống-mới)
    - 1.4.1. Yêu cầu chức năng
    - 1.4.2. Yêu cầu phi chức năng
- [CHƯƠNG 2. PHÂN TÍCH VÀ THIẾT KẾ HỆ THỐNG QUẢN LÝ SINH VIÊN](#chương-2-phân-tích-và-thiết-kế-hệ-thống-quản-lý-sinh-viên)
  - [2.1. Phân tích yêu cầu và xác định các tác nhân](#21-phân-tích-yêu-cầu-và-xác-định-các-tác-nhân)
  - [2.2. Sprint 1: Quản lý đăng nhập, phân quyền](#22-sprint-1-quản-lý-đăng-nhập-phân-quyền)
  - [2.3. Sprint 2: Quản lý khoa, ngành, lớp](#23-sprint-2-quản-lý-khoa-ngành-lớp)
  - [2.4. Sprint 2 (tiếp): Quản lý lớp học phần](#24-sprint-2-tiếp-quản-lý-lớp-học-phần)
  - [2.5. Sprint 3: Quản lý môn học, học kỳ](#25-sprint-3-quản-lý-môn-học-học-kỳ)
  - [2.6. Sprint 4: Quản lý điểm, thông báo](#26-sprint-4-quản-lý-điểm-thông-báo)
  - [2.7. Sprint 5: Thống kê](#27-sprint-5-thống-kê)
- [CHƯƠNG 3. XÂY DỰNG HỆ THỐNG QUẢN LÝ SINH VIÊN](#chương-3-xây-dựng-hệ-thống-quản-lý-sinh-viên)
  - [3.1. Môi trường phát triển](#31-môi-trường-phát-triển)
  - [3.2. Quản lý dự án trên Trello](#32-quản-lý-dự-án-trên-trello)
  - [3.3. Xây dựng chức năng đăng nhập, phân quyền (Sprint 1)](#33-xây-dựng-chức-năng-đăng-nhập-phân-quyền-sprint-1)
  - [3.4. Xây dựng chức năng quản lý khoa, ngành, lớp (Sprint 2)](#34-xây-dựng-chức-năng-quản-lý-khoa-ngành-lớp-sprint-2)
  - [3.5. Xây dựng chức năng lớp học phần, ghi danh (Sprint 2 – tiếp)](#35-xây-dựng-chức-năng-lớp-học-phần-ghi-danh-sprint-2--tiếp)
  - [3.6. Xây dựng chức năng môn học, học kỳ (Sprint 3)](#36-xây-dựng-chức-năng-môn-học-học-kỳ-sprint-3)
  - [3.7. Xây dựng chức năng nhập điểm, thông báo (Sprint 4)](#37-xây-dựng-chức-năng-nhập-điểm-thông-báo-sprint-4)
  - [3.8. Xây dựng chức năng thống kê, báo cáo (Sprint 5)](#38-xây-dựng-chức-năng-thống-kê-báo-cáo-sprint-5)
- [TÀI LIỆU THAM KHẢO](#tài-liệu-tham-khảo)

---

# CHƯƠNG 1. MÔ TẢ BÀI TOÁN QUẢN LÝ SINH VIÊN

Quản lý sinh viên là một trong những nghiệp vụ trọng tâm của mọi cơ sở giáo dục đại học, liên quan trực tiếp đến hồ sơ người học, kế hoạch đào tạo, tổ chức lớp học phần, đánh giá kết quả và báo cáo học vụ. Chương 1 giới thiệu tổng quan về bài toán quản lý sinh viên khi được thực hiện thủ công, mô tả chi tiết quy trình xử lý ở từng nhóm nghiệp vụ, từ đó làm rõ những khó khăn và hạn chế cần khắc phục. Trên cơ sở đó, chương trình bày một số hệ thống tham khảo và xác định các yêu cầu chức năng, phi chức năng cho hệ thống quản lý sinh viên mới.

## 1.1. Mô tả tổng quan bài toán

Hằng năm, mỗi trường đại học phải quản lý thông tin của hàng nghìn sinh viên thuộc nhiều khoa, ngành và lớp hành chính khác nhau. Khối lượng dữ liệu này không chỉ lớn mà còn thay đổi liên tục theo từng học kỳ: sinh viên nhập học, chuyển lớp, bảo lưu, tốt nghiệp; lớp học phần được mở mới; giảng viên được phân công; điểm được nhập và chốt; thông báo được gửi đến từng nhóm người học. Việc theo dõi và cập nhật chính xác tất cả thông tin trên là một thách thức lớn nếu chỉ dựa vào sổ sách hoặc các bảng tính rời rạc.

Thực tế, nhiều đơn vị vẫn tổ chức quản lý bằng các tệp Excel do từng khoa, phòng ban tự lập. Mỗi đơn vị có thể sử dụng một cách đặt mã, một mẫu biểu và một quy ước riêng, dẫn đến tình trạng dữ liệu không thống nhất giữa các bộ phận. Khi cần tra cứu hồ sơ một sinh viên, nhân viên giáo vụ phải mở nhiều tệp, đối chiếu thủ công và có thể bỏ sót thông tin. Khi cần tổng hợp báo cáo, các phép đếm, tính trung bình và vẽ biểu đồ phải thực hiện lại từ đầu, tốn nhiều thời gian và dễ sai lệch so với số liệu gốc.

Bên cạnh đó, việc tính điểm và xét kết quả học tập cũng tiềm ẩn nhiều rủi ro. Điểm quá trình, điểm thi, điểm trung bình, điểm chữ, điểm hệ 4 và điểm trung bình tích luỹ (GPA) có quan hệ chặt chẽ với nhau; chỉ cần một ô dữ liệu bị nhập sai hoặc một công thức bị sao chép thiếu sẽ làm sai lệch toàn bộ kết quả của sinh viên. Việc gửi thông báo đến đúng đối tượng và xác nhận người nhận đã đọc thông báo cũng khó thực hiện nếu chỉ dùng email hoặc tin nhắn rời rạc.

Những hạn chế nêu trên cho thấy cần có một hệ thống quản lý tập trung, cho phép nhiều vai trò cùng tham gia với quyền hạn phù hợp, tự động kiểm tra dữ liệu và tính toán các chỉ số nghiệp vụ, đồng thời cung cấp báo cáo nhanh chóng và chính xác. Đây chính là mục tiêu mà đề tài hướng đến.

## 1.2. Tìm hiểu bài toán quản lý sinh viên

Phần này mô tả cách các nghiệp vụ quản lý sinh viên được thực hiện khi chưa có phần mềm chuyên dụng. Việc tìm hiểu quy trình thủ công giúp xác định rõ dữ liệu đầu vào, các bước xử lý, người chịu trách nhiệm và những điểm dễ phát sinh lỗi, làm cơ sở cho việc thiết kế hệ thống ở Chương 2.

# Quản lý đăng nhập và phân quyền

Khi chưa có hệ thống tập trung, việc quản lý tài khoản và phân quyền thường được thực hiện thủ công bởi bộ phận hành chính hoặc quản trị mạng. Mỗi cán bộ, giảng viên được cấp một tài khoản email nội bộ; danh sách tài khoản và mật khẩu ban đầu được ghi trong một tệp Excel hoặc sổ theo dõi. Khi có người mới, người nghỉ việc hoặc thay đổi nhiệm vụ, nhân viên quản trị phải sửa tệp, gửi thông tin qua email và thông báo lại cho các bộ phận liên quan.


# Quản lý khoa, ngành, lớp hành chính

Thông tin khoa, ngành và lớp hành chính là dữ liệu nền cho toàn bộ hệ thống quản lý sinh viên. Khi chưa có phần mềm, mỗi khoa lập một bảng danh sách ngành, lớp do mình phụ trách và gửi về phòng giáo vụ vào đầu năm học. Phòng giáo vụ tổng hợp các bảng này thành một tệp Excel chung, sau đó cập nhật thủ công mỗi khi có lớp mới, ngành mới hoặc thay đổi giáo viên chủ nhiệm.

# Quản lý lớp học phần và ghi danh

Vào đầu mỗi học kỳ, phòng đào tạo lập kế hoạch mở lớp cho từng môn học. Mỗi lớp học phần được xác định bởi môn học, học kỳ, giảng viên phụ trách, phòng học, lịch học và sĩ số tối đa. Khi chưa có phần mềm, kế hoạch này được lập bằng Excel, sau đó gửi cho các khoa để đăng ký sinh viên. Sinh viên đăng ký bằng phiếu giấy, Google Form hoặc danh sách lớp do lớp trưởng tổng hợp.

# Quản lý môn học, học kỳ

Danh mục môn học và học kỳ là cơ sở để mở lớp học phần và tính điểm. Khi chưa có phần mềm, phòng đào tạo quản lý danh mục môn học bằng một tệp Excel gồm mã môn, tên môn, số tín chỉ, loại môn (bắt buộc/tự chọn), số tiết lý thuyết và thực hành. Mỗi khoa có thể có một tệp riêng, sau đó giáo vụ tổng hợp lại. Học kỳ và năm học được ghi trong một bảng riêng, thường chỉ gồm tên kỳ và ngày bắt đầu, ngày kết thúc.

# Quản lý điểm và thông báo
Sau khi kết thúc học phần, giảng viên nhập điểm quá trình và điểm thi vào bảng điểm của lớp. Khi chưa có phần mềm, bảng điểm thường là một tệp Excel do giảng viên tự lập, sau đó gửi cho giáo vụ để tổng hợp. Giáo vụ phải kiểm tra điểm, tính điểm trung bình theo trọng số, quy đổi sang điểm chữ và điểm hệ 4, rồi tổng hợp GPA cho từng sinh viên. Việc gửi thông báo về lịch thi, lịch nhập điểm, kết quả học tập được thực hiện qua email, Zalo hoặc bảng tin lớp.

# Thống kê và báo cáo

Cuối mỗi học kỳ, nhà trường cần tổng hợp các chỉ số như số sinh viên đang học theo khoa/ngành, số lớp học phần đang mở, tỉ lệ đạt – rớt theo môn, điểm trung bình theo học kỳ và danh sách sinh viên đủ điều kiện tốt nghiệp. Khi chưa có phần mềm, các số liệu này được lấy từ nhiều tệp Excel khác nhau, sau đó dùng hàm đếm, hàm tính trung bình hoặc bảng tổng hợp để tính toán.

## 1.3. Một số ứng dụng liên quan đến đề tài

Trên thực tế đã có nhiều hệ thống và công cụ hỗ trợ quản lý học tập, quản lý đào tạo. Việc tham khảo các hệ thống này giúp nhóm xác định những chức năng cần thiết và những điểm cần cải thiện cho sản phẩm của mình.

- **Elearning VinhUni (elearning.vinhuni.edu.vn):** Đây là nền tảng học trực tuyến của Trường Đại học Vinh, hỗ trợ giảng viên đăng tài liệu, giao bài tập, tổ chức kiểm tra và theo dõi tiến độ học tập của sinh viên. Nền tảng này mạnh về học liệu và hoạt động giảng dạy trực tuyến, nhưng không phải là hệ thống quản lý hồ sơ sinh viên, lớp hành chính, lớp học phần và điểm theo quy chế đào tạo tín chỉ một cách đầy đủ.

- **Hệ thống quản lý đào tạo Edusoft/UniSoft:** Đây là các phần mềm quản lý đào tạo được nhiều trường đại học, cao đẳng sử dụng. Hệ thống bao phủ nhiều nghiệp vụ từ tuyển sinh, hồ sơ sinh viên, chương trình đào tạo, lớp học phần, điểm, tốt nghiệp đến báo cáo. Tuy nhiên, các hệ thống này thường có quy mô lớn, nhiều phân hệ, chi phí triển khai cao và không phù hợp với phạm vi của một đồ án học phần.

- **Google Classroom và Microsoft Teams:** Đây là các công cụ phổ biến để tổ chức lớp học, giao bài tập, thông báo và lưu trữ tài liệu. Ưu điểm là dễ sử dụng, miễn phí hoặc chi phí thấp, hỗ trợ cộng tác trực tuyến. Tuy nhiên, các công cụ này không đáp ứng đầy đủ nghiệp vụ đào tạo theo tín chỉ như quản lý khoa – ngành – lớp, ghi danh, chốt điểm, quy đổi điểm chữ và tính GPA theo quy chế của trường.

- **Bảng tính Excel:** Đây là công cụ đang được nhiều đơn vị sử dụng vì linh hoạt, dễ tạo biểu mẫu và không cần cài đặt phức tạp. Tuy nhiên, Excel không có phân quyền chặt chẽ, khó làm việc đồng thời, dễ sai công thức và không tự động kiểm tra ràng buộc dữ liệu.

## 1.4. Các yêu cầu của hệ thống mới

Từ những hạn chế của quy trình thủ công và việc tham khảo các hệ thống hiện có, hệ thống quản lý sinh viên mới được xác định các yêu cầu chức năng và phi chức năng như sau.

### 1.4.1. Yêu cầu chức năng

**1. GIAO DIỆN QUẢN TRỊ**

| STT | Nội dung yêu cầu | Mô tả |
|:--:|---|---|
| 1.1 | Đăng nhập, đăng xuất | Cho phép quản trị viên đăng nhập bằng email và mật khẩu, ghi nhớ đăng nhập nếu cần; đăng xuất khỏi hệ thống an toàn. |
| 1.2 | Quản lý tài khoản | Xem danh sách, tìm kiếm, lọc theo vai trò và trạng thái; thêm, sửa, xoá tài khoản; khoá/mở khoá; đặt lại mật khẩu về mật khẩu mặc định. |
| 1.3 | Hồ sơ cá nhân | Xem và cập nhật họ tên, email, số điện thoại, ảnh đại diện; đổi mật khẩu. |
| 1.4 | Quản lý khoa | Thêm, sửa, xoá, tìm kiếm khoa; không cho xoá khi còn ngành trực thuộc. |
| 1.5 | Quản lý ngành | Thêm, sửa, xoá, tìm kiếm ngành theo khoa; kiểm tra trùng mã và trùng tên trong cùng khoa. |
| 1.6 | Quản lý lớp hành chính | Thêm, sửa, xoá lớp theo ngành, niên khoá; gán giáo viên chủ nhiệm. |
| 1.7 | Quản lý sinh viên | Xem danh sách, tìm kiếm, lọc theo khoa/ngành/lớp/giới tính/trạng thái; thêm, sửa, xoá mềm, khôi phục, xoá vĩnh viễn; tải ảnh đại diện; tạo tài khoản đăng nhập; import/export CSV. |
| 1.8 | Quản lý môn học | Thêm, sửa, xoá môn học; quản lý số tín chỉ, loại môn, số tiết lý thuyết/thực hành; lọc theo khoa và loại môn. |
| 1.9 | Quản lý học kỳ | Thêm, sửa, xoá học kỳ; quản lý tên kỳ, số kỳ, năm học, ngày bắt đầu và ngày kết thúc. |
| 1.10 | Quản lý lớp học phần | Mở lớp từ môn học, học kỳ, giảng viên; nhập mã lớp, phòng học, lịch học, sĩ số tối đa, trạng thái; sửa, xoá khi chưa có ghi danh. |
| 1.11 | Ghi danh | Gán sinh viên vào lớp học phần; chặn trùng sinh viên, chặn vượt sĩ số; rút sinh viên khi chưa chốt điểm. |
| 1.12 | Quản lý điểm | Nhập điểm quá trình và điểm thi; hệ thống tự tính điểm trung bình, điểm chữ, điểm hệ 4, trạng thái đạt/không đạt; chốt điểm và mở khoá điểm. |
| 1.13 | Quản lý thông báo | Soạn thông báo gửi toàn trường, theo khoa, theo lớp, theo lớp học phần hoặc một người dùng; xem danh sách và xoá thông báo. |
| 1.14 | Thống kê, báo cáo | Xem bảng điều khiển với các thẻ số liệu và biểu đồ; in phiếu điểm sinh viên, bảng điểm lớp học phần; xuất danh sách sinh viên ra CSV. |
| 1.15 | Hộp thư | Xem thông báo nhận được, đánh dấu đã đọc từng thông báo hoặc tất cả. |

**2. GIAO DIỆN GIÁO VỤ**

| STT | Nội dung yêu cầu | Mô tả |
|:--:|---|---|
| 2.1 | Đăng nhập, đăng xuất | Cho phép giáo vụ đăng nhập và sử dụng các chức năng theo quyền được cấp. |
| 2.2 | Hồ sơ cá nhân | Cập nhật thông tin cá nhân và đổi mật khẩu. |
| 2.3 | Quản lý danh mục | Quản lý khoa, ngành, lớp hành chính, môn học, học kỳ giống quản trị viên. |
| 2.4 | Quản lý sinh viên | Xem, thêm, sửa, xoá mềm, khôi phục hồ sơ; import/export CSV; tạo tài khoản đăng nhập cho sinh viên. |
| 2.5 | Quản lý lớp học phần | Mở lớp, phân công giảng viên, sửa, xoá lớp chưa có ghi danh; xem chi tiết lớp. |
| 2.6 | Ghi danh | Ghi danh sinh viên vào lớp học phần, kiểm tra sĩ số và chặn trùng; rút sinh viên khi chưa chốt điểm. |
| 2.7 | Quản lý điểm | Nhập điểm cho lớp học phần; chốt điểm; mở khoá điểm khi cần chỉnh sửa. |
| 2.8 | Thông báo | Soạn, gửi và xoá thông báo theo các đối tượng nhận. |
| 2.9 | Báo cáo | In phiếu điểm sinh viên, bảng điểm lớp học phần; xuất danh sách sinh viên ra CSV. |
| 2.10 | Hộp thư | Xem và đánh dấu đã đọc thông báo nhận được. |

**3. GIAO DIỆN GIẢNG VIÊN**

| STT | Nội dung yêu cầu | Mô tả |
|:--:|---|---|
| 3.1 | Đăng nhập, đăng xuất | Cho phép giảng viên đăng nhập và chỉ truy cập các lớp học phần được phân công. |
| 3.2 | Xem lớp học phần | Xem danh sách lớp mình dạy, thông tin môn học, học kỳ, phòng học, lịch học, sĩ số. |
| 3.3 | Xem danh sách sinh viên | Xem danh sách sinh viên đã ghi danh và điểm hiện có của từng sinh viên. |
| 3.4 | Nhập và chốt điểm | Nhập điểm quá trình, điểm thi cho lớp mình dạy; lưu và chốt điểm; không sửa được sau khi chốt. |
| 3.5 | In bảng điểm | In hoặc lưu PDF bảng điểm lớp học phần. |
| 3.6 | Hộp thư | Nhận và đọc thông báo từ quản trị viên, giáo vụ. |

**4. GIAO DIỆN SINH VIÊN**

| STT | Nội dung yêu cầu | Mô tả |
|:--:|---|---|
| 4.1 | Đăng nhập, đăng xuất | Cho phép sinh viên đăng nhập bằng tài khoản được cấp. |
| 4.2 | Bảng điều khiển cá nhân | Xem thông tin cá nhân, GPA tích luỹ, số tín chỉ đạt, xếp loại và kết quả học tập gần đây. |
| 4.3 | Xem bảng điểm | Xem điểm quá trình, điểm thi, điểm trung bình, điểm chữ, điểm hệ 4, trạng thái đạt/không đạt; lọc theo học kỳ. |
| 4.4 | Hộp thư | Nhận thông báo, xem chi tiết và đánh dấu đã đọc. |

### 1.4.2. Yêu cầu phi chức năng

- **Bảo mật:** Mật khẩu được băm bằng bcrypt thông qua cast `hashed` của Laravel; biểu mẫu có CSRF token; đăng nhập bị giới hạn 5 lần mỗi phút theo email và địa chỉ IP; tài khoản bị khoá không thể đăng nhập; phân quyền được kiểm tra ở cả middleware và policy; người dùng không có quyền nhận lỗi 403.

- **Tính đúng đắn của dữ liệu:** Điểm quá trình và điểm thi được kiểm tra trong khoảng 0–10; điểm trung bình làm tròn 2 chữ số; các bảng có khoá ngoại và ràng buộc duy nhất; thao tác nhập điểm được thực hiện trong transaction; không xoá danh mục khi còn dữ liệu con.

- **Tương thích:** Hệ thống chạy trên PHP >= 8.3, MySQL >= 8.0, Node.js >= 20.19; hoạt động trên các trình duyệt hiện đại như Chrome, Edge, Firefox; có thể triển khai trên Laragon.

- **Khả năng bảo trì:** Mã nguồn tổ chức theo mô hình MVC; nghiệp vụ điểm và GPA tập trung trong các service; các tập giá trị cố định dùng enum; tên bảng, cột và giao diện được Việt hoá để dễ đọc; định dạng mã nguồn bằng Laravel Pint.

- **Sao lưu và phục hồi:** Hồ sơ sinh viên được xoá mềm và có thể khôi phục từ thùng rác; chỉ quản trị viên mới được xoá vĩnh viễn. Cơ sở dữ liệu có thể sao lưu bằng công cụ của MySQL khi triển khai thực tế.

# CHƯƠNG 2. PHÂN TÍCH VÀ THIẾT KẾ HỆ THỐNG QUẢN LÝ SINH VIÊN

Chương 2 trình bày quá trình phân tích yêu cầu, xác định tác nhân và thiết kế hệ thống quản lý sinh viên theo mô hình Scrum. Các chức năng được chia thành các sprint dựa trên Product Backlog của nhóm: đăng nhập và phân quyền; quản lý khoa, ngành, lớp; quản lý lớp học phần; quản lý môn học, học kỳ; quản lý điểm, thông báo; thống kê. Với mỗi sprint, chương trình bày mục tiêu, thiết kế dữ liệu, quy trình nghiệp vụ và thiết kế giao diện làm cơ sở cho việc lập trình ở Chương 3.

## 2.1. Phân tích yêu cầu và xác định các tác nhân

### 2.1.1. Phân tích yêu cầu hệ thống

Hệ thống quản lý sinh viên được xây dựng nhằm thay thế cách quản lý thủ công bằng một ứng dụng web tập trung, có phân quyền và tự động hoá các nghiệp vụ tính toán. Dựa trên các yêu cầu đã xác định ở Chương 1, nhóm chia hệ thống thành các sprint theo Product Backlog trên Trello. Bảng 2.1 tóm tắt nội dung và mục đích của từng sprint.

**Bảng 2.1. Danh sách sprint và mục đích**

| Sprint | Thời gian | Nội dung | Mục đích |
|:--:|:--:|---|---|
| Sprint 1 | 28/10/2026 – 4/11/2026 | Quản lý đăng nhập, phân quyền | Xây dựng nền tảng xác thực, phân quyền bốn vai trò, quản lý tài khoản và hồ sơ cá nhân; đảm bảo mỗi vai trò chỉ truy cập đúng chức năng. |
| Sprint 2 | 6/11/2026 – 8/11/2026 | Quản lý khoa, ngành, lớp | Hoàn thiện dữ liệu nền về khoa, ngành, lớp hành chính và hồ sơ sinh viên; cho phép tìm kiếm, cập nhật và kiểm soát ràng buộc dữ liệu. |
| Sprint 2 (tiếp) | 9/11/2026 – 10/11/2026 | Quản lý lớp học phần | Mở lớp học phần từ môn học, học kỳ và giảng viên; ghi danh sinh viên, kiểm tra sĩ số và quản lý danh sách lớp. |
| Sprint 3 | Chưa ghi trên Product Backlog | Quản lý môn học, học kỳ | Quản lý danh mục môn học, số tín chỉ, loại môn và các học kỳ làm cơ sở mở lớp và tính điểm. |
| Sprint 4 | Chưa ghi trên Product Backlog | Quản lý điểm, thông báo | Nhập điểm, tự động tính điểm trung bình – điểm chữ – điểm hệ 4 – trạng thái đạt; chốt điểm; gửi và nhận thông báo nội bộ. |
| Sprint 5 | Chưa ghi trên Product Backlog | Thống kê | Tổng hợp số liệu, hiển thị bảng điều khiển, in bảng điểm và xuất báo cáo phục vụ quản lý. |

### 2.1.2. Xác định các tác nhân

Hệ thống có bốn tác nhân chính: Quản trị viên, Giáo vụ, Giảng viên và Sinh viên. Bảng 2.2 tóm tắt quyền hạn của từng tác nhân.(có thể bịa thêm)

**Bảng 2.2. Các tác nhân và quyền hạn**

| Tác nhân | Vai trò trong hệ thống | Chức năng chính |
|---|---|---|
| Quản trị viên (`admin`) | Quản lý toàn bộ hệ thống | Quản lý tài khoản, khoa, ngành, lớp, sinh viên, môn học, học kỳ, lớp học phần, ghi danh, điểm, thông báo, báo cáo; xoá vĩnh viễn hồ sơ sinh viên. |
| Giáo vụ (`giao_vu`) | Quản lý nghiệp vụ đào tạo | Quản lý danh mục, hồ sơ sinh viên, lớp học phần, ghi danh, điểm (bao gồm mở khoá điểm), thông báo và báo cáo. |
| Giảng viên (`giang_vien`) | Giảng dạy và đánh giá | Xem các lớp được phân công, xem danh sách sinh viên, nhập điểm, chốt điểm lớp mình dạy, in bảng điểm và nhận thông báo. |
| Sinh viên (`sinh_vien`) | Theo dõi kết quả học tập | Xem bảng điểm, GPA, xếp loại của bản thân; nhận và đọc thông báo; xem bảng điều khiển cá nhân. |

- **Quản trị viên** có quyền cao nhất. Ngoài các chức năng quản lý danh mục và nghiệp vụ, quản trị viên còn quản lý tài khoản người dùng, khoá/mở khoá tài khoản, đặt lại mật khẩu và xoá vĩnh viễn hồ sơ sinh viên đã xoá mềm. Hệ thống không cho phép quản trị viên tự xoá, tự khoá hoặc tự đổi vai trò của chính mình để tránh mất quyền quản trị.

- **Giáo vụ** là người xử lý công việc hằng ngày: cập nhật danh mục, hồ sơ sinh viên, mở lớp, ghi danh, nhập hoặc hỗ trợ nhập điểm, mở khoá điểm khi cần sửa, gửi thông báo và in báo cáo. Giáo vụ không có quyền quản lý tài khoản và không được xoá vĩnh viễn hồ sơ sinh viên.

- **Giảng viên** chỉ nhìn thấy các lớp học phần có `giang_vien_id` trùng với tài khoản của mình. Giảng viên được nhập điểm, chốt điểm cho lớp mình dạy nhưng không được mở khoá điểm sau khi đã chốt; việc mở khoá chỉ do quản trị viên hoặc giáo vụ thực hiện.

- **Sinh viên** chỉ xem được dữ liệu của bản thân. Tài khoản sinh viên được liên kết với hồ sơ qua `nguoi_dung_id`; nếu tài khoản chưa liên kết hồ sơ, hệ thống thông báo để sinh viên liên hệ giáo vụ. Sinh viên không thể xem điểm của sinh viên khác hoặc truy cập các trang quản trị.

## 2.2. Sprint 1: Quản lý đăng nhập, phân quyền

### 2.2.1. Giới thiệu Sprint 1

Sprint 1 được thực hiện từ ngày 28/10/2026 đến ngày 4/11/2026 theo Product Backlog. Mục tiêu của sprint là xây dựng nền tảng xác thực và phân quyền cho toàn bộ hệ thống: người dùng đăng nhập bằng email và mật khẩu, hệ thống xác định vai trò và chỉ cho phép truy cập những chức năng tương ứng; quản trị viên có thể quản lý tài khoản; mỗi người dùng có thể xem và cập nhật hồ sơ cá nhân, đổi mật khẩu.

Các công việc chính trong Sprint 1 gồm: phân tích yêu cầu đăng nhập và bốn vai trò; thiết kế bảng lưu tài khoản; xây dựng màn hình đăng nhập, đăng xuất; cài đặt middleware kiểm tra vai trò; xây dựng chức năng quản lý tài khoản cho quản trị viên; xây dựng trang hồ sơ cá nhân và đổi mật khẩu; giới hạn số lần đăng nhập sai; kiểm thử các trường hợp đăng nhập đúng, sai mật khẩu, tài khoản bị khoá và truy cập trái quyền.

Kết quả của sprint là bốn vai trò có thể đăng nhập vào đúng màn hình của mình; các route quản trị được bảo vệ; người dùng không có quyền nhận lỗi 403; quản trị viên có thể tạo, sửa, khoá, mở khoá, đặt lại mật khẩu tài khoản nhưng không thể tự xoá hoặc tự khoá chính mình. Hình 2.1 mô tả biểu đồ ca sử dụng của Sprint 1.

> **Hình 2.1. Biểu đồ ca sử dụng Sprint 1**
>
> *[Chèn ảnh: biểu đồ ca sử dụng mô tả các ca Đăng nhập, Đăng xuất, Quản lý tài khoản, Đổi mật khẩu của Quản trị viên/Giáo vụ/Giảng viên/Sinh viên]*

### 2.2.2. Thiết kế dữ liệu người dùng

Để lưu trữ thông tin học phần như đã đề cập trong Chương 1, phần này sẽ tập trung trình bày chi tiết về thiết kế bảng dữ liệu nhằm đáp ứng yêu cầu lưu trữ và quản lý hiệu quả. Bảng dữ liệu được xây dựng dựa trên việc phân tích các thông tin học phần, bổ sung thêm một số thông tin cần thiết cho quá trình xây dựng phần mềm sau này (HP_ID). Các thông tin cụ thể về cấu trúc và nội dung của bảng dữ liệu lưu trữ thông tin học phần được mô tả chi tiết trong Bảng 2.1. (Mẫu, tự tìm hiểu và thêm vào)

**Mục đích:** Lưu tài khoản đăng nhập, vai trò và trạng thái hoạt động của người dùng  
**Tên bảng:** `nguoi_dung`  

**Bảng 2.3. Thiết kế bảng lưu tài khoản (`nguoi_dung`)**

| STT | Diễn giải | Tên trường | Kiểu dữ liệu | Mặc định | Ràng buộc | Ghi chú |
|:--:|---|---|---|---|---|---|
| 1 | ID tự động tăng | `id` | bigint unsigned | auto | PK | Khoá chính |
| 2 | Họ và tên | `ho_ten` | varchar(255) |  | NOT NULL | Tên hiển thị; validate tối đa 150 ký tự |
| 3 | Email đăng nhập | `email` | varchar(255) |  | UNIQUE, NOT NULL | Dùng làm tài khoản |
| 4 | Mật khẩu | `password` | varchar(255) |  | NOT NULL | Băm bcrypt bằng cast `hashed` |
| 5 | Vai trò | `vai_tro` | varchar(20) | `sinh_vien` | INDEX | `admin`, `giao_vu`, `giang_vien`, `sinh_vien` |
| 6 | Trạng thái | `trang_thai` | boolean | `true` | INDEX | `true`: hoạt động, `false`: bị khoá |
| 7 | Số điện thoại | `so_dien_thoai` | varchar(15) | NULL |  | Liên hệ |
| 8 | Ảnh đại diện | `anh_dai_dien` | varchar(255) | NULL |  | Đường dẫn ảnh |
| 9 | Đăng nhập cuối | `dang_nhap_cuoi_luc` | timestamp | NULL |  | Cập nhật sau mỗi lần đăng nhập |
| 10 | Ghi nhớ đăng nhập | `remember_token` | varchar(100) | NULL |  | Laravel quản lý |
| 11 | Xác thực email | `email_verified_at` | timestamp | NULL |  | Laravel quản lý |
| 12 | Ngày tạo | `created_at` | timestamp | NULL |  | Laravel quản lý |
| 13 | Ngày cập nhật | `updated_at` | timestamp | NULL |  | Laravel quản lý |

### 2.2.3. Quy trình đăng nhập và phân quyền

Quy trình đăng nhập được thiết kế theo hướng kiểm tra lần lượt: xác thực thông tin đăng nhập, kiểm tra trạng thái tài khoản, tạo phiên làm việc mới và chuyển người dùng đến bảng điều khiển. Nếu tài khoản bị khoá, hệ thống huỷ phiên và thông báo cho người dùng liên hệ quản trị viên. Chi tiết các bước như sau:

| Mục đích | Đăng nhập vào hệ thống |
|---|---|
| **Các bước thực hiện** | 1. Truy cập trang đăng nhập `/login`.<br>2. Nhập email và mật khẩu; có thể chọn “Ghi nhớ đăng nhập”.<br>3. Hệ thống kiểm tra giới hạn 5 lần đăng nhập mỗi phút theo email và IP.<br>4. Hệ thống gọi `Auth::attempt` để đối chiếu thông tin.<br>5. Nếu sai, hiển thị thông báo “Email hoặc mật khẩu không đúng”.<br>6. Nếu đúng, kiểm tra cột `trang_thai`; tài khoản bị khoá sẽ bị đăng xuất và thông báo.<br>7. Tài khoản hợp lệ được tạo session mới, cập nhật `dang_nhap_cuoi_luc` và chuyển đến `/dashboard`. |

| Mục đích | Kiểm soát quyền truy cập theo vai trò |
|---|---|
| **Các bước thực hiện** | 1. Các route trong `routes/web.php` được gắn middleware `auth`.<br>2. Nhóm route quản trị gắn thêm middleware `role:admin` hoặc `role:admin,giao_vu`.<br>3. Lớp `KiemTraVaiTro` so sánh `vai_tro` của người dùng với danh sách vai trò được phép.<br>4. Nếu không hợp lệ, hệ thống trả về lỗi 403 với thông báo “Bạn không có quyền truy cập chức năng này”.<br>5. Với từng lớp học phần, `LopHocPhanPolicy` kiểm tra thêm quyền xem, quản lý ghi danh và quản lý điểm; giảng viên chỉ được thao tác trên lớp mình dạy. |

| Mục đích | Quản lý tài khoản người dùng |
|---|---|
| **Các bước thực hiện** | 1. Quản trị viên vào mục “Người dùng”.<br>2. Tìm kiếm theo họ tên/email, lọc theo vai trò và trạng thái.<br>3. Chọn “Thêm mới” hoặc “Sửa” để cập nhật thông tin, vai trò, mật khẩu.<br>4. Chọn “Khoá/Mở khoá” để thay đổi trạng thái tài khoản.<br>5. Chọn “Reset” để đưa mật khẩu về giá trị mặc định trong `config/qlsv.php`.<br>6. Hệ thống chặn tự xoá, tự khoá, tự đổi vai trò của chính mình và chặn xoá tài khoản đã liên kết hồ sơ sinh viên. |

| Mục đích | Đổi mật khẩu cá nhân |
|---|---|
| **Các bước thực hiện** | 1. Người dùng vào mục “Hồ sơ”.<br>2. Nhập mật khẩu hiện tại, mật khẩu mới và xác nhận mật khẩu mới.<br>3. Hệ thống kiểm tra mật khẩu hiện tại và độ dài tối thiểu.<br>4. Lưu mật khẩu mới; mật khẩu được băm tự động nhờ cast `hashed`.<br>5. Người dùng đăng nhập lại bằng mật khẩu mới. |

### 2.2.4. Thiết kế quy trình nghiệp vụ

Quy trình đăng nhập bắt đầu khi người dùng gửi yêu cầu truy cập trang chủ. Hệ thống kiểm tra phiên đăng nhập: nếu chưa đăng nhập, chuyển đến trang `/login`; nếu đã đăng nhập, chuyển đến `/dashboard`. Tại trang đăng nhập, người dùng nhập email và mật khẩu; controller xác thực dữ liệu, gọi `Auth::attempt`, kiểm tra trạng thái tài khoản và tạo session mới. Sau khi đăng nhập thành công, mỗi yêu cầu tiếp theo đều đi qua middleware `auth` và middleware `role` trước khi đến controller tương ứng. Hình 2.2 mô tả biểu đồ tuần tự của quy trình này.

> **Hình 2.2. Biểu đồ tuần tự đăng nhập**
>
> *[Chèn ảnh: biểu đồ tuần tự mô tả Người dùng → Trình duyệt → DangNhapController → Auth → Cơ sở dữ liệu → Dashboard]*

### 2.2.5. Thiết kế giao diện đăng nhập và quản trị tài khoản

Giao diện đăng nhập được thiết kế theo dạng thẻ trắng đặt giữa nền tối chuyển sắc, gồm logo “SV”, tên hệ thống, ô nhập email, ô nhập mật khẩu, checkbox “Ghi nhớ đăng nhập” và nút “Đăng nhập”. Thông báo lỗi được hiển thị ngay phía trên biểu mẫu. Sau khi đăng nhập, giao diện chính gồm thanh bên trái chứa menu theo vai trò và thanh trên cùng chứa tên người dùng, vai trò, liên kết hộp thư, hồ sơ và nút đăng xuất. Hình 2.3 mô tả giao diện mẫu của màn hình đăng nhập.

> **Hình 2.3. Giao diện thiết kế màn hình đăng nhập**
>
> *[Chèn ảnh: thiết kế hoặc ảnh chụp màn hình đăng nhập]*

Màn hình quản lý tài khoản dành cho quản trị viên gồm ô tìm kiếm, bộ lọc vai trò/trạng thái, bảng danh sách người dùng và các nút thao tác. Biểu mẫu thêm/sửa tài khoản yêu cầu họ tên, email, vai trò, số điện thoại, mật khẩu và xác nhận mật khẩu. Các trạng thái thành công hoặc lỗi được hiển thị bằng thông báo màu xanh hoặc đỏ ở đầu trang.

## 2.3. Sprint 2: Quản lý khoa, ngành, lớp

### 2.3.1. Giới thiệu Sprint 2

Sprint 2 được thực hiện từ ngày 6/11/2026 đến ngày 8/11/2026 theo Product Backlog. Mục tiêu của sprint là xây dựng dữ liệu nền cho hệ thống: quản lý khoa, ngành, lớp hành chính và hồ sơ sinh viên. Đây là những dữ liệu mà các nghiệp vụ mở lớp, ghi danh, nhập điểm và thống kê đều phải tham chiếu đến, vì vậy các bảng cần được thiết kế chặt chẽ về khoá ngoại và ràng buộc duy nhất ngay từ đầu.

Các công việc chính gồm: phân tích cấu trúc dữ liệu khoa – ngành – lớp; tạo migration và model; xây dựng controller trừu tượng `DanhMucController` dùng chung cho các danh mục; cấu hình cột, nhãn, trường nhập và quy tắc kiểm tra riêng cho từng danh mục; xây dựng giao diện danh sách, biểu mẫu thêm/sửa; xây dựng chức năng quản lý hồ sơ sinh viên, ảnh đại diện, import/export CSV và thùng rác. Việc quản lý hồ sơ sinh viên được thực hiện trong cùng sprint vì mỗi sinh viên luôn thuộc một lớp hành chính và cần được ghi danh vào lớp học phần ở sprint tiếp theo.

Kết quả của sprint là hệ thống có đầy đủ danh mục khoa, ngành, lớp và hồ sơ sinh viên; các thao tác thêm, sửa, xoá, tìm kiếm hoạt động; dữ liệu được kiểm tra trùng mã, trùng tên trong cùng phạm vi; không thể xoá khoa/ngành/lớp khi còn dữ liệu con. Hình 2.4 mô tả biểu đồ ca sử dụng của nhóm chức năng quản lý khoa, ngành, lớp.

> **Hình 2.4. Biểu đồ ca sử dụng quản lý khoa, ngành, lớp**
>
> *[Chèn ảnh: biểu đồ ca sử dụng mô tả các ca Quản lý khoa, Quản lý ngành, Quản lý lớp hành chính, Quản lý sinh viên của Quản trị viên/Giáo vụ]*

### 2.3.2. Thiết kế dữ liệu khoa, ngành, lớp và sinh viên

(Mẫu như ở sprint 1)

**Mục đích:** Lưu thông tin khoa của trường  
**Tên bảng:** `khoa`  

**Bảng 2.4. Thiết kế bảng lưu khoa (`khoa`)**

| STT | Diễn giải | Tên trường | Kiểu dữ liệu | Mặc định | Ràng buộc | Ghi chú |
|:--:|---|---|---|---|---|---|
| 1 | ID tự động tăng | `id` | bigint unsigned | auto | PK | Khoá chính |
| 2 | Mã khoa | `ma_khoa` | varchar(20) |  | UNIQUE, NOT NULL | Ví dụ: CNTT |
| 3 | Tên khoa | `ten_khoa` | varchar(150) |  | NOT NULL, INDEX | Ví dụ: Công nghệ thông tin |
| 4 | Trưởng khoa | `truong_khoa` | varchar(150) | NULL |  | Họ tên trưởng khoa |
| 5 | Điện thoại | `dien_thoai` | varchar(15) | NULL |  | Liên hệ |
| 6 | Email | `email` | varchar(150) | NULL |  | Email khoa |
| 7 | Địa chỉ | `dia_chi` | text | NULL |  | Địa chỉ văn phòng |
| 8 | Ngày tạo | `created_at` | timestamp | NULL |  | Laravel quản lý |
| 9 | Ngày cập nhật | `updated_at` | timestamp | NULL |  | Laravel quản lý |

**Mục đích:** Lưu thông tin ngành đào tạo thuộc khoa  
**Tên bảng:** `nganh`  

**Bảng 2.5. Thiết kế bảng lưu ngành (`nganh`)**

| STT | Diễn giải | Tên trường | Kiểu dữ liệu | Mặc định | Ràng buộc | Ghi chú |
|:--:|---|---|---|---|---|---|
| 1 | ID tự động tăng | `id` | bigint unsigned | auto | PK | Khoá chính |
| 2 | Khoa trực thuộc | `khoa_id` | bigint unsigned |  | FK → `khoa.id`, RESTRICT | Khoá ngoại |
| 3 | Mã ngành | `ma_nganh` | varchar(20) |  | UNIQUE, NOT NULL | Ví dụ: KTPM |
| 4 | Tên ngành | `ten_nganh` | varchar(150) |  | NOT NULL | Không trùng trong cùng khoa |
| 5 | Số năm đào tạo | `so_nam_dao_tao` | tinyint unsigned | 4 | 1–6 | Thời gian đào tạo |
| 6 | Ngày tạo | `created_at` | timestamp | NULL |  | Laravel quản lý |
| 7 | Ngày cập nhật | `updated_at` | timestamp | NULL |  | Laravel quản lý |

Bảng `nganh` có ràng buộc duy nhất trên cặp `(khoa_id, ten_nganh)` để tránh hai ngành cùng tên trong một khoa. Bảng `khoa` có quan hệ một - nhiều với `nganh` và `mon_hoc`, quan hệ một - nhiều gián tiếp với `lop` thông qua `nganh`.

**Mục đích:** Lưu thông tin lớp hành chính  
**Tên bảng:** `lop`  

**Bảng 2.6. Thiết kế bảng lưu lớp hành chính (`lop`)**

| STT | Diễn giải | Tên trường | Kiểu dữ liệu | Mặc định | Ràng buộc | Ghi chú |
|:--:|---|---|---|---|---|---|
| 1 | ID tự động tăng | `id` | bigint unsigned | auto | PK | Khoá chính |
| 2 | Ngành trực thuộc | `nganh_id` | bigint unsigned |  | FK → `nganh.id`, RESTRICT | Khoá ngoại |
| 3 | Mã lớp | `ma_lop` | varchar(30) |  | UNIQUE, NOT NULL | Ví dụ: CNTT-K23-A |
| 4 | Tên lớp | `ten_lop` | varchar(150) |  | NOT NULL | Tên hiển thị |
| 5 | Niên khoá | `khoa_hoc` | smallint unsigned |  | NOT NULL, 2000–2100 | Năm nhập học |
| 6 | Giáo viên chủ nhiệm | `giao_vien_chu_nhiem_id` | bigint unsigned | NULL | FK → `nguoi_dung.id`, SET NULL | Chỉ chọn giảng viên |
| 7 | Ngày tạo | `created_at` | timestamp | NULL |  | Laravel quản lý |
| 8 | Ngày cập nhật | `updated_at` | timestamp | NULL |  | Laravel quản lý |

Bảng `lop` có chỉ mục trên cặp `(nganh_id, khoa_hoc)` để tăng tốc truy vấn danh sách lớp theo ngành và niên khoá. Giáo viên chủ nhiệm được chọn từ bảng `nguoi_dung` với điều kiện vai trò là `giang_vien`.

**Mục đích:** Lưu hồ sơ sinh viên  
**Tên bảng:** `sinh_vien`  

**Bảng 2.7. Thiết kế bảng lưu sinh viên (`sinh_vien`)**

| STT | Diễn giải | Tên trường | Kiểu dữ liệu | Mặc định | Ràng buộc | Ghi chú |
|:--:|---|---|---|---|---|---|
| 1 | ID tự động tăng | `id` | bigint unsigned | auto | PK | Khoá chính |
| 2 | Tài khoản đăng nhập | `nguoi_dung_id` | bigint unsigned | NULL | UNIQUE, FK → `nguoi_dung.id`, SET NULL | Một tài khoản gắn một hồ sơ |
| 3 | Mã sinh viên | `ma_sv` | varchar(20) |  | UNIQUE, NOT NULL | Không trùng kể cả hồ sơ đã xoá mềm |
| 4 | Họ và tên | `ho_ten` | varchar(150) |  | NOT NULL, INDEX | Tên sinh viên |
| 5 | Ngày sinh | `ngay_sinh` | date |  | NOT NULL | Phải trước ngày hiện tại |
| 6 | Giới tính | `gioi_tinh` | varchar(10) | `nam` | NOT NULL | `nam`, `nu`, `khac` |
| 7 | Lớp hành chính | `lop_id` | bigint unsigned |  | FK → `lop.id`, RESTRICT | Khoá ngoại |
| 8 | Email | `email` | varchar(150) | NULL | INDEX | Dùng tạo tài khoản |
| 9 | Số điện thoại | `sdt` | varchar(15) | NULL |  | Liên hệ |
| 10 | CCCD | `cccd` | varchar(20) | NULL | UNIQUE | Có thể để trống |
| 11 | Địa chỉ | `dia_chi` | text | NULL |  | Địa chỉ thường trú |
| 12 | Ảnh đại diện | `anh` | varchar(255) | NULL |  | Lưu trong `storage/app/public/students` |
| 13 | Trạng thái | `trang_thai` | varchar(20) | `dang_hoc` |  | `dang_hoc`, `bao_luu`, `tot_nghiep`, `thoi_hoc` |
| 14 | Ngày nhập học | `ngay_nhap_hoc` | date | NULL |  | Ngày vào trường |
| 15 | Ghi chú | `ghi_chu` | text | NULL |  | Thông tin thêm |
| 16 | Ngày tạo | `created_at` | timestamp | NULL |  | Laravel quản lý |
| 17 | Ngày cập nhật | `updated_at` | timestamp | NULL |  | Laravel quản lý |
| 18 | Ngày xoá mềm | `deleted_at` | timestamp | NULL |  | Laravel SoftDeletes |

### 2.3.3. Quy trình quản lý khoa, ngành, lớp và sinh viên

Năm danh mục khoa, ngành, lớp, môn học và học kỳ có cùng các thao tác thêm mới, chỉnh sửa, xoá và tìm kiếm, nên được hiện thực bằng một controller trừu tượng `DanhMucController`. Mỗi danh mục chỉ cần khai báo model, cấu hình cột hiển thị, trường nhập, bộ lọc và quy tắc kiểm tra riêng. Nhờ đó, giao diện và logic xử lý được dùng chung, giảm lặp code và đảm bảo trải nghiệm nhất quán.

| Mục đích | Thêm mới khoa |
|---|---|
| **Các bước thực hiện** | 1. Đăng nhập bằng tài khoản quản trị viên hoặc giáo vụ.<br>2. Vào mục “Danh mục → Khoa”.<br>3. Chọn “+ Thêm mới”.<br>4. Nhập mã khoa, tên khoa, trưởng khoa, điện thoại, email, địa chỉ.<br>5. Nhấn “Lưu”; hệ thống kiểm tra dữ liệu và mã khoa duy nhất.<br>6. Bản ghi mới được thêm vào bảng `khoa` và hiển thị trong danh sách. |

| Mục đích | Sửa thông tin khoa |
|---|---|
| **Các bước thực hiện** | 1. Vào danh sách khoa, chọn “Sửa” tại dòng cần sửa.<br>2. Biểu mẫu hiển thị dữ liệu hiện có.<br>3. Cập nhật các trường cần thiết.<br>4. Nhấn “Lưu”; hệ thống kiểm tra và cập nhật vào cơ sở dữ liệu.<br>5. Danh sách khoa được làm mới với thông tin vừa sửa. |

| Mục đích | Xoá khoa |
|---|---|
| **Các bước thực hiện** | 1. Trong danh sách khoa, chọn “Xoá” tại dòng cần xoá.<br>2. Hệ thống hiển thị hộp thoại xác nhận.<br>3. Nếu khoa còn ngành hoặc môn học trực thuộc, khoá ngoại `restrict` sẽ chặn thao tác và hệ thống thông báo không thể xoá.<br>4. Nếu không còn dữ liệu con, bản ghi được xoá và danh sách được cập nhật. |

Quy trình quản lý ngành và lớp tương tự, trong đó ngành yêu cầu chọn khoa và kiểm tra trùng tên trong cùng khoa; lớp yêu cầu chọn ngành, nhập niên khoá và có thể chọn giáo viên chủ nhiệm. Quy trình quản lý sinh viên gồm thêm mới, sửa, xoá mềm, khôi phục, xoá vĩnh viễn và import CSV. Khi thêm sinh viên, người dùng có thể tick “Tạo tài khoản đăng nhập”; hệ thống kiểm tra email, tạo tài khoản vai trò `sinh_vien` với mật khẩu mặc định và liên kết vào hồ sơ.

| Mục đích | Import danh sách sinh viên từ CSV |
|---|---|
| **Các bước thực hiện** | 1. Vào “Sinh viên → Import CSV”.<br>2. Tải file mẫu để lấy đúng tên cột: `ma_sv`, `ho_ten`, `ngay_sinh`, `gioi_tinh`, `ma_lop`, `email`, `sdt`, `cccd`, `dia_chi`.<br>3. Chọn file CSV và nhấn “Import”.<br>4. Hệ thống kiểm tra cột bắt buộc, mã lớp, mã sinh viên trùng trong file và các quy tắc dữ liệu.<br>5. Dòng hợp lệ được thêm vào bảng `sinh_vien`; dòng lỗi được liệt kê kèm số dòng để người dùng sửa.<br>6. Hệ thống thông báo số dòng thành công và số dòng lỗi. |

### 2.3.4. Thiết kế quy trình nghiệp vụ

Quy trình thêm mới một khoa bắt đầu khi người dùng mở biểu mẫu và gửi dữ liệu. Controller validate dữ liệu theo cấu hình của danh mục, sau đó gọi model để tạo bản ghi. Nếu dữ liệu hợp lệ, hệ thống chuyển hướng về danh sách kèm thông báo thành công; nếu không hợp lệ, biểu mẫu được hiển thị lại cùng thông báo lỗi và dữ liệu cũ. Quy trình xoá kiểm tra ràng buộc khoá ngoại trước khi xoá và bắt ngoại lệ `QueryException` để hiển thị thông báo thân thiện. Hình 2.5 mô tả biểu đồ tuần tự của quy trình thêm mới khoa.

> **Hình 2.5. Biểu đồ tuần tự thêm mới khoa**
>
> *[Chèn ảnh: biểu đồ tuần tự mô tả Người dùng → Biểu mẫu khoa → KhoaController → Model Khoa → Cơ sở dữ liệu]*

### 2.3.5. Thiết kế giao diện quản lý khoa, ngành, lớp và sinh viên

Giao diện danh mục gồm tiêu đề, số lượng bản ghi, nút “+ Thêm mới”, ô tìm kiếm, các bộ lọc và bảng dữ liệu. Bảng có các cột theo cấu hình của từng danh mục, cột “Thao tác” chứa nút “Sửa” và “Xoá”. Danh sách được phân trang 15 bản ghi mỗi trang và giữ lại điều kiện lọc khi chuyển trang. Hình 2.6 mô tả giao diện mẫu của danh mục khoa.

> **Hình 2.6. Giao diện thiết kế danh mục khoa**
>
> *[Chèn ảnh: ảnh chụp màn hình danh mục khoa]*

Giao diện sinh viên có thêm các bộ lọc theo khoa, ngành, lớp, giới tính và trạng thái; các nút “Import CSV”, “Xuất Excel/CSV”, “Thùng rác” và “+ Thêm sinh viên”. Biểu mẫu sinh viên gồm thông tin cá nhân, lớp, ảnh đại diện, trạng thái, ngày nhập học, ghi chú và tuỳ chọn tạo tài khoản đăng nhập. Màn hình thùng rác hiển thị các hồ sơ đã xoá mềm với nút “Khôi phục”; nút “Xoá vĩnh viễn” chỉ hiển thị với quản trị viên.

## 2.4. Sprint 2 (tiếp): Quản lý lớp học phần

### 2.4.1. Giới thiệu Sprint 2 (tiếp)

Thẻ “[Sprint 2] Quản lý lớp học phần” được thực hiện từ ngày 9/11/2026 đến ngày 10/11/2026. Mục tiêu của sprint là mở lớp học phần từ môn học, học kỳ và giảng viên; quản lý phòng học, lịch học, sĩ số tối đa và trạng thái lớp; ghi danh sinh viên vào lớp và kiểm soát các ràng buộc về trùng lặp, sĩ số và trạng thái chốt điểm.

Các công việc chính gồm: thiết kế bảng `lop_hoc_phan` và `ghi_danh`; xây dựng màn hình danh sách, biểu mẫu mở lớp, màn hình chi tiết lớp; xây dựng chức năng ghi danh và rút sinh viên; phân quyền xem lớp cho giảng viên; kiểm thử các trường hợp vượt sĩ số, ghi danh trùng và rút sinh viên đã chốt điểm. Kết quả là quản trị viên và giáo vụ có thể mở lớp, ghi danh; giảng viên chỉ thấy lớp mình dạy; danh sách lớp hiển thị đúng sĩ số hiện tại trên sĩ số tối đa. Hình 2.7 mô tả biểu đồ ca sử dụng của nhóm chức năng lớp học phần và ghi danh.

> **Hình 2.7. Biểu đồ ca sử dụng lớp học phần và ghi danh**
>
> *[Chèn ảnh: biểu đồ ca sử dụng mô tả các ca Mở lớp học phần, Ghi danh, Rút sinh viên, Xem lớp của Quản trị viên/Giáo vụ/Giảng viên]*

### 2.4.2. Thiết kế dữ liệu lớp học phần và ghi danh

Bảng `lop_hoc_phan` lưu thông tin một lớp mở cho một môn học trong một học kỳ, do một giảng viên phụ trách. Bảng `ghi_danh` là bảng trung gian nối sinh viên với lớp học phần, đồng thời lưu trạng thái đăng ký và số lần học. Mỗi bản ghi trong `ghi_danh` có tối đa một bộ điểm trong bảng `diem`.

**Mục đích:** Lưu thông tin lớp học phần được mở trong học kỳ  
**Tên bảng:** `lop_hoc_phan`  

**Bảng 2.8. Thiết kế bảng lưu lớp học phần (`lop_hoc_phan`)**

| STT | Diễn giải | Tên trường | Kiểu dữ liệu | Mặc định | Ràng buộc | Ghi chú |
|:--:|---|---|---|---|---|---|
| 1 | ID tự động tăng | `id` | bigint unsigned | auto | PK | Khoá chính |
| 2 | Mã lớp học phần | `ma_lhp` | varchar(30) |  | UNIQUE, NOT NULL | Ví dụ: LHP-LTW-01 |
| 3 | Môn học | `mon_hoc_id` | bigint unsigned |  | FK → `mon_hoc.id`, RESTRICT | Khoá ngoại |
| 4 | Học kỳ | `hoc_ky_id` | bigint unsigned |  | FK → `hoc_ky.id`, RESTRICT | Khoá ngoại |
| 5 | Giảng viên | `giang_vien_id` | bigint unsigned | NULL | FK → `nguoi_dung.id`, SET NULL | Chỉ chọn vai trò giảng viên |
| 6 | Phòng học | `phong_hoc` | varchar(30) | NULL |  | Ví dụ: A2-301 |
| 7 | Lịch học | `lich_hoc` | varchar(100) | NULL |  | Ví dụ: Thứ 2, 7h30–9h30 |
| 8 | Sĩ số tối đa | `so_sv_toi_da` | smallint unsigned | 50 | 1–200 | Dùng kiểm tra ghi danh |
| 9 | Trạng thái | `trang_thai` | varchar(20) | `mo` |  | `mo`, `dong`, `ket_thuc` |
| 10 | Ghi chú | `ghi_chu` | text | NULL |  | Thông tin thêm |
| 11 | Ngày tạo | `created_at` | timestamp | NULL |  | Laravel quản lý |
| 12 | Ngày cập nhật | `updated_at` | timestamp | NULL |  | Laravel quản lý |

**Mục đích:** Lưu thông tin ghi danh sinh viên vào lớp học phần  
**Tên bảng:** `ghi_danh`  

**Bảng 2.9. Thiết kế bảng ghi danh (`ghi_danh`)**

| STT | Diễn giải | Tên trường | Kiểu dữ liệu | Mặc định | Ràng buộc | Ghi chú |
|:--:|---|---|---|---|---|---|
| 1 | ID tự động tăng | `id` | bigint unsigned | auto | PK | Khoá chính |
| 2 | Sinh viên | `sinh_vien_id` | bigint unsigned |  | FK → `sinh_vien.id`, CASCADE | Xoá sinh viên thì xoá ghi danh |
| 3 | Lớp học phần | `lop_hoc_phan_id` | bigint unsigned |  | FK → `lop_hoc_phan.id`, CASCADE | Xoá lớp thì xoá ghi danh |
| 4 | Trạng thái đăng ký | `trang_thai` | varchar(20) | `dang_hoc` |  | `dang_hoc`, `du_thi`, `hoc_lai`, `rut` |
| 5 | Lần học | `lan_hoc` | tinyint unsigned | 1 |  | Phân biệt học lại |
| 6 | Ngày tạo | `created_at` | timestamp | NULL |  | Laravel quản lý |
| 7 | Ngày cập nhật | `updated_at` | timestamp | NULL |  | Laravel quản lý |

### 2.4.3. Quy trình quản lý lớp học phần và ghi danh

Quy trình mở lớp học phần yêu cầu chọn môn học, học kỳ và giảng viên đã tồn tại trong hệ thống; mã lớp học phần phải duy nhất; sĩ số tối đa nằm trong khoảng 1–200. Khi sửa lớp, hệ thống kiểm tra mã lớp không trùng với lớp khác. Khi xoá lớp, hệ thống chặn nếu lớp đã có sinh viên ghi danh hoặc có dữ liệu liên quan.

| Mục đích | Mở lớp học phần |
|---|---|
| **Các bước thực hiện** | 1. Đăng nhập bằng tài khoản quản trị viên hoặc giáo vụ.<br>2. Vào mục “Lớp học phần”, chọn “+ Mở lớp học phần”.<br>3. Nhập mã lớp, chọn môn học, học kỳ, giảng viên; nhập phòng học, lịch học, sĩ số tối đa, trạng thái và ghi chú.<br>4. Nhấn “Lưu”; hệ thống kiểm tra mã lớp duy nhất, môn học/học kỳ tồn tại và giảng viên có vai trò `giang_vien`.<br>5. Lớp mới được thêm vào bảng `lop_hoc_phan` và hiển thị trong danh sách. |

| Mục đích | Ghi danh sinh viên vào lớp học phần |
|---|---|
| **Các bước thực hiện** | 1. Mở chi tiết lớp học phần cần ghi danh.<br>2. Chọn “+ Ghi danh”; hệ thống hiển thị danh sách sinh viên chưa có trong lớp.<br>3. Tick chọn một hoặc nhiều sinh viên và nhấn “Ghi danh”.<br>4. Hệ thống kiểm tra số sinh viên hiện tại so với `so_sv_toi_da`; nếu vượt quá, thông báo số chỗ còn trống và không ghi danh.<br>5. Nếu hợp lệ, hệ thống tạo bản ghi trong `ghi_danh` với trạng thái `dang_hoc`, số lần học bằng 1.<br>6. Danh sách sinh viên của lớp và sĩ số được cập nhật. |

| Mục đích | Rút sinh viên khỏi lớp học phần |
|---|---|
| **Các bước thực hiện** | 1. Mở chi tiết lớp học phần.<br>2. Tại dòng sinh viên cần rút, chọn “Rút” và xác nhận.<br>3. Hệ thống kiểm tra bộ điểm của sinh viên; nếu đã chốt điểm (`khoa_luc` khác NULL), thao tác bị chặn.<br>4. Nếu chưa chốt, bản ghi `ghi_danh` được xoá và sĩ số được cập nhật. |

| Mục đích | Chốt điểm lớp học phần |
|---|---|
| **Các bước thực hiện** | 1. Vào màn hình “Nhập điểm” của lớp.<br>2. Nhập điểm quá trình và điểm thi cho từng sinh viên, nhấn “Lưu điểm & tính lại”.<br>3. Kiểm tra kết quả tự tính và chọn “Chốt điểm”.<br>4. Hệ thống tạo bộ điểm rỗng cho sinh viên chưa có điểm, sau đó cập nhật `khoa_luc = now()` cho toàn bộ ghi danh của lớp.<br>5. Lớp chuyển sang trạng thái chỉ đọc; muốn sửa phải được quản trị viên hoặc giáo vụ mở khoá. |

### 2.4.4. Thiết kế quy trình nghiệp vụ

Quy trình ghi danh bắt đầu khi người dùng chọn sinh viên từ danh sách chưa thuộc lớp. Controller kiểm tra quyền `manageEnrollments`, validate mảng `student_ids`, đếm số sinh viên hiện tại theo trạng thái khác `rut`, tính số chỗ còn trống và so sánh với số sinh viên được chọn. Nếu hợp lệ, hệ thống dùng `firstOrCreate` để tránh ghi danh trùng, sau đó chuyển về trang chi tiết lớp kèm thông báo. Hình 2.8 mô tả biểu đồ tuần tự của quy trình ghi danh.

> **Hình 2.8. Biểu đồ tuần tự ghi danh sinh viên**
>
> *[Chèn ảnh: biểu đồ tuần tự mô tả Người dùng → Biểu mẫu ghi danh → GhiDanhController → Model GhiDanh → Cơ sở dữ liệu]*

### 2.4.5. Thiết kế giao diện quản lý lớp học phần

Giao diện danh sách lớp học phần gồm ô tìm kiếm theo mã lớp hoặc tên môn, bộ lọc học kỳ, môn học, trạng thái và bảng gồm các cột: mã lớp HP, môn học, học kỳ, giảng viên, sĩ số, trạng thái, thao tác. Sĩ số được hiển thị dưới dạng “hiện tại/sĩ số tối đa”. Mỗi dòng có các nút “Xem”, “Điểm”, “Sửa” (với quản trị viên và giáo vụ).

Màn hình chi tiết lớp gồm bốn thẻ thông tin: môn học và số tín chỉ, học kỳ và năm học, giảng viên – phòng học – lịch học, sĩ số và trạng thái. Bên dưới là bảng danh sách sinh viên với điểm quá trình, điểm thi, điểm trung bình, điểm chữ và trạng thái chốt điểm. Các nút “+ Ghi danh”, “Nhập điểm”, “In / PDF” được hiển thị theo quyền. Hình 2.9 mô tả giao diện mẫu của màn hình chi tiết lớp học phần.

> **Hình 2.9. Giao diện thiết kế chi tiết lớp học phần**
>
> *[Chèn ảnh: ảnh chụp màn hình chi tiết lớp học phần]*

Màn hình ghi danh hiển thị thông tin lớp, số chỗ còn trống và danh sách sinh viên chưa thuộc lớp dưới dạng bảng có checkbox. Người dùng có thể chọn nhiều sinh viên cùng lúc; hệ thống kiểm tra tổng số được chọn trước khi lưu để tránh vượt sĩ số.

## 2.5. Sprint 3: Quản lý môn học, học kỳ

### 2.5.1. Giới thiệu Sprint 3

Thẻ “[Sprint 3] Quản lý môn học, học kỳ” tiếp tục hoàn thiện dữ liệu nền phục vụ mở lớp học phần. Thời gian của sprint chưa được ghi trên Product Backlog tại thời điểm chụp ảnh; theo thứ tự công việc, sprint được thực hiện sau khi hoàn thành Sprint 2 và trước Sprint 4. Mục tiêu là quản lý danh mục môn học với số tín chỉ, loại môn, số tiết lý thuyết/thực hành và quản lý các học kỳ trong năm học.

Các công việc chính gồm: thiết kế bảng `mon_hoc` và `hoc_ky`; cấu hình danh mục môn học trong `DanhMucController`; xây dựng bộ lọc theo khoa và loại môn; kiểm tra trùng mã môn, số tín chỉ trong khoảng 1–6; kiểm tra học kỳ trùng số kỳ trong cùng năm học và ngày kết thúc phải sau ngày bắt đầu; kiểm thử các trường hợp dữ liệu không hợp lệ.

Kết quả của sprint là danh mục môn học và học kỳ đầy đủ, làm cơ sở để mở lớp học phần ở Sprint 2 (tiếp) và tính điểm ở Sprint 4. Việc xoá môn học hoặc học kỳ đã được tham chiếu bởi lớp học phần sẽ bị chặn bởi khoá ngoại `restrict`.

### 2.5.2. Thiết kế dữ liệu môn học và học kỳ

Bảng `mon_hoc` lưu thông tin môn học thuộc một khoa (có thể để trống nếu là môn dùng chung). Bảng `hoc_ky` lưu tên kỳ, số kỳ, năm học và khoảng thời gian của kỳ. Hai bảng này cùng với bảng `lop_hoc_phan` tạo thành bộ ba quyết định một lớp học phần được mở khi nào, cho môn nào và trong học kỳ nào.

**Mục đích:** Lưu thông tin môn học  
**Tên bảng:** `mon_hoc`  

**Bảng 2.10. Thiết kế bảng môn học (`mon_hoc`)**

| STT | Diễn giải | Tên trường | Kiểu dữ liệu | Mặc định | Ràng buộc | Ghi chú |
|:--:|---|---|---|---|---|---|
| 1 | ID tự động tăng | `id` | bigint unsigned | auto | PK | Khoá chính |
| 2 | Khoa quản lý | `khoa_id` | bigint unsigned | NULL | FK → `khoa.id`, SET NULL | Có thể là môn chung |
| 3 | Mã môn học | `ma_mh` | varchar(20) |  | UNIQUE, NOT NULL | Ví dụ: LTW |
| 4 | Tên môn học | `ten_mh` | varchar(150) |  | NOT NULL | Tên đầy đủ |
| 5 | Số tín chỉ | `so_tin_chi` | tinyint unsigned | 3 | 1–6 | Dùng tính GPA |
| 6 | Loại môn | `loai_mh` | varchar(20) | `bat_buoc` |  | `bat_buoc`, `tu_chon` |
| 7 | Số tiết lý thuyết | `so_tiet_ly_thuyet` | tinyint unsigned | NULL | 0–200 | Có thể để trống |
| 8 | Số tiết thực hành | `so_tiet_thuc_hanh` | tinyint unsigned | NULL | 0–200 | Có thể để trống |
| 9 | Ngày tạo | `created_at` | timestamp | NULL |  | Laravel quản lý |
| 10 | Ngày cập nhật | `updated_at` | timestamp | NULL |  | Laravel quản lý |

**Mục đích:** Lưu thông tin học kỳ  
**Tên bảng:** `hoc_ky`  

**Bảng 2.11. Thiết kế bảng học kỳ (`hoc_ky`)**

| STT | Diễn giải | Tên trường | Kiểu dữ liệu | Mặc định | Ràng buộc | Ghi chú |
|:--:|---|---|---|---|---|---|
| 1 | ID tự động tăng | `id` | bigint unsigned | auto | PK | Khoá chính |
| 2 | Tên học kỳ | `ten_hoc_ky` | varchar(20) |  | NOT NULL | `HK1`, `HK2`, `HK Hè` |
| 3 | Số học kỳ | `hoc_ky_so` | tinyint unsigned |  | 1–3 | Duy nhất trong mỗi năm học |
| 4 | Năm học | `nam_hoc` | varchar(9) |  | NOT NULL | Định dạng `YYYY-YYYY` |
| 5 | Ngày bắt đầu | `ngay_bat_dau` | date |  | NOT NULL | Ngày khai giảng |
| 6 | Ngày kết thúc | `ngay_ket_thuc` | date |  | NOT NULL, sau ngày bắt đầu | Ngày kết thúc kỳ |
| 7 | Ngày tạo | `created_at` | timestamp | NULL |  | Laravel quản lý |
| 8 | Ngày cập nhật | `updated_at` | timestamp | NULL |  | Laravel quản lý |


### 2.5.3. Quy trình quản lý môn học và học kỳ

Quy trình quản lý môn học và học kỳ sử dụng chung `DanhMucController`, nhưng có quy tắc kiểm tra riêng. Môn học yêu cầu mã môn duy nhất, số tín chỉ từ 1 đến 6 và loại môn thuộc enum `LoaiMonHoc`. Học kỳ yêu cầu tên kỳ thuộc `HK1`, `HK2`, `HK Hè`; số kỳ thuộc 1–3; năm học đúng định dạng; ngày kết thúc sau ngày bắt đầu và số kỳ không trùng trong cùng năm học.

| Mục đích | Thêm mới môn học |
|---|---|
| **Các bước thực hiện** | 1. Vào “Danh mục → Môn học”.<br>2. Chọn “+ Thêm mới”.<br>3. Nhập mã môn, tên môn, chọn khoa, nhập số tín chỉ, loại môn, số tiết lý thuyết/thực hành.<br>4. Nhấn “Lưu”; hệ thống kiểm tra mã môn duy nhất, số tín chỉ 1–6 và loại môn hợp lệ.<br>5. Môn học mới được thêm vào bảng `mon_hoc` và hiển thị trong danh sách. |

| Mục đích | Thêm mới học kỳ |
|---|---|
| **Các bước thực hiện** | 1. Vào “Danh mục → Học kỳ”.<br>2. Chọn “+ Thêm mới”.<br>3. Chọn tên kỳ, số kỳ, nhập năm học, chọn ngày bắt đầu và ngày kết thúc.<br>4. Nhấn “Lưu”; hệ thống kiểm tra định dạng năm học, thứ tự ngày và tính duy nhất của số kỳ trong năm học.<br>5. Học kỳ mới được thêm vào bảng `hoc_ky` và hiển thị trong danh sách. |

| Mục đích | Sửa hoặc xoá môn học, học kỳ |
|---|---|
| **Các bước thực hiện** | 1. Trong danh sách, chọn “Sửa” hoặc “Xoá” tại dòng tương ứng.<br>2. Với thao tác sửa, cập nhật thông tin và nhấn “Lưu”; hệ thống kiểm tra lại các quy tắc.<br>3. Với thao tác xoá, hệ thống hiển thị hộp thoại xác nhận.<br>4. Nếu môn học hoặc học kỳ đang được lớp học phần tham chiếu, khoá ngoại `restrict` chặn xoá và hệ thống thông báo.<br>5. Nếu hợp lệ, bản ghi bị xoá và danh sách được cập nhật. |

### 2.5.4. Thiết kế quy trình nghiệp vụ

Quy trình thêm môn học bắt đầu khi người dùng gửi biểu mẫu. Controller validate dữ liệu theo cấu hình của `MonHocController`: mã môn bắt buộc và duy nhất, tên môn bắt buộc, khoa có thể để trống, số tín chỉ từ 1 đến 6, loại môn thuộc enum, số tiết từ 0 đến 200. Nếu hợp lệ, model `MonHoc` tạo bản ghi và chuyển hướng về danh sách. Quy trình thêm học kỳ tương tự, nhưng kiểm tra thêm tính duy nhất của cặp năm học – số kỳ và thứ tự ngày. Hình 2.10 mô tả biểu đồ ca sử dụng của nhóm chức năng này.

> **Hình 2.10. Biểu đồ ca sử dụng môn học, học kỳ**
>
> *[Chèn ảnh: biểu đồ ca sử dụng mô tả các ca Quản lý môn học, Quản lý học kỳ của Quản trị viên/Giáo vụ]*

### 2.5.5. Thiết kế giao diện quản lý môn học, học kỳ

Giao diện danh mục môn học gồm ô tìm kiếm theo mã hoặc tên môn, bộ lọc theo khoa và loại môn, bảng gồm các cột: mã môn, tên môn, khoa, số tín chỉ, loại môn và thao tác. Biểu mẫu môn học gồm các trường mã môn, tên môn, khoa, số tín chỉ, loại môn, số tiết lý thuyết và số tiết thực hành; trường số tín chỉ mặc định là 3 và giới hạn 1–6.

Giao diện danh mục học kỳ gồm ô tìm kiếm theo tên kỳ hoặc năm học, bảng gồm các cột: học kỳ, số kỳ, năm học, ngày bắt đầu, ngày kết thúc và thao tác. Ngày được hiển thị theo định dạng `dd/mm/yyyy`. Hình 2.11 mô tả giao diện mẫu của danh mục môn học.

> **Hình 2.11. Giao diện thiết kế danh mục môn học**
>
> *[Chèn ảnh: ảnh chụp màn hình danh mục môn học]*

## 2.6. Sprint 4: Quản lý điểm, thông báo

### 2.6.1. Giới thiệu Sprint 4

Thẻ “[Sprint 4] Quản lý điểm, thông báo” tập trung vào nghiệp vụ đánh giá kết quả học tập và trao đổi thông tin trong hệ thống. Thời gian của sprint chưa được ghi trên Product Backlog tại thời điểm chụp ảnh. Mục tiêu là cho phép giảng viên, giáo vụ nhập điểm quá trình và điểm thi; hệ thống tự động tính điểm trung bình, điểm chữ, điểm hệ 4 và trạng thái đạt/không đạt; chốt điểm để khoá sửa; cho phép quản trị viên/giáo vụ mở khoá; gửi thông báo theo nhiều đối tượng và theo dõi trạng thái đã đọc.

Các công việc chính gồm: thiết kế bảng `diem`, `thong_bao`, `thong_bao_nguoi_dung`; xây dựng `DiemService` tính điểm theo trọng số và bảng quy đổi; xây dựng màn hình nhập điểm, chốt điểm, mở khoá; xây dựng cổng sinh viên xem điểm và GPA; xây dựng chức năng soạn thông báo, xác định người nhận, hộp thư và đánh dấu đã đọc; kiểm thử các trường hợp điểm biên, chốt điểm và phân quyền.

Kết quả của sprint là điểm được tính tự động và nhất quán, không phụ thuộc vào công thức thủ công; lớp đã chốt điểm không thể sửa nếu chưa mở khoá; sinh viên xem được bảng điểm và GPA của mình; thông báo đến đúng người nhận và có trạng thái đọc rõ ràng. Hình 2.12 mô tả biểu đồ ca sử dụng của nhóm chức năng nhập điểm.

> **Hình 2.12. Biểu đồ ca sử dụng nhập điểm**
>
> *[Chèn ảnh: biểu đồ ca sử dụng mô tả các ca Nhập điểm, Chốt điểm, Mở khoá điểm, Xem điểm của Giảng viên/Giáo vụ/Quản trị viên/Sinh viên]*

### 2.6.2. Thiết kế dữ liệu điểm và thông báo

Bảng `diem` lưu kết quả của một ghi danh, bao gồm điểm quá trình, điểm thi, các giá trị tự tính và thời điểm chốt điểm. Bảng `thong_bao` lưu nội dung thông báo và đối tượng nhận; bảng `thong_bao_nguoi_dung` lưu danh sách người nhận thực tế cùng trạng thái đã đọc.

**Mục đích:** Lưu điểm và kết quả học tập của sinh viên theo từng ghi danh  
**Tên bảng:** `diem`  

**Bảng 2.12. Thiết kế bảng điểm (`diem`)**

| STT | Diễn giải | Tên trường | Kiểu dữ liệu | Mặc định | Ràng buộc | Ghi chú |
|:--:|---|---|---|---|---|---|
| 1 | ID tự động tăng | `id` | bigint unsigned | auto | PK | Khoá chính |
| 2 | Ghi danh | `ghi_danh_id` | bigint unsigned |  | UNIQUE, FK → `ghi_danh.id`, CASCADE | Một ghi danh có một bộ điểm |
| 3 | Điểm quá trình | `diem_qua_trinh` | decimal(4,2) | NULL | 0–10 | Trọng số 0,4 |
| 4 | Điểm thi | `diem_thi` | decimal(4,2) | NULL | 0–10 | Trọng số 0,6 |
| 5 | Điểm trung bình | `diem_tb` | decimal(4,2) | NULL |  | Hệ thống tự tính |
| 6 | Điểm chữ | `diem_chu` | varchar(3) | NULL |  | A, B+, B, C+, C, D+, D, F |
| 7 | Điểm hệ 4 | `diem_he4` | decimal(3,2) | NULL | 0–4 | Dùng tính GPA |
| 8 | Đạt | `dat` | boolean | NULL |  | `true` khi điểm TB ≥ 4,0 |
| 9 | Người nhập | `nguoi_nhap_id` | bigint unsigned | NULL | FK → `nguoi_dung.id`, SET NULL | Giảng viên/giáo vụ |
| 10 | Thời điểm nhập | `nhap_luc` | timestamp | NULL |  | Cập nhật khi lưu điểm |
| 11 | Thời điểm chốt | `khoa_luc` | timestamp | NULL |  | Khác NULL là đã chốt |
| 12 | Ghi chú | `ghi_chu` | text | NULL |  | Thông tin thêm |
| 13 | Ngày tạo | `created_at` | timestamp | NULL |  | Laravel quản lý |
| 14 | Ngày cập nhật | `updated_at` | timestamp | NULL |  | Laravel quản lý |

**Bảng 2.13. Bảng quy đổi điểm chữ và điểm hệ 4**

| Điểm trung bình | Điểm chữ | Điểm hệ 4 | Kết quả |
|:--:|:--:|:--:|---|
| ≥ 8,50 | A | 4,00 | Đạt |
| ≥ 8,00 | B+ | 3,50 | Đạt |
| ≥ 7,00 | B | 3,00 | Đạt |
| ≥ 6,50 | C+ | 2,50 | Đạt |
| ≥ 5,50 | C | 2,00 | Đạt |
| ≥ 5,00 | D+ | 1,50 | Đạt |
| ≥ 4,00 | D | 1,00 | Đạt |
| < 4,00 | F | 0,00 | Không đạt |

**Mục đích:** Lưu nội dung thông báo và đối tượng nhận  
**Tên bảng:** `thong_bao`  

**Bảng 2.14. Thiết kế bảng thông báo (`thong_bao`)**

| STT | Diễn giải | Tên trường | Kiểu dữ liệu | Mặc định | Ràng buộc | Ghi chú |
|:--:|---|---|---|---|---|---|
| 1 | ID tự động tăng | `id` | bigint unsigned | auto | PK | Khoá chính |
| 2 | Tiêu đề | `tieu_de` | varchar(200) |  | NOT NULL | Tối đa 200 ký tự |
| 3 | Nội dung | `noi_dung` | text |  | NOT NULL | Validate tối đa 5.000 ký tự |
| 4 | Người gửi | `nguoi_gui_id` | bigint unsigned | NULL | FK → `nguoi_dung.id`, SET NULL | Quản trị viên/giáo vụ |
| 5 | Đối tượng nhận | `doi_tuong` | varchar(20) | `toan_truong` | INDEX | 5 giá trị enum |
| 6 | Khoa | `khoa_id` | bigint unsigned | NULL | FK → `khoa.id`, SET NULL | Dùng khi gửi theo khoa |
| 7 | Lớp hành chính | `lop_id` | bigint unsigned | NULL | FK → `lop.id`, SET NULL | Dùng khi gửi theo lớp |
| 8 | Lớp học phần | `lop_hoc_phan_id` | bigint unsigned | NULL | FK → `lop_hoc_phan.id`, SET NULL | Dùng khi gửi theo lớp HP |
| 9 | Người nhận | `nguoi_nhan_id` | bigint unsigned | NULL | FK → `nguoi_dung.id`, SET NULL | Dùng khi gửi một người |
| 10 | Ngày tạo | `created_at` | timestamp | NULL |  | Laravel quản lý |
| 11 | Ngày cập nhật | `updated_at` | timestamp | NULL |  | Laravel quản lý |

**Mục đích:** Lưu danh sách người nhận và trạng thái đọc thông báo  
**Tên bảng:** `thong_bao_nguoi_dung`  

**Bảng 2.15. Thiết kế bảng người nhận thông báo (`thong_bao_nguoi_dung`)**

| STT | Diễn giải | Tên trường | Kiểu dữ liệu | Mặc định | Ràng buộc | Ghi chú |
|:--:|---|---|---|---|---|---|
| 1 | ID tự động tăng | `id` | bigint unsigned | auto | PK | Khoá chính |
| 2 | Thông báo | `thong_bao_id` | bigint unsigned |  | FK → `thong_bao.id`, CASCADE | Xoá thông báo thì xoá liên kết |
| 3 | Người nhận | `nguoi_dung_id` | bigint unsigned |  | FK → `nguoi_dung.id`, CASCADE | Xoá tài khoản thì xoá liên kết |
| 4 | Đã đọc | `da_doc` | boolean | `false` |  | `true` khi người dùng mở thông báo |
| 5 | Thời điểm đọc | `doc_luc` | timestamp | NULL |  | Cập nhật khi đánh dấu đã đọc |
| 6 | Ngày tạo | `created_at` | timestamp | NULL |  | Laravel quản lý |
| 7 | Ngày cập nhật | `updated_at` | timestamp | NULL |  | Laravel quản lý |

### 2.6.3. Quy tắc tính điểm và quy trình xử lý

Nghiệp vụ điểm được tập trung trong `DiemService` và `GpaService`, đọc tham số từ `config/diem.php`. Công thức và quy tắc cụ thể như sau:

- **Điểm trung bình môn:** `Điểm TB = Điểm quá trình × 0,4 + Điểm thi × 0,6`, làm tròn 2 chữ số. Nếu một trong hai điểm chưa nhập, các giá trị điểm TB, điểm chữ, điểm hệ 4 và trạng thái đạt đều để trống.
- **Trạng thái đạt:** `dat = true` khi điểm TB ≥ 4,0; ngược lại là không đạt.
- **Quy đổi điểm chữ và hệ 4:** thực hiện theo Bảng 2.13, lấy ngưỡng đầu tiên mà điểm TB lớn hơn hoặc bằng.
- **GPA:** `GPA = Σ(điểm hệ 4 × số tín chỉ) / Σ(số tín chỉ)`, làm tròn 2 chữ số. Môn học lại chỉ lấy lần có điểm hệ 4 cao nhất. Sinh viên xem GPA tích luỹ từ các môn đã chốt điểm.
- **Xếp loại:** Xuất sắc ≥ 3,60; Giỏi ≥ 3,20; Khá ≥ 2,50; Trung bình ≥ 2,00; Yếu < 2,00.
- **Chốt điểm:** khi chốt, hệ thống tạo bộ điểm cho mọi ghi danh chưa có điểm, sau đó ghi `khoa_luc = now()` cho toàn bộ ghi danh của lớp. Lớp đã chốt chuyển sang chỉ đọc.
- **Mở khoá:** chỉ quản trị viên hoặc giáo vụ được mở khoá; hệ thống đặt `khoa_luc = NULL` cho các bộ điểm của lớp.

| Mục đích | Nhập điểm cho lớp học phần |
|---|---|
| **Các bước thực hiện** | 1. Vào lớp học phần được phân công, chọn “Nhập điểm”.<br>2. Nhập điểm quá trình và điểm thi cho từng sinh viên.<br>3. Hệ thống kiểm tra điểm nằm trong khoảng 0–10.<br>4. Nếu lớp đã chốt điểm, hệ thống từ chối lưu và yêu cầu mở khoá.<br>5. Trong một transaction, hệ thống tính điểm TB, điểm chữ, điểm hệ 4, trạng thái đạt và lưu vào bảng `diem`.<br>6. Hệ thống thông báo “Đã lưu điểm và tính lại kết quả”. |

| Mục đích | Chốt điểm toàn lớp |
|---|---|
| **Các bước thực hiện** | 1. Tại màn hình nhập điểm, chọn “Chốt điểm” và xác nhận.<br>2. Hệ thống lấy toàn bộ ghi danh của lớp.<br>3. Tạo bộ điểm rỗng cho sinh viên chưa có điểm để đảm bảo mọi sinh viên đều được đánh dấu.<br>4. Cập nhật `khoa_luc = now()` cho tất cả bộ điểm của lớp.<br>5. Lớp chuyển sang trạng thái “Đã chốt điểm”, các ô nhập bị vô hiệu hoá. |

| Mục đích | Mở khoá điểm |
|---|---|
| **Các bước thực hiện** | 1. Quản trị viên hoặc giáo vụ mở lớp đã chốt điểm.<br>2. Chọn “Mở khoá” và xác nhận.<br>3. Hệ thống kiểm tra vai trò người dùng.<br>4. Cập nhật `khoa_luc = NULL` cho các bộ điểm của lớp.<br>5. Giảng viên hoặc giáo vụ có thể sửa lại điểm. |

| Mục đích | Gửi thông báo |
|---|---|
| **Các bước thực hiện** | 1. Quản trị viên hoặc giáo vụ vào “Thông báo → Soạn thông báo”.<br>2. Nhập tiêu đề, nội dung và chọn đối tượng nhận: toàn trường, khoa, lớp hành chính, lớp học phần hoặc một người dùng.<br>3. Hệ thống xác định danh sách người nhận từ dữ liệu hiện có.<br>4. Nếu không tìm thấy người nhận, hệ thống báo lỗi và giữ lại nội dung đã nhập.<br>5. Nếu hợp lệ, hệ thống tạo bản ghi `thong_bao` và ghi danh sách người nhận vào `thong_bao_nguoi_dung` với `da_doc = false`.<br>6. Hệ thống thông báo số người đã nhận. |

| Mục đích | Đọc thông báo |
|---|---|
| **Các bước thực hiện** | 1. Người dùng mở “Hộp thư”.<br>2. Hệ thống hiển thị danh sách thông báo kèm trạng thái đã đọc/chưa đọc.<br>3. Khi mở chi tiết, hệ thống kiểm tra người dùng có trong danh sách nhận; nếu không, trả về 404.<br>4. Hệ thống cập nhật `da_doc = true`, `doc_luc = now()`.<br>5. Người dùng có thể chọn “Đánh dấu tất cả đã đọc”. |

### 2.6.4. Thiết kế quy trình nghiệp vụ

Quy trình nhập điểm bắt đầu khi giảng viên mở màn hình nhập điểm của lớp mình dạy. Controller gọi policy `manageGrades` để kiểm tra quyền, sau đó validate mảng điểm. Nếu lớp đã chốt, hệ thống từ chối cập nhật. Ngược lại, trong một transaction, mỗi ghi danh được tính điểm qua `DiemService` và lưu bằng `updateOrCreate`; người nhập và thời điểm nhập được ghi lại để phục vụ truy vết. Hình 2.13 mô tả biểu đồ tuần tự của quy trình nhập điểm.

> **Hình 2.13. Biểu đồ tuần tự nhập điểm**
>
> *[Chèn ảnh: biểu đồ tuần tự mô tả Giảng viên → Màn hình nhập điểm → DiemController → DiemService → Cơ sở dữ liệu]*

### 2.6.5. Thiết kế giao diện nhập điểm và thông báo

Màn hình nhập điểm hiển thị thông tin lớp, học kỳ, sĩ số và bảng sinh viên gồm các cột: mã sinh viên, họ tên, lớp, điểm quá trình, điểm thi, điểm TB, điểm chữ, điểm hệ 4. Hai cột điểm quá trình và điểm thi là ô nhập số có bước nhảy 0,01, giới hạn 0–10. Khi lớp đã chốt, các ô nhập bị vô hiệu hoá và hiển thị nhãn “Đã chốt điểm”; quản trị viên/giáo vụ thấy thêm nút “Mở khoá”. Hình 2.14 mô tả giao diện mẫu của màn hình nhập điểm.

> **Hình 2.14. Giao diện thiết kế màn hình nhập điểm**
>
> *[Chèn ảnh: ảnh chụp màn hình nhập điểm]*

Giao diện soạn thông báo gồm tiêu đề, nội dung, danh sách đối tượng nhận và các ô chọn khoa/lớp/lớp học phần/người dùng tương ứng. Khi thay đổi đối tượng, các ô chọn không liên quan được ẩn đi để tránh nhập nhầm. Hộp thư hiển thị tiêu đề, người gửi, thời gian và trạng thái đã đọc; màn hình chi tiết đánh dấu đã đọc ngay khi mở.

## 2.7. Sprint 5: Thống kê

### 2.7.1. Giới thiệu Sprint 5

Thẻ “[Sprint 5] Thống kê” là sprint cuối cùng trong Product Backlog, chưa được ghi thời gian tại thời điểm chụp ảnh. Mục tiêu của sprint là tổng hợp dữ liệu từ các bảng nghiệp vụ để hiển thị bảng điều khiển, biểu đồ và báo cáo phục vụ công tác quản lý; đồng thời cung cấp cho sinh viên bảng điểm và GPA cá nhân, cho giảng viên bảng điểm lớp học phần.

Các công việc chính gồm: xây dựng `ThongKeService` cho quản trị viên/giáo vụ và giảng viên; xây dựng các thẻ số liệu và biểu đồ thanh bằng HTML/CSS; xây dựng `GpaService` tính GPA, tín chỉ đạt và xếp loại; xây dựng màn hình bảng điểm sinh viên; xây dựng báo cáo in phiếu điểm, bảng điểm lớp học phần; xuất danh sách sinh viên ra CSV; kiểm thử số liệu và các trường hợp không có dữ liệu.

Kết quả của sprint là bảng điều khiển hiển thị đúng số liệu, biểu đồ cập nhật theo dữ liệu, báo cáo in được bằng trình duyệt và sinh viên theo dõi được kết quả học tập của mình.

### 2.7.2. Thiết kế dữ liệu phục vụ thống kê

Sprint 5 không tạo bảng dữ liệu mới mà khai thác dữ liệu từ các bảng đã có. Các truy vấn tổng hợp được đặt trong `ThongKeService` và `GpaService`; kết quả bảng điều khiển của quản trị viên/giáo vụ được lưu trong cache 5 phút để giảm tải. Bảng 2.16 mô tả nguồn dữ liệu và cách tính của từng chỉ số.

**Bảng 2.16. Nguồn dữ liệu cho các chỉ số thống kê**

| STT | Chỉ số | Nguồn dữ liệu | Cách tính |
|:--:|---|---|---|
| 1 | Sinh viên đang học | `sinh_vien` | Đếm bản ghi có `trang_thai = dang_hoc` và `deleted_at` NULL |
| 2 | Lớp học phần đang mở | `lop_hoc_phan` | Đếm bản ghi có `trang_thai = mo` |
| 3 | Tổng số môn học | `mon_hoc` | Đếm toàn bộ bản ghi |
| 4 | Giảng viên đang hoạt động | `nguoi_dung` | Đếm bản ghi có `vai_tro = giang_vien` và `trang_thai = true` |
| 5 | Sinh viên theo khoa | `sinh_vien` → `lop` → `nganh` → `khoa` | Nối bảng, nhóm theo tên khoa, đếm số sinh viên |
| 6 | Sinh viên theo ngành (top 6) | `sinh_vien` → `lop` → `nganh` | Nối bảng, nhóm theo ngành, sắp xếp giảm dần, lấy 6 ngành |
| 7 | Tỉ lệ đạt – rớt theo môn | `diem` → `ghi_danh` → `lop_hoc_phan` → `mon_hoc` | Nhóm theo môn, đếm số `dat = 1` và `dat = 0` |
| 8 | Điểm trung bình theo học kỳ | `diem` → `ghi_danh` → `lop_hoc_phan` → `hoc_ky` | Nhóm theo học kỳ, tính `AVG(diem_tb)` |
| 9 | GPA sinh viên | `diem` → `ghi_danh` → `lop_hoc_phan` → `mon_hoc` | Lấy điểm hệ 4 cao nhất mỗi môn, nhân số tín chỉ, chia tổng tín chỉ |
| 10 | Phiếu điểm sinh viên | `sinh_vien`, `ghi_danh`, `diem`, `lop_hoc_phan`, `mon_hoc`, `hoc_ky` | Nối bảng theo sinh viên, hiển thị toàn bộ điểm theo học kỳ |
| 11 | Bảng điểm lớp học phần | `lop_hoc_phan`, `ghi_danh`, `sinh_vien`, `diem` | Lấy danh sách sinh viên và điểm của lớp, phục vụ in/Lưu PDF |

### 2.7.3. Quy trình thống kê và báo cáo

Quy trình xem bảng điều khiển bắt đầu khi người dùng đăng nhập và truy cập `/dashboard`. Controller xác định vai trò: sinh viên dùng `GpaService` để lấy GPA cá nhân; giảng viên dùng `ThongKeService::giangVien` để lấy lớp phụ trách và số lớp chưa nhập điểm; quản trị viên/giáo vụ dùng `ThongKeService::admin` để lấy các thẻ số liệu và dữ liệu biểu đồ. Kết quả được trả về view và hiển thị.

| Mục đích | Xem bảng điều khiển và biểu đồ |
|---|---|
| **Các bước thực hiện** | 1. Đăng nhập vào hệ thống.<br>2. Hệ thống chuyển đến `/dashboard` theo vai trò.<br>3. Với quản trị viên/giáo vụ, hệ thống kiểm tra cache `dashboard.admin`; nếu chưa có, chạy các truy vấn tổng hợp và lưu cache 5 phút.<br>4. View hiển thị các thẻ số liệu, biểu đồ sinh viên theo khoa/ngành và bảng đạt – rớt, điểm TB theo kỳ.<br>5. Với giảng viên, hệ thống hiển thị lớp phụ trách và số lớp chưa nhập điểm.<br>6. Với sinh viên, hệ thống hiển thị GPA, tín chỉ đạt, xếp loại và kết quả gần đây. |

| Mục đích | In phiếu điểm hoặc bảng điểm lớp |
|---|---|
| **Các bước thực hiện** | 1. Mở phiếu điểm sinh viên hoặc bảng điểm lớp học phần.<br>2. Hệ thống kiểm tra quyền xem dữ liệu.<br>3. View sử dụng layout in tối giản, không có thanh menu.<br>4. Người dùng chọn “In / Lưu PDF”; trình duyệt mở hộp thoại in.<br>5. Người dùng chọn máy in hoặc lưu thành PDF. |

| Mục đích | Xuất danh sách sinh viên ra CSV |
|---|---|
| **Các bước thực hiện** | 1. Vào danh sách sinh viên và áp dụng bộ lọc nếu cần.<br>2. Chọn “Xuất Excel/CSV”.<br>3. Hệ thống tạo file CSV UTF-8 có BOM để hiển thị đúng tiếng Việt trong Excel.<br>4. File được tải xuống với tên `danh-sach-sinh-vien-YYYYMMDD-HHMMSS.csv`. |

### 2.7.4. Thiết kế quy trình nghiệp vụ

Quy trình thống kê bắt đầu từ yêu cầu xem bảng điều khiển của người dùng. Controller `BangDieuKhienController` kiểm tra vai trò và gọi service tương ứng. Với quản trị viên/giáo vụ, `ThongKeService::admin` sử dụng `Cache::remember` trong 5 phút; nếu cache chưa có, service thực hiện các truy vấn `COUNT`, `GROUP BY`, `AVG` trên các bảng nghiệp vụ, chuyển kết quả thành mảng và lưu cache. View nhận dữ liệu và dựng các thanh biểu đồ bằng HTML/CSS. Hình 2.15 mô tả biểu đồ ca sử dụng của nhóm chức năng thống kê, báo cáo.

> **Hình 2.15. Biểu đồ ca sử dụng thống kê, báo cáo**
>
> *[Chèn ảnh: biểu đồ ca sử dụng mô tả các ca Xem bảng điều khiển, Xem báo cáo, In bảng điểm, Xuất CSV của Quản trị viên/Giáo vụ/Giảng viên/Sinh viên]*

### 2.7.5. Thiết kế giao diện thống kê và báo cáo

Bảng điều khiển của quản trị viên/giáo vụ gồm bốn thẻ số liệu ở hàng đầu: sinh viên đang học, lớp học phần đang mở, môn học, giảng viên. Bên dưới là hai khối biểu đồ thanh: sinh viên theo khoa và sinh viên theo ngành (top 6). Tiếp theo là bảng tỉ lệ đạt – rớt theo môn và bảng điểm trung bình theo học kỳ. Các thanh biểu đồ được tính tỉ lệ phần trăm so với giá trị lớn nhất và dựng bằng `div` với chiều rộng tương ứng, không dùng thư viện biểu đồ JavaScript.

Bảng điều khiển của giảng viên hiển thị danh sách lớp phụ trách, sĩ số, trạng thái nhập điểm và số lớp chưa có điểm. Bảng điều khiển của sinh viên hiển thị GPA tích luỹ, tín chỉ đạt/tổng tín chỉ, xếp loại, số môn đã có điểm và bảng kết quả gần đây. Hình 2.16 mô tả giao diện mẫu của bảng điều khiển.

> **Hình 2.16. Giao diện thiết kế bảng điều khiển**
>
> *[Chèn ảnh: ảnh chụp màn hình bảng điều khiển dành cho quản trị viên]*

Giao diện báo cáo sử dụng layout in tối giản: tiêu đề hệ thống, tên báo cáo, thông tin sinh viên/lớp, bảng điểm và phần tổng hợp GPA. Nút “In / Lưu PDF” chỉ hiển thị trên màn hình và được ẩn khi in nhờ CSS `@media print`. Giao diện bảng điểm sinh viên có bộ lọc theo học kỳ và hiển thị điểm quá trình, điểm thi, điểm TB, điểm chữ, điểm hệ 4 và trạng thái đạt.

# CHƯƠNG 3. XÂY DỰNG HỆ THỐNG QUẢN LÝ SINH VIÊN

Chương 3 trình bày quá trình xây dựng hệ thống quản lý sinh viên dựa trên thiết kế ở Chương 2. Nội dung gồm môi trường phát triển, cách tổ chức công việc trên Trello và việc triển khai từng nhóm chức năng theo sprint: lập trình, giới thiệu giao diện và kiểm thử. Các đoạn mã nguồn được trích từ dự án thực tế, sử dụng Laravel 13, Blade và Tailwind CSS 4.

## 3.1. Môi trường phát triển

### 3.1.1. Công nghệ và công cụ

Trong quá trình thực hiện đồ án, nhóm đã sử dụng các công nghệ và công cụ sau để thiết kế, phát triển, kiểm thử và quản lý dự án:

- **Visual Studio Code:** Trình soạn thảo mã nguồn đa nền tảng, dùng để viết, kiểm tra và chỉnh sửa mã PHP, Blade, JavaScript và CSS; cài đặt các extension hỗ trợ PHP, Laravel và Tailwind CSS.

- **Laragon:** Môi trường máy chủ cục bộ trên Windows, cung cấp Apache/Nginx, PHP và MySQL; giúp chạy và kiểm thử hệ thống tại địa chỉ `http://quanlysinhvien.test` mà không cần triển khai lên máy chủ thật.

- **PHP 8.3:** Ngôn ngữ lập trình phía máy chủ; sử dụng các tính năng hiện đại như enum, typed properties, attribute và constructor promotion.

- **Laravel 13.35:** Framework PHP theo mô hình MVC, cung cấp routing, Eloquent ORM, migration, validation, middleware, policy, session, cache và các thành phần hỗ trợ xác thực.

- **MySQL 8.x:** Hệ quản trị cơ sở dữ liệu quan hệ, lưu trữ dữ liệu trong database `qlsv` với charset `utf8mb4` để hỗ trợ tiếng Việt.

- **Composer 2:** Công cụ quản lý gói PHP, dùng để cài đặt Laravel framework và các thư viện phát triển như PHPUnit, Laravel Pint.

- **Node.js 20.19+ và npm:** Môi trường chạy Vite và cài đặt các gói frontend; Vite 8 dùng để build CSS/JS.

- **Tailwind CSS 4 và Blade:** Tailwind cung cấp các lớp tiện ích để xây dựng giao diện; Blade là template engine của Laravel, cho phép kế thừa layout, include thành phần và hiển thị dữ liệu an toàn.

- **Git và GitHub:** Quản lý phiên bản mã nguồn, lưu trữ lịch sử thay đổi và hỗ trợ làm việc nhóm; mỗi lần hoàn thành một nhóm công việc, nhóm commit và đẩy lên kho chung.

- **Trello:** Công cụ quản lý dự án trực quan, dùng để xây dựng Product Backlog, chia thẻ công việc, gán người phụ trách, đặt thời hạn và theo dõi tiến độ theo sprint.

- **PHPUnit 12 và Laravel Pint:** PHPUnit được cài đặt để hỗ trợ kiểm thử tự động; Laravel Pint dùng để định dạng mã nguồn theo chuẩn thống nhất. Trong phạm vi đồ án, phần kiểm thử chủ yếu được thực hiện thủ công theo các bảng kiểm thử ở cuối mỗi sprint.

- **Trình duyệt Chrome/Edge:** Dùng để kiểm thử giao diện, chức năng in và lưu PDF.

> **Hình 3.1. Công cụ phát triển Visual Studio Code**
>
> *[Chèn ảnh: ảnh chụp màn hình Visual Studio Code đang mở dự án QuanLySinhVien]*

### 3.1.2. Lựa chọn giao diện cho bài toán

Khác với một số đồ án sử dụng giao diện mẫu có sẵn, nhóm lựa chọn thiết kế giao diện riêng bằng Blade và Tailwind CSS 4 để phù hợp với đặc thù quản lý sinh viên và giữ cho hệ thống nhẹ, dễ tuỳ chỉnh. Giao diện được tổ chức thành ba layout chính:

- **`bo-cuc.chinh`:** Layout cho các trang quản trị, gồm thanh bên trái (sidebar) chứa logo, menu theo vai trò và các nhóm chức năng; thanh trên cùng (topbar) hiển thị tiêu đề trang, tên người dùng, vai trò, liên kết hộp thư, hồ sơ và nút đăng xuất; vùng nội dung chính và footer. Trên màn hình nhỏ, sidebar và nội dung xếp dọc; trên màn hình lớn, sidebar cố định bên trái với chiều rộng 16rem.

- **`bo-cuc.khach`:** Layout cho trang đăng nhập, nền chuyển sắc tối từ xanh slate đến xanh đậm, nội dung là một thẻ trắng bo góc đặt giữa màn hình.

- **`bo-cuc.in`:** Layout tối giản cho báo cáo in, dùng font Arial/DejaVu Sans, bảng có viền, lặp lại tiêu đề bảng khi in và ẩn nút “In / Lưu PDF” nhờ `@media print`.

Hệ thống sử dụng bảng màu slate cho nền và chữ, xanh dương cho hành động chính, xanh lá cho trạng thái thành công/đạt, đỏ cho lỗi/không đạt và vàng cho cảnh báo. Các thành phần giao diện như thẻ số liệu, bảng dữ liệu, biểu mẫu, nút và thông báo flash được dùng thống nhất ở tất cả các trang. Nhờ Tailwind, giao diện thích ứng với nhiều kích thước màn hình mà không cần viết nhiều CSS riêng.

Trong trường hợp chưa build asset frontend (không có `public/build/manifest.json` và `public/hot`), layout tự động nạp Tailwind qua CDN để giao diện vẫn hiển thị được khi chạy thử. Khi triển khai chính thức, nhóm chạy `npm run build` để tạo asset tối ưu.

## 3.2. Quản lý dự án trên Trello

Trello được sử dụng để quản lý Product Backlog và theo dõi tiến độ theo sprint. Bảng làm việc có tên “Product Backlog”, gồm các thẻ tương ứng với từng nhóm chức năng. Mỗi thẻ có nhãn màu, tên sprint, nội dung công việc, thời gian thực hiện (nếu đã chốt), danh sách việc cần làm và trạng thái hoàn thành. Bảng tóm tắt dưới đây liệt kê các thẻ theo ảnh chụp Product Backlog.

**Bảng tóm tắt các thẻ công việc trên Product Backlog**

| STT | Thẻ trên Product Backlog | Nhãn | Thời gian | Trạng thái |
|:--:|---|---|---|---|
| 1 | [Sprint 1] Quản lý đăng nhập, phân quyền | Xanh dương | 28/10/2026 – 4/11/2026 | ✅ Đã hoàn thành |
| 2 | [Sprint 2] Quản lý khoa, ngành, lớp | Tím | 6/11/2026 – 8/11/2026 | ✅ Đã hoàn thành |
| 3 | [Sprint 2] Quản lý lớp học phần | — | 9/11/2026 – 10/11/2026 | ✅ Đã hoàn thành |
| 4 | [Sprint 3] Quản lý môn học, học kỳ | — | Chưa ghi trên Product Backlog | Chưa đánh dấu hoàn thành |
| 5 | [Sprint 4] Quản lý điểm, thông báo | — | Chưa ghi trên Product Backlog | Chưa đánh dấu hoàn thành |
| 6 | [Sprint 5] Thống kê | — | Chưa ghi trên Product Backlog | Chưa đánh dấu hoàn thành |

> **Hình 3.2. Bảng Product Backlog trên Trello**
>
> *[Chèn ảnh: ảnh chụp bảng Product Backlog gồm 6 thẻ như mô tả trong bảng tóm tắt]*

Trạng thái trong bảng phản ánh thời điểm chụp ảnh Product Backlog. Trong phạm vi báo cáo, nhóm đã hoàn thiện mã nguồn cho cả năm sprint; các thẻ Sprint 3–5 sẽ được cập nhật trạng thái khi nhóm chốt lại kế hoạch.

Cách tổ chức công việc trên Trello như sau: mỗi thẻ đại diện cho một nhóm chức năng của một sprint; phần mô tả ghi rõ mục tiêu, phạm vi và kết quả cần đạt; checklist liệt kê các việc nhỏ như phân tích dữ liệu, tạo migration, xây dựng giao diện, kiểm thử. Các thẻ đã hoàn thành được đánh dấu bằng biểu tượng màu xanh; thẻ chưa hoàn thành để trạng thái mặc định. Thành viên được gán vào thẻ, đặt thời hạn và trao đổi kết quả ở phần bình luận để cả nhóm theo dõi.

Việc chia nhỏ công việc theo sprint giúp nhóm kiểm soát tiến độ, phát hiện sớm các phụ thuộc giữa các chức năng và điều chỉnh thứ tự thực hiện. Ví dụ, Sprint 1 phải hoàn thành trước vì mọi chức năng khác đều cần đăng nhập và phân quyền; Sprint 2 và Sprint 3 tạo dữ liệu nền; Sprint 4 phụ thuộc vào lớp học phần; Sprint 5 tổng hợp dữ liệu từ các sprint trước.

## 3.3. Xây dựng chức năng đăng nhập, phân quyền (Sprint 1)

### 3.3.1. Xây dựng sản phẩm

Chức năng đăng nhập được xử lý trong `App\Http\Controllers\Auth\DangNhapController`. Phương thức `store` validate email và mật khẩu, gọi `Auth::attempt`, kiểm tra trạng thái tài khoản, tạo lại session và cập nhật thời điểm đăng nhập cuối. Đoạn mã dưới đây trích từ dự án:

```php
$credentials = $request->validate([
    'email' => ['required', 'email'],
    'password' => ['required', 'string'],
], [
    'email.required' => 'Vui lòng nhập email.',
    'email.email' => 'Email không đúng định dạng.',
    'password.required' => 'Vui lòng nhập mật khẩu.',
]);

if (! Auth::attempt($credentials, $request->boolean('remember'))) {
    throw ValidationException::withMessages([
        'email' => 'Email hoặc mật khẩu không đúng.',
    ]);
}

$request->session()->regenerate();

$user = $request->user();

if (! $user->trang_thai) {
    Auth::logout();
    $request->session()->invalidate();
    $request->session()->regenerateToken();

    throw ValidationException::withMessages([
        'email' => 'Tài khoản đã bị khoá. Vui lòng liên hệ quản trị viên.',
    ]);
}

$user->forceFill(['dang_nhap_cuoi_luc' => now()])->save();

return redirect()->intended(route('dashboard'));
```

Phân quyền được thực hiện ở hai lớp. Lớp thứ nhất là middleware `KiemTraVaiTro`, được đăng ký với alias `role` trong `bootstrap/app.php`; middleware so sánh vai trò của người dùng với danh sách vai trò được phép và trả về 403 nếu không hợp lệ:

```php
public function handle(Request $request, Closure $next, string ...$roles): Response
{
    $user = $request->user();

    abort_if(
        ! $user || ! $user->vai_tro || ! in_array($user->vai_tro->value, $roles, true),
        403,
        'Bạn không có quyền truy cập chức năng này.'
    );

    return $next($request);
}
```

Lớp thứ hai là khai báo middleware trên nhóm route trong `routes/web.php`. Ví dụ nhóm route quản lý người dùng chỉ dành cho quản trị viên:

```php
Route::middleware('role:admin')->prefix('users')->name('users.')->group(function () {
    Route::get('/', [NguoiDungController::class, 'index'])->name('index');
    Route::get('/create', [NguoiDungController::class, 'create'])->name('create');
    Route::post('/', [NguoiDungController::class, 'store'])->name('store');
    Route::get('/{user}/edit', [NguoiDungController::class, 'edit'])->name('edit');
    Route::put('/{user}', [NguoiDungController::class, 'update'])->name('update');
    Route::delete('/{user}', [NguoiDungController::class, 'destroy'])->name('destroy');
    Route::post('/{user}/reset-password', [NguoiDungController::class, 'resetPassword'])->name('reset');
    Route::patch('/{user}/toggle', [NguoiDungController::class, 'toggleStatus'])->name('toggle');
});
```

Với từng lớp học phần, `LopHocPhanPolicy` kiểm tra thêm quyền `view`, `manage`, `manageEnrollments`, `manageGrades`. Nhờ vậy, giảng viên chỉ được xem và nhập điểm cho lớp có `giang_vien_id` trùng với tài khoản của mình, còn giáo vụ và quản trị viên có quyền trên tất cả các lớp.

> **Hình 3.3. Mã nguồn xử lý đăng nhập**
>
> *[Chèn ảnh: ảnh chụp đoạn mã `DangNhapController::store` trong Visual Studio Code]*

### 3.3.2. Giao diện đăng nhập và quản trị tài khoản

Giao diện đăng nhập thực tế gồm nền chuyển sắc tối, thẻ trắng ở giữa với logo “SV”, tên hệ thống “Quản lý sinh viên”, dòng hướng dẫn “Đăng nhập để tiếp tục”, hai ô nhập email/mật khẩu, checkbox “Ghi nhớ đăng nhập” và nút “Đăng nhập”. Khi có lỗi, thông báo màu đỏ xuất hiện phía trên biểu mẫu; khi đăng nhập thành công, người dùng được chuyển đến bảng điều khiển.

Bảng điều khiển sau đăng nhập có thanh bên thay đổi theo vai trò. Quản trị viên thấy các mục “Bảng điều khiển”, “Người dùng”, nhóm “Danh mục” (Khoa, Ngành, Lớp hành chính, Môn học, Học kỳ), nhóm “Nghiệp vụ” (Sinh viên, Lớp học phần, Thông báo). Giáo vụ thấy các mục tương tự nhưng không có “Người dùng”. Giảng viên thấy “Bảng điều khiển”, “Lớp học phần”, “Hộp thư”. Sinh viên thấy “Bảng điều khiển”, “Bảng điểm của tôi”, “Hộp thư”. Thanh trên cùng hiển thị tên, vai trò, số thông báo chưa đọc và nút đăng xuất.

> **Hình 3.4. Giao diện đăng nhập**
>
> *[Chèn ảnh: ảnh chụp màn hình đăng nhập]*

Màn hình quản lý tài khoản dành cho quản trị viên gồm ô tìm kiếm theo họ tên/email, bộ lọc vai trò và trạng thái, bảng danh sách với các cột họ tên, email, vai trò, trạng thái và thao tác. Các nút “Sửa”, “Khoá/Mở”, “Reset” và “Xoá” được bố trí ở cuối mỗi dòng. Hình 3.5 mô tả giao diện danh sách tài khoản.

> **Hình 3.5. Giao diện danh sách tài khoản**
>
> *[Chèn ảnh: ảnh chụp màn hình danh sách tài khoản]*

### 3.3.3. Kiểm thử chức năng đăng nhập, phân quyền

Bảng 3.1 mô tả các trường hợp kiểm thử chính cho chức năng đăng nhập và phân quyền. Việc kiểm thử được thực hiện thủ công trên môi trường Laragon với các tài khoản thuộc bốn vai trò.

**Bảng 3.1. Kiểm thử chức năng đăng nhập, phân quyền**

| Mục đích kiểm thử | Nhóm kiểm thử | Tiêu đề | Nội dung | Kết quả mong đợi | Trạng thái |
|---|---|---|---|---|---|
| Kiểm thử chức năng | Giao diện | Bố cục đăng nhập | Kiểm tra logo, ô nhập, nút, màu sắc, căn lề | Hiển thị đúng thiết kế, dễ sử dụng | Thành công |
| Kiểm thử chức năng | Dữ liệu nhập vào | Đăng nhập đúng | Nhập email và mật khẩu hợp lệ | Chuyển đến `/dashboard` | Thành công |
| Kiểm thử chức năng | Dữ liệu nhập vào | Sai mật khẩu | Nhập đúng email, sai mật khẩu | Thông báo “Email hoặc mật khẩu không đúng” | Thành công |
| Kiểm thử chức năng | Dữ liệu nhập vào | Bỏ trống trường | Không nhập email hoặc mật khẩu | Hiển thị lỗi bắt buộc, không gửi form | Thành công |
| Kiểm thử chức năng | Chức năng | Tài khoản bị khoá | Đăng nhập bằng tài khoản có `trang_thai = false` | Không đăng nhập, thông báo liên hệ quản trị | Thành công |
| Kiểm thử chức năng | Chức năng | Giới hạn đăng nhập | Nhập sai quá 5 lần trong một phút | Trả về 429, tạm khoá thử lại | Thành công |
| Kiểm thử phân quyền | Chức năng | Sinh viên vào trang quản trị | Sinh viên mở `/users` | Trả về 403 | Thành công |
| Kiểm thử phân quyền | Chức năng | Giảng viên xem lớp khác | Giảng viên mở lớp không được phân công | Trả về 403 | Thành công |
| Kiểm thử quản trị | Chức năng | Thêm tài khoản | Tạo tài khoản mới với email chưa tồn tại | Tài khoản được thêm, mật khẩu được băm | Thành công |
| Kiểm thử quản trị | Dữ liệu nhập vào | Trùng email | Tạo tài khoản với email đã tồn tại | Báo lỗi “Email đã được sử dụng” | Thành công |
| Kiểm thử quản trị | Chức năng | Tự khoá tài khoản | Admin bấm khoá chính mình | Bị chặn, thông báo không thể tự khoá | Thành công |
| Kiểm thử hồ sơ | Chức năng | Đổi mật khẩu | Nhập đúng mật khẩu hiện tại và mật khẩu mới | Đăng nhập lại bằng mật khẩu mới thành công | Thành công |

## 3.4. Xây dựng chức năng quản lý khoa, ngành, lớp (Sprint 2)

### 3.4.1. Xây dựng sản phẩm

Để tránh lặp code cho năm danh mục khoa, ngành, lớp, môn học và học kỳ, nhóm xây dựng controller trừu tượng `DanhMucController`. Controller này cung cấp các phương thức `index`, `create`, `store`, `edit`, `update`, `destroy` dùng chung; mỗi danh mục con chỉ cần khai báo model, cấu hình cột, trường nhập, bộ lọc và quy tắc kiểm tra. Đoạn mã dưới đây là phương thức `index` dùng chung:

```php
public function index(Request $request): View
{
    $config = $this->config();
    $query = $this->modelClass()::query()->with($config['with'] ?? []);

    if ($keyword = trim((string) $request->input('q'))) {
        $query->where(function ($query) use ($config, $keyword): void {
            foreach ($config['search'] ?? [] as $column) {
                $query->orWhere($column, 'like', "%{$keyword}%");
            }
        });
    }

    foreach ($config['filters'] ?? [] as $filter) {
        if ($request->filled($filter['name'])) {
            $query->where($filter['name'], $request->input($filter['name']));
        }
    }

    [$orderBy, $direction] = $config['order'] ?? ['id', 'desc'];

    $items = $query->orderBy($orderBy, $direction)->paginate(15)->withQueryString();

    return view('quan-tri.danh-muc.danh-sach', compact('config', 'items'));
}
```

Mỗi danh mục con khai báo cấu hình hiển thị và quy tắc riêng. Ví dụ với khoa, `KhoaController` cấu hình các cột mã khoa, tên khoa, trưởng khoa, email; các trường nhập tương ứng; quy tắc kiểm tra mã khoa duy nhất và tên khoa bắt buộc:

```php
protected function config(): array
{
    return [
        'title' => 'Khoa',
        'subtitle' => 'Danh mục khoa của trường',
        'route' => 'danh-muc.khoa',
        'search' => ['ma_khoa', 'ten_khoa', 'truong_khoa', 'email'],
        'order' => ['ma_khoa', 'asc'],
        'columns' => [
            ['label' => 'Mã khoa', 'key' => 'ma_khoa'],
            ['label' => 'Tên khoa', 'key' => 'ten_khoa'],
            ['label' => 'Trưởng khoa', 'key' => 'truong_khoa'],
            ['label' => 'Email', 'key' => 'email'],
        ],
        'fields' => [
            ['name' => 'ma_khoa', 'label' => 'Mã khoa', 'type' => 'text', 'required' => true],
            ['name' => 'ten_khoa', 'label' => 'Tên khoa', 'type' => 'text', 'required' => true],
            // ...
        ],
    ];
}

protected function rules(?Model $record): array
{
    return [
        'ma_khoa' => ['required', 'string', 'max:20', Rule::unique('khoa', 'ma_khoa')->ignore($record?->getKey())],
        'ten_khoa' => ['required', 'string', 'max:150'],
        // ...
    ];
}
```

Phương thức `destroy` dùng chung bắt ngoại lệ `QueryException` để chuyển lỗi khoá ngoại thành thông báo thân thiện thay vì hiển thị lỗi hệ thống:

```php
try {
    $record->delete();
} catch (QueryException) {
    return back()->with('error', 'Không thể xoá vì dữ liệu này đang được sử dụng ở bảng khác.');
}
```

Với hồ sơ sinh viên, `SinhVienController` bổ sung các chức năng import/export CSV, xoá mềm, khôi phục và xoá vĩnh viễn. Khi tạo sinh viên kèm tài khoản, hệ thống kiểm tra email, tạo bản ghi `nguoi_dung` với vai trò `sinh_vien`, mật khẩu mặc định lấy từ `config/qlsv.php` và liên kết vào hồ sơ.

> **Hình 3.6. Mã nguồn cấu hình danh mục khoa**
>
> *[Chèn ảnh: ảnh chụp `KhoaController` trong Visual Studio Code]*

### 3.4.2. Giao diện quản lý khoa, ngành, lớp và sinh viên

Giao diện danh mục dùng chung gồm tiêu đề, dòng “Tổng cộng N bản ghi”, nút “+ Thêm mới”, khu vực tìm kiếm và bộ lọc, bảng dữ liệu và phân trang. Bảng có các cột theo cấu hình của từng danh mục; dữ liệu ngày được định dạng `dd/mm/yyyy`, các giá trị enum được hiển thị bằng nhãn tiếng Việt. Nút “Sửa” và “Xoá” nằm ở cột thao tác bên phải. Hình 3.7 mô tả giao diện danh mục khoa.

> **Hình 3.7. Giao diện danh mục khoa**
>
> *[Chèn ảnh: ảnh chụp màn hình danh mục khoa]*

Giao diện sinh viên gồm các bộ lọc theo khoa, ngành, lớp, trạng thái, giới tính; các nút “Import CSV”, “Xuất Excel/CSV”, “Thùng rác”, “+ Thêm sinh viên”. Bảng danh sách hiển thị ảnh đại diện, mã sinh viên, họ tên, lớp/khoa, thông tin liên hệ, trạng thái và tài khoản. Màn hình import hướng dẫn tải file mẫu, chọn file CSV và hiển thị danh sách lỗi theo từng dòng sau khi import. Màn hình thùng rác hiển thị các hồ sơ đã xoá mềm với nút “Khôi phục” và “Xoá vĩnh viễn”.

### 3.4.3. Kiểm thử chức năng quản lý khoa, ngành, lớp và sinh viên

Bảng 3.2 mô tả các trường hợp kiểm thử chính cho nhóm chức năng này.

**Bảng 3.2. Kiểm thử chức năng quản lý khoa, ngành, lớp và sinh viên**

| Mục đích kiểm thử | Nhóm kiểm thử | Tiêu đề | Nội dung | Kết quả mong đợi | Trạng thái |
|---|---|---|---|---|---|
| Kiểm thử danh mục | Dữ liệu nhập vào | Thêm khoa | Nhập đầy đủ mã khoa, tên khoa | Khoa mới xuất hiện trong danh sách | Thành công |
| Kiểm thử danh mục | Dữ liệu nhập vào | Trùng mã khoa | Thêm khoa với mã đã tồn tại | Báo lỗi “Mã khoa đã tồn tại” | Thành công |
| Kiểm thử danh mục | Chức năng | Xoá khoa còn ngành | Xoá khoa đang có ngành trực thuộc | Bị chặn, thông báo không thể xoá | Thành công |
| Kiểm thử danh mục | Dữ liệu nhập vào | Trùng tên ngành | Thêm ngành trùng tên trong cùng khoa | Báo lỗi, không lưu | Thành công |
| Kiểm thử danh mục | Chức năng | Thêm lớp có GVCN | Chọn ngành, nhập niên khoá, chọn giảng viên | Lớp được tạo, hiển thị GVCN | Thành công |
| Kiểm thử sinh viên | Chức năng | Thêm sinh viên | Nhập hồ sơ, chọn lớp, tick tạo tài khoản | Hồ sơ và tài khoản được tạo, mật khẩu mặc định | Thành công |
| Kiểm thử sinh viên | Chức năng | Tìm kiếm, lọc | Lọc theo khoa, ngành, lớp, trạng thái | Danh sách đúng điều kiện, giữ bộ lọc khi chuyển trang | Thành công |
| Kiểm thử import | Dữ liệu nhập vào | File hợp lệ | File CSV đủ cột, mã lớp tồn tại | Các dòng hợp lệ được thêm, thông báo số dòng thành công | Thành công |
| Kiểm thử import | Dữ liệu nhập vào | Thiếu cột bắt buộc | File không có cột `ma_lop` | Báo lỗi thiếu cột, yêu cầu tải file mẫu | Thành công |
| Kiểm thử import | Dữ liệu nhập vào | Mã lớp không tồn tại | Dòng có `ma_lop` không có trong hệ thống | Dòng đó bị bỏ qua và liệt kê lỗi | Thành công |
| Kiểm thử xoá mềm | Chức năng | Xoá và khôi phục | Xoá sinh viên, mở thùng rác, chọn khôi phục | Hồ sơ trở lại danh sách | Thành công |
| Kiểm thử phân quyền | Chức năng | Giáo vụ xoá vĩnh viễn | Giáo vụ gọi route xoá vĩnh viễn | Trả về 403 | Thành công |
| Kiểm thử phân quyền | Chức năng | Sinh viên xem danh mục | Sinh viên mở `/danh-muc/khoa` | Trả về 403 | Thành công |

## 3.5. Xây dựng chức năng lớp học phần, ghi danh (Sprint 2 – tiếp)

### 3.5.1. Xây dựng sản phẩm

Chức năng mở lớp học phần được xử lý trong `LopHocPhanController`. Phương thức `store` validate dữ liệu theo các quy tắc: mã lớp bắt buộc và duy nhất, môn học và học kỳ phải tồn tại, giảng viên được chọn phải có vai trò `giang_vien`, sĩ số tối đa từ 1 đến 200. Đoạn mã dưới đây trích từ phương thức `rules`:

```php
return [
    'ma_lhp' => ['required', 'string', 'max:30', Rule::unique('lop_hoc_phan', 'ma_lhp')->ignore($course?->id)],
    'mon_hoc_id' => ['required', 'exists:mon_hoc,id'],
    'hoc_ky_id' => ['required', 'exists:hoc_ky,id'],
    'giang_vien_id' => ['nullable', Rule::exists('nguoi_dung', 'id')->where('vai_tro', VaiTro::GIANG_VIEN->value)],
    'phong_hoc' => ['nullable', 'string', 'max:30'],
    'lich_hoc' => ['nullable', 'string', 'max:100'],
    'so_sv_toi_da' => ['required', 'integer', 'between:1,200'],
    'trang_thai' => ['required', Rule::enum(TrangThaiLopHocPhan::class)],
    'ghi_chu' => ['nullable', 'string', 'max:1000'],
];
```

Chức năng ghi danh được xử lý trong `GhiDanhController`. Controller kiểm tra quyền `manageEnrollments`, validate danh sách sinh viên, đếm sĩ số hiện tại, tính số chỗ còn trống và chặn nếu số sinh viên được chọn vượt quá. Mỗi ghi danh được tạo bằng `firstOrCreate` để tránh trùng lặp:

```php
$current = $course->enrollments()
    ->where('trang_thai', '!=', TrangThaiDangKy::RUT->value)
    ->count();
$selected = array_unique($data['student_ids']);
$remaining = max(0, $course->so_sv_toi_da - $current);

if (count($selected) > $remaining) {
    return back()->with('error', "Lớp chỉ còn {$remaining} chỗ trống, không thể ghi danh ".count($selected).' sinh viên.');
}

foreach ($selected as $studentId) {
    GhiDanh::firstOrCreate(
        ['sinh_vien_id' => $studentId, 'lop_hoc_phan_id' => $course->id, 'lan_hoc' => 1],
        ['trang_thai' => TrangThaiDangKy::DANG_HOC]
    );
}
```

Khi rút sinh viên, controller kiểm tra bộ điểm đã chốt hay chưa; nếu `khoa_luc` khác NULL, thao tác bị chặn. Khi xoá lớp học phần, controller kiểm tra lớp đã có ghi danh hay chưa và bắt ngoại lệ `QueryException` nếu còn dữ liệu liên quan. Các quy tắc này đảm bảo dữ liệu ghi danh và điểm luôn nhất quán.

> **Hình 3.8. Mã nguồn xử lý ghi danh**
>
> *[Chèn ảnh: ảnh chụp `GhiDanhController::store` trong Visual Studio Code]*

### 3.5.2. Giao diện lớp học phần và ghi danh

Giao diện danh sách lớp học phần gồm ô tìm kiếm theo mã lớp hoặc tên môn, bộ lọc học kỳ, môn học, trạng thái và bảng gồm các cột: mã lớp HP, môn học, học kỳ, giảng viên, sĩ số, trạng thái, thao tác. Sĩ số hiển thị dưới dạng “đã ghi danh/sĩ số tối đa”. Các nút “Xem”, “Điểm”, “Sửa” được hiển thị theo quyền.

Màn hình chi tiết lớp gồm bốn thẻ thông tin và bảng sinh viên. Mỗi dòng sinh viên hiển thị mã, họ tên, lớp, điểm quá trình, điểm thi, điểm TB, điểm chữ và trạng thái chốt điểm. Nút “+ Ghi danh” mở màn hình chọn sinh viên; nút “Nhập điểm” mở màn hình nhập điểm; nút “In / PDF” mở bảng điểm lớp. Hình 3.9 mô tả giao diện chi tiết lớp học phần.

> **Hình 3.9. Giao diện chi tiết lớp học phần**
>
> *[Chèn ảnh: ảnh chụp màn hình chi tiết lớp học phần]*

### 3.5.3. Kiểm thử chức năng lớp học phần và ghi danh

Bảng 3.3 mô tả các trường hợp kiểm thử chính cho lớp học phần và ghi danh.

**Bảng 3.3. Kiểm thử chức năng lớp học phần và ghi danh**

| Mục đích kiểm thử | Nhóm kiểm thử | Tiêu đề | Nội dung | Kết quả mong đợi | Trạng thái |
|---|---|---|---|---|---|
| Kiểm thử mở lớp | Dữ liệu nhập vào | Mở lớp hợp lệ | Chọn môn, học kỳ, giảng viên; nhập mã lớp, sĩ số | Lớp mới được tạo | Thành công |
| Kiểm thử mở lớp | Dữ liệu nhập vào | Trùng mã lớp | Nhập mã lớp đã tồn tại | Báo lỗi “Mã lớp học phần đã tồn tại” | Thành công |
| Kiểm thử mở lớp | Dữ liệu nhập vào | Giảng viên không hợp lệ | Chọn tài khoản không phải giảng viên | Báo lỗi, không lưu | Thành công |
| Kiểm thử mở lớp | Dữ liệu nhập vào | Sĩ số ngoài khoảng | Nhập sĩ số 0 hoặc 201 | Báo lỗi, yêu cầu nhập 1–200 | Thành công |
| Kiểm thử ghi danh | Chức năng | Ghi danh thành công | Chọn 3 sinh viên chưa thuộc lớp | 3 bản ghi ghi danh được tạo, sĩ số tăng 3 | Thành công |
| Kiểm thử ghi danh | Chức năng | Vượt sĩ số | Chọn số sinh viên lớn hơn số chỗ còn trống | Bị chặn, thông báo số chỗ còn trống | Thành công |
| Kiểm thử ghi danh | Chức năng | Ghi danh trùng | Ghi danh lại sinh viên đã có trong lớp | Không tạo bản ghi trùng | Thành công |
| Kiểm thử ghi danh | Chức năng | Rút trước khi chốt | Rút sinh viên chưa có điểm chốt | Ghi danh bị xoá, sĩ số giảm | Thành công |
| Kiểm thử ghi danh | Chức năng | Rút sau khi chốt | Rút sinh viên đã chốt điểm | Bị chặn, thông báo không thể rút | Thành công |
| Kiểm thử xoá lớp | Chức năng | Xoá lớp có ghi danh | Xoá lớp đã có sinh viên | Bị chặn, thông báo không thể xoá | Thành công |
| Kiểm thử phân quyền | Chức năng | Giảng viên xem lớp khác | Giảng viên mở lớp không được phân công | Trả về 403 | Thành công |
| Kiểm thử phân quyền | Chức năng | Sinh viên xem lớp HP | Sinh viên mở `/lop-hoc-phan` | Trả về 403 | Thành công |

## 3.6. Xây dựng chức năng môn học, học kỳ (Sprint 3)

### 3.6.1. Xây dựng sản phẩm

Môn học và học kỳ tiếp tục sử dụng `DanhMucController`, nhưng có quy tắc kiểm tra riêng. Với môn học, `MonHocController` kiểm tra mã môn duy nhất, số tín chỉ từ 1 đến 6, loại môn thuộc enum `LoaiMonHoc` và số tiết nằm trong khoảng 0–200:

```php
return [
    'ma_mh' => ['required', 'string', 'max:20', Rule::unique('mon_hoc', 'ma_mh')->ignore($record?->getKey())],
    'ten_mh' => ['required', 'string', 'max:150'],
    'khoa_id' => ['nullable', 'exists:khoa,id'],
    'so_tin_chi' => ['required', 'integer', 'between:1,6'],
    'loai_mh' => ['required', Rule::enum(LoaiMonHoc::class)],
    'so_tiet_ly_thuyet' => ['nullable', 'integer', 'between:0,200'],
    'so_tiet_thuc_hanh' => ['nullable', 'integer', 'between:0,200'],
];
```

Với học kỳ, `HocKyController` kiểm tra tên kỳ thuộc danh sách cố định, số kỳ thuộc 1–3, năm học đúng định dạng `YYYY-YYYY`, ngày kết thúc sau ngày bắt đầu và số kỳ không trùng trong cùng năm học:

```php
return [
    'ten_hoc_ky' => ['required', Rule::in(['HK1', 'HK2', 'HK Hè'])],
    'hoc_ky_so' => [
        'required', 'integer', Rule::in([1, 2, 3]),
        Rule::unique('hoc_ky', 'hoc_ky_so')
            ->where(fn ($query) => $query->where('nam_hoc', request('nam_hoc')))
            ->ignore($record?->getKey()),
    ],
    'nam_hoc' => ['required', 'string', 'regex:/^\d{4}-\d{4}$/'],
    'ngay_bat_dau' => ['required', 'date'],
    'ngay_ket_thuc' => ['required', 'date', 'after:ngay_bat_dau'],
];
```

Cả hai danh mục đều dùng chung giao diện danh sách và biểu mẫu của `DanhMucController`. Nhờ cách tổ chức này, khi cần thêm một danh mục mới, nhóm chỉ phải tạo model, migration và cấu hình controller mà không phải viết lại giao diện.

### 3.6.2. Giao diện môn học, học kỳ

Giao diện môn học gồm ô tìm kiếm theo mã hoặc tên môn, bộ lọc khoa và loại môn, bảng gồm mã môn, tên môn, khoa, số tín chỉ, loại môn và thao tác. Biểu mẫu môn học có các trường mã môn, tên môn, khoa, số tín chỉ (mặc định 3), loại môn (mặc định bắt buộc), số tiết lý thuyết và thực hành.

Giao diện học kỳ gồm ô tìm kiếm theo tên kỳ hoặc năm học, bảng gồm học kỳ, số kỳ, năm học, ngày bắt đầu, ngày kết thúc và thao tác. Ngày được hiển thị theo định dạng `dd/mm/yyyy`; trường năm học có placeholder `VD: 2026-2027`. Giao diện thực tế tuân theo thiết kế đã trình bày ở Hình 2.11.

### 3.6.3. Kiểm thử chức năng môn học, học kỳ

Bảng 3.4 mô tả các trường hợp kiểm thử chính cho môn học và học kỳ.

**Bảng 3.4. Kiểm thử chức năng môn học, học kỳ**

| Mục đích kiểm thử | Nhóm kiểm thử | Tiêu đề | Nội dung | Kết quả mong đợi | Trạng thái |
|---|---|---|---|---|---|
| Kiểm thử môn học | Dữ liệu nhập vào | Thêm môn hợp lệ | Nhập mã, tên, số tín chỉ 3, chọn khoa và loại môn | Môn mới được thêm vào danh sách | Thành công |
| Kiểm thử môn học | Dữ liệu nhập vào | Trùng mã môn | Nhập mã môn đã tồn tại | Báo lỗi “Mã môn đã tồn tại” | Thành công |
| Kiểm thử môn học | Dữ liệu nhập vào | Số tín chỉ ngoài khoảng | Nhập 0 hoặc 7 tín chỉ | Báo lỗi, yêu cầu nhập 1–6 | Thành công |
| Kiểm thử môn học | Dữ liệu nhập vào | Loại môn không hợp lệ | Gửi giá trị ngoài enum | Báo lỗi, không lưu | Thành công |
| Kiểm thử môn học | Chức năng | Lọc theo khoa, loại môn | Chọn khoa và loại môn | Danh sách đúng điều kiện | Thành công |
| Kiểm thử học kỳ | Dữ liệu nhập vào | Thêm học kỳ hợp lệ | Chọn HK1, số kỳ 1, năm 2026-2027, ngày hợp lệ | Học kỳ mới được thêm | Thành công |
| Kiểm thử học kỳ | Dữ liệu nhập vào | Trùng số kỳ trong năm | Thêm HK1 lần thứ hai cho cùng năm học | Báo lỗi, không lưu | Thành công |
| Kiểm thử học kỳ | Dữ liệu nhập vào | Sai định dạng năm học | Nhập `2026/2027` | Báo lỗi định dạng `YYYY-YYYY` | Thành công |
| Kiểm thử học kỳ | Dữ liệu nhập vào | Ngày kết thúc trước ngày bắt đầu | Chọn ngày kết thúc nhỏ hơn ngày bắt đầu | Báo lỗi, yêu cầu ngày kết thúc sau ngày bắt đầu | Thành công |
| Kiểm thử xoá | Chức năng | Xoá môn đang được sử dụng | Xoá môn đã có lớp học phần | Bị chặn, thông báo không thể xoá | Thành công |
| Kiểm thử xoá | Chức năng | Xoá học kỳ đang được sử dụng | Xoá học kỳ đã có lớp học phần | Bị chặn, thông báo không thể xoá | Thành công |
| Kiểm thử giao diện | Giao diện | Hiển thị ngày | Mở danh sách học kỳ | Ngày hiển thị đúng `dd/mm/yyyy` | Thành công |

## 3.7. Xây dựng chức năng nhập điểm, thông báo (Sprint 4)

### 3.7.1. Xây dựng sản phẩm

Nghiệp vụ tính điểm được tập trung trong `DiemService`. Phương thức `tinh` nhận điểm quá trình và điểm thi, tính điểm trung bình theo trọng số trong `config/diem.php`, quy đổi điểm chữ và điểm hệ 4, đồng thời xác định trạng thái đạt:

```php
public function tinh(?float $quaTrinh, ?float $thi): array
{
    if ($quaTrinh === null || $thi === null) {
        return ['diem_tb' => null, 'diem_chu' => null, 'diem_he4' => null, 'dat' => null];
    }

    $tb = round(
        $quaTrinh * (float) config('diem.trong_so_qua_trinh')
        + $thi * (float) config('diem.trong_so_thi'),
        2
    );

    $quyDoi = $this->quyDoi($tb);

    return [
        'diem_tb' => $tb,
        'diem_chu' => $quyDoi['chu'],
        'diem_he4' => (float) $quyDoi['he4'],
        'dat' => $tb >= (float) config('diem.diem_dat'),
    ];
}

public function quyDoi(float $diemTb): array
{
    foreach (config('diem.quy_doi') as $row) {
        if ($diemTb >= (float) $row['tu']) {
            return ['chu' => $row['chu'], 'he4' => (float) $row['he4']];
        }
    }

    return ['chu' => 'F', 'he4' => 0.0];
}
```

`DiemController::update` validate mảng điểm, kiểm tra lớp đã chốt hay chưa, sau đó lưu điểm trong một transaction. Với mỗi ghi danh, controller gọi `DiemService`, dùng `updateOrCreate` để tạo mới hoặc cập nhật bộ điểm, ghi lại người nhập và thời điểm nhập:

```php
$data = $request->validate([
    'grades' => ['required', 'array'],
    'grades.*.diem_qua_trinh' => ['nullable', 'numeric', 'between:0,10'],
    'grades.*.diem_thi' => ['nullable', 'numeric', 'between:0,10'],
]);

$locked = $course->enrollments()
    ->whereHas('grade', fn ($query) => $query->whereNotNull('khoa_luc'))
    ->exists();

if ($locked) {
    return back()->with('error', 'Lớp đã chốt điểm. Hãy mở khoá trước khi sửa.');
}

DB::transaction(function () use ($course, $data, $diem, $request): void {
    foreach ($data['grades'] as $enrollmentId => $row) {
        $enrollment = $course->enrollments()->whereKey($enrollmentId)->first();

        if (! $enrollment) {
            continue;
        }

        $ketQua = $diem->tinh($this->toFloat($row['diem_qua_trinh'] ?? null), $this->toFloat($row['diem_thi'] ?? null));

        Diem::updateOrCreate(
            ['ghi_danh_id' => $enrollment->id],
            [
                'diem_qua_trinh' => $this->toFloat($row['diem_qua_trinh'] ?? null),
                'diem_thi' => $this->toFloat($row['diem_thi'] ?? null),
                'diem_tb' => $ketQua['diem_tb'],
                'diem_chu' => $ketQua['diem_chu'],
                'diem_he4' => $ketQua['diem_he4'],
                'dat' => $ketQua['dat'],
                'nguoi_nhap_id' => $request->user()->id,
                'nhap_luc' => now(),
            ]
        );
    }
});
```

Khi chốt điểm, controller tạo bộ điểm rỗng cho mọi ghi danh chưa có điểm, sau đó cập nhật `khoa_luc` cho toàn bộ ghi danh của lớp. Khi mở khoá, controller kiểm tra vai trò quản trị viên/giáo vụ rồi đặt `khoa_luc = NULL`. Nhờ vậy, việc sửa điểm sau khi chốt chỉ có thể thực hiện bởi người có quyền.

> **Hình 3.10. Mã nguồn tính điểm**
>
> *[Chèn ảnh: ảnh chụp `DiemService` và `DiemController` trong Visual Studio Code]*

### 3.7.2. Giao diện nhập điểm và thông báo

Màn hình nhập điểm hiển thị thông tin lớp, học kỳ, sĩ số và bảng sinh viên. Hai cột điểm quá trình và điểm thi là ô nhập số có `step="0.01"`, `min="0"`, `max="10"`. Các cột điểm TB, điểm chữ, điểm hệ 4 do hệ thống tính và chỉ hiển thị, không cho nhập. Khi lớp đã chốt, các ô nhập bị vô hiệu hoá và hiển thị nhãn “Đã chốt điểm”; quản trị viên/giáo vụ thấy nút “Mở khoá”. Hình 3.11 mô tả giao diện nhập điểm.

> **Hình 3.11. Giao diện nhập điểm**
>
> *[Chèn ảnh: ảnh chụp màn hình nhập điểm]*

Giao diện soạn thông báo gồm tiêu đề, nội dung, đối tượng nhận và các ô chọn tương ứng. Khi chọn “Theo khoa”, ô chọn khoa hiện ra; khi chọn “Theo lớp học phần”, ô chọn lớp HP hiện ra; các ô không liên quan được ẩn bằng JavaScript. Hộp thư hiển thị danh sách thông báo kèm trạng thái đã đọc/chưa đọc và nút “Đánh dấu tất cả đã đọc”. Hình 3.12 mô tả giao diện hộp thư.

> **Hình 3.12. Giao diện hộp thư**
>
> *[Chèn ảnh: ảnh chụp màn hình hộp thư]*

### 3.7.3. Kiểm thử chức năng nhập điểm và thông báo

Bảng 3.5 mô tả các trường hợp kiểm thử chính cho nhập điểm, chốt điểm và thông báo.

**Bảng 3.5. Kiểm thử chức năng nhập điểm và thông báo**

| Mục đích kiểm thử | Nhóm kiểm thử | Tiêu đề | Nội dung | Kết quả mong đợi | Trạng thái |
|---|---|---|---|---|---|
| Kiểm thử tính điểm | Dữ liệu nhập vào | Điểm đạt | Nhập QT = 8,0; thi = 9,0 | TB = 8,60; chữ A; hệ 4 = 4,00; đạt | Thành công |
| Kiểm thử tính điểm | Dữ liệu nhập vào | Điểm không đạt | Nhập QT = 3,0; thi = 4,0 | TB = 3,60; chữ F; hệ 4 = 0,00; không đạt | Thành công |
| Kiểm thử tính điểm | Dữ liệu nhập vào | Thiếu một đầu điểm | Chỉ nhập điểm quá trình | TB, chữ, hệ 4, đạt đều để trống | Thành công |
| Kiểm thử tính điểm | Dữ liệu nhập vào | Điểm ngoài khoảng | Nhập 10,5 hoặc -1 | Báo lỗi “Điểm phải từ 0 đến 10” | Thành công |
| Kiểm thử chốt điểm | Chức năng | Chốt điểm | Nhấn “Chốt điểm” và xác nhận | Toàn bộ bộ điểm có `khoa_luc`, ô nhập bị khoá | Thành công |
| Kiểm thử chốt điểm | Chức năng | Sửa sau khi chốt | Giảng viên sửa điểm lớp đã chốt | Bị chặn, thông báo mở khoá trước | Thành công |
| Kiểm thử chốt điểm | Chức năng | Mở khoá | Quản trị viên/giáo vụ nhấn “Mở khoá” | `khoa_luc = NULL`, sửa được điểm | Thành công |
| Kiểm thử phân quyền | Chức năng | Giảng viên sửa lớp khác | Giảng viên mở màn hình điểm lớp không phụ trách | Trả về 403 | Thành công |
| Kiểm thử thông báo | Chức năng | Gửi theo lớp | Chọn đối tượng “Theo lớp hành chính” | Số người nhận đúng, thông báo xuất hiện trong hộp thư | Thành công |
| Kiểm thử thông báo | Chức năng | Không có người nhận | Chọn lớp không có sinh viên | Báo lỗi, giữ nội dung đã nhập | Thành công |
| Kiểm thử hộp thư | Chức năng | Đọc thông báo | Mở chi tiết thông báo | `da_doc = true`, hiển thị thời điểm đọc | Thành công |
| Kiểm thử hộp thư | Chức năng | Đánh dấu tất cả | Nhấn “Đánh dấu tất cả đã đọc” | Tất cả thông báo chuyển sang đã đọc | Thành công |

## 3.8. Xây dựng chức năng thống kê, báo cáo (Sprint 5)

### 3.8.1. Xây dựng sản phẩm

Các số liệu bảng điều khiển được tổng hợp trong `ThongKeService::admin`. Service sử dụng `Cache::remember` để lưu kết quả trong 5 phút, sau đó tính các thẻ số liệu và chạy các truy vấn `JOIN`, `GROUP BY` cho sinh viên theo khoa, sinh viên theo ngành, tỉ lệ đạt – rớt và điểm trung bình theo học kỳ:

```php
return Cache::remember('dashboard.admin', now()->addMinutes(5), function (): array {
    $cards = [
        'sinh_vien' => SinhVien::query()->where('trang_thai', TrangThaiSinhVien::DANG_HOC->value)->count(),
        'lop_hp' => LopHocPhan::query()->where('trang_thai', TrangThaiLopHocPhan::MO->value)->count(),
        'mon_hoc' => MonHoc::query()->count(),
        'giang_vien' => NguoiDung::query()
            ->where('vai_tro', VaiTro::GIANG_VIEN->value)
            ->where('trang_thai', true)
            ->count(),
    ];

    $svTheoKhoa = DB::table('sinh_vien')
        ->join('lop', 'sinh_vien.lop_id', '=', 'lop.id')
        ->join('nganh', 'lop.nganh_id', '=', 'nganh.id')
        ->join('khoa', 'nganh.khoa_id', '=', 'khoa.id')
        ->whereNull('sinh_vien.deleted_at')
        ->where('sinh_vien.trang_thai', TrangThaiSinhVien::DANG_HOC->value)
        ->select('khoa.ten_khoa', DB::raw('COUNT(*) AS total'))
        ->groupBy('khoa.ten_khoa')
        ->orderByDesc('total')
        ->pluck('total', 'ten_khoa')
        ->all();

    // ... các truy vấn svTheoNganh, datRot, diemTheoKy

    return compact('cards', 'svTheoKhoa', 'svTheoNganh', 'datRot', 'diemTheoKy');
});
```

GPA được tính trong `GpaService::tinh`. Service lấy các bộ điểm đã có điểm hệ 4 (và chỉ lấy điểm đã chốt khi phục vụ cổng sinh viên), chọn điểm cao nhất cho mỗi môn, sau đó tính trung bình có trọng số theo số tín chỉ. Kết quả trả về gồm GPA, tổng tín chỉ, tín chỉ đạt, xếp loại và danh sách môn học:

```php
// Môn học lại: chỉ lấy lần có điểm hệ 4 cao nhất.
if ($hienTai !== null && $diemHe4 <= $hienTai['diem_he4']) {
    continue;
}

// ...
$tongTinChi = array_sum(array_column($theoMon, 'so_tin_chi'));
$tongDiem = array_sum(array_map(
    fn (array $mon): float => $mon['diem_he4'] * $mon['so_tin_chi'],
    $theoMon
));

$gpa = $tongTinChi > 0 ? round($tongDiem / $tongTinChi, 2) : 0.0;

return [
    'gpa' => $gpa,
    'tong_tin_chi' => $tongTinChi,
    'tin_chi_dat' => $tinChiDat,
    'xep_loai' => $this->xepLoai($gpa),
    'mon_hoc' => array_values($theoMon),
];
```

Xếp loại học lực được xác định bằng biểu thức `match`:

```php
public function xepLoai(float $gpa): string
{
    return match (true) {
        $gpa >= 3.60 => 'Xuất sắc',
        $gpa >= 3.20 => 'Giỏi',
        $gpa >= 2.50 => 'Khá',
        $gpa >= 2.00 => 'Trung bình',
        default => 'Yếu',
    };
}
```

Báo cáo phiếu điểm và bảng điểm lớp sử dụng layout `bo-cuc.in`, lấy dữ liệu qua `BaoCaoController`. Xuất danh sách sinh viên được xử lý trong `SinhVienController::export` bằng `response()->streamDownload`, ghi BOM UTF-8 ở đầu file để Excel hiển thị đúng tiếng Việt.

> **Hình 3.13. Mã nguồn thống kê**
>
> *[Chèn ảnh: ảnh chụp `ThongKeService` và `GpaService` trong Visual Studio Code]*

### 3.8.2. Giao diện thống kê và báo cáo

Bảng điều khiển của quản trị viên/giáo vụ gồm bốn thẻ số liệu: sinh viên đang học, lớp học phần đang mở, môn học, giảng viên. Hai khối biểu đồ thanh hiển thị sinh viên theo khoa và sinh viên theo ngành (top 6). Bên dưới là bảng tỉ lệ đạt – rớt theo môn và bảng điểm trung bình theo học kỳ. Khi chưa có dữ liệu, mỗi khối hiển thị dòng “Chưa có dữ liệu” thay vì để trống.

Bảng điều khiển của giảng viên hiển thị danh sách lớp phụ trách kèm sĩ số, trạng thái và số lớp chưa nhập điểm. Bảng điều khiển của sinh viên hiển thị GPA tích luỹ, tín chỉ đạt/tổng tín chỉ, xếp loại, số môn đã có điểm và bảng kết quả gần đây. Giao diện bảng điểm sinh viên có bộ lọc theo học kỳ, bảng điểm chi tiết và phần tổng hợp GPA. Hình 3.14 mô tả giao diện bảng điểm sinh viên.

> **Hình 3.14. Giao diện bảng điểm sinh viên**
>
> *[Chèn ảnh: ảnh chụp màn hình bảng điểm của sinh viên]*

Báo cáo phiếu điểm và bảng điểm lớp sử dụng layout in tối giản, không có sidebar, có tiêu đề trường/hệ thống, thông tin sinh viên hoặc lớp, bảng điểm và phần tổng hợp. Nút “In / Lưu PDF” gọi `window.print()`; khi in, CSS ẩn nút và các thành phần không cần thiết. Hình 3.15 mô tả bản in bảng điểm lớp học phần.

> **Hình 3.15. Bản in bảng điểm lớp học phần**
>
> *[Chèn ảnh: ảnh chụp bản in hoặc bản xem trước PDF bảng điểm lớp]*

### 3.8.3. Kiểm thử chức năng thống kê, báo cáo

Bảng 3.6 mô tả các trường hợp kiểm thử chính cho thống kê và báo cáo.

**Bảng 3.6. Kiểm thử chức năng thống kê, báo cáo**

| Mục đích kiểm thử | Nhóm kiểm thử | Tiêu đề | Nội dung | Kết quả mong đợi | Trạng thái |
|---|---|---|---|---|---|
| Kiểm thử bảng điều khiển | Dữ liệu | Thẻ số liệu | So sánh số trên thẻ với dữ liệu trong database | Số liệu khớp chính xác | Thành công |
| Kiểm thử bảng điều khiển | Dữ liệu | Sinh viên theo khoa | Thêm sinh viên vào một khoa, tải lại dashboard | Số lượng và thanh biểu đồ cập nhật sau khi hết cache | Thành công |
| Kiểm thử bảng điều khiển | Dữ liệu | Tỉ lệ đạt – rớt | Nhập điểm đạt và không đạt cho một môn | Bảng đạt – rớt hiển thị đúng số lượng | Thành công |
| Kiểm thử bảng điều khiển | Dữ liệu | Điểm TB theo kỳ | Nhập điểm cho hai học kỳ | Điểm trung bình từng kỳ hiển thị đúng | Thành công |
| Kiểm thử GPA | Dữ liệu | GPA và xếp loại | Sinh viên có các môn điểm A, B, C | GPA tính đúng trọng số tín chỉ, xếp loại đúng | Thành công |
| Kiểm thử GPA | Dữ liệu | Môn học lại | Sinh viên có hai lần học cùng môn | Chỉ lấy lần có điểm hệ 4 cao nhất | Thành công |
| Kiểm thử phân quyền | Chức năng | Sinh viên xem điểm người khác | Sinh viên mở phiếu điểm của sinh viên khác | Trả về 403 | Thành công |
| Kiểm thử phân quyền | Chức năng | Giảng viên xem báo cáo lớp khác | Giảng viên mở bảng điểm lớp không phụ trách | Trả về 403 | Thành công |
| Kiểm thử báo cáo | Chức năng | In phiếu điểm | Mở phiếu điểm, chọn “In / Lưu PDF” | Hộp thoại in mở, bản in đúng bố cục | Thành công |
| Kiểm thử báo cáo | Chức năng | In bảng điểm lớp | Mở bảng điểm lớp, chọn in | Bảng điểm đầy đủ, không có menu | Thành công |
| Kiểm thử xuất CSV | Chức năng | Xuất danh sách sinh viên | Áp dụng bộ lọc và chọn xuất CSV | File CSV đúng dữ liệu, tiếng Việt hiển thị tốt trong Excel | Thành công |
| Kiểm thử giao diện | Giao diện | Không có dữ liệu | Xoá hết dữ liệu thử nghiệm, mở dashboard | Hiển thị “Chưa có dữ liệu”, không phát sinh lỗi | Thành công |

# TÀI LIỆU THAM KHẢO

[1] Lê Văn Phùng, *Kỹ nghệ phần mềm*, NXB Thông tin và Truyền thông, 2014.

[2] Lê Văn Phùng, Lê Hương Giang, *Kỹ nghệ phần mềm nâng cao*, NXB Thông tin và Truyền thông, 2015.

[3] Đoàn Văn Ban, Nguyễn Thị Tĩnh, *Giáo trình phân tích thiết kế hệ thống hướng đối tượng bằng UML*, NXB Đại học Sư phạm, 2011.

[4] Nguyễn Văn Ba, *Phân tích và thiết kế hệ thống thông tin*, NXB Đại học Quốc gia Hà Nội, 2002.

[5] Vũ Thanh Lịch, *PHP và MySQL căn bản*, NXB Lao Động – Xã Hội, 2019.

[6] Nguyễn Phú Thịnh, *Lập trình PHP cơ bản và nâng cao*, NXB Hồng Đức, 2018.

[7] Nguyễn Đức Mạnh, *Học lập trình web với PHP và MySQL*, NXB Giao Thông Vận Tải, 2017.

[8] Ian Sommerville, *Software Engineering*, Ninth Edition, Addison-Wesley, 2011.

[9] Scott Tilley, Harry J. Rosenblatt, *Systems Analysis and Design*, Shelly Cashman Series, 11th Edition, 2016.

[10] Laravel Documentation, *Laravel 13.x Documentation*, https://laravel.com/docs, truy cập tháng 11/2026.

[11] Tailwind Labs, *Tailwind CSS Documentation*, https://tailwindcss.com/docs, truy cập tháng 11/2026.

[12] Oracle, *MySQL 8.0 Reference Manual*, https://dev.mysql.com/doc/, truy cập tháng 11/2026.

[13] The PHP Group, *PHP Manual*, https://www.php.net/manual/en/, truy cập tháng 11/2026.

---

*— HẾT —*
