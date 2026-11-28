Đồ án Game Robot Xếp kho Unity
ROBOT XẾP KHO
Game giải đố 2D một người chơi · Unity 6000.6.11f1 · C#

Mở mã nguồn
1. Giải nén gói dự án. Trong Unity Hub chọn Add > Add project from disk và chọn thư mục RobotXepKho chứa Assets, Packages, ProjectSettings.
2. Mở bằng Unity Editor 6000.6.11f1. Trong Project, mở Assets/Kho.unity rồi nhấn Play.
3. Để xuất bản Windows, chọn Robot xếp kho > Tạo bản Windows. Bản chạy nằm trong thư mục Build của dự án.

Chơi bản Windows
Giải nén toàn bộ gói Windows riêng rồi chạy RobotXepKho.exe. Giữ tệp thực thi cùng RobotXepKho_Data và các thư viện đi kèm.

Luật chơi
Robot đi hoặc đẩy một kiện theo bốn hướng bằng mũi tên, WASD hoặc nút trên màn hình. Đẩy hết kiện vào các dấu cộng để mở kho tiếp theo. Không thể kéo kiện hay đẩy hai kiện cùng lúc. Z hoàn tác, R đặt lại kho. Mỗi màn có ba tim. Va tường, đi vào ô ngõ cụt, đẩy kiện bị chặn hoặc đẩy vào thế kẹt được phát hiện sẽ mất một tim và bật về ô trước. Hoàn tác không hồi tim. Khi hết tim, nhấn R để chơi lại màn đó. Tiến độ được giữ trong phiên hiện tại.

Kiểm tra độc lập
Thư mục KiemThu chứa chương trình C# kiểm tra luật chơi và lời giải của 30 màn. Trên Windows, chạy KiemThu/KiemTra.cmd để biên dịch cùng chính tệp Warehouse.cs và chạy lại các phép kiểm tra.

Phân tích và thiết kế game Robot xếp kho
1  Giới thiệu game
Robot xếp kho là game giải đố 2D dành cho một người chơi, được xây dựng bằng Unity. Người chơi vận hành một robot trong nhà kho để đưa các kiện hàng đến những ô được đánh dấu trên sàn. Robot chỉ đẩy được hàng về phía trước. Muốn đổi hướng một kiện, người chơi phải tìm đường vòng sang mặt khác của kiện đó.
2  Thiết kế bàn chơi
Mỗi nhà kho được chia thành các ô vuông. Tường giới hạn lối đi và quyết định phía nào của kiện hàng robot có thể tiếp cận. Mỗi ô đích nhận được một kiện bất kỳ. Để hoàn thành màn, tất cả các ô đích phải có hàng cùng lúc.
Bàn chơi sử dụng đồ họa pixel nhìn từ trên xuống. Kiện hàng có màu vàng và chuyển sang xanh khi nằm trên ô đích. Bên cạnh bàn chơi, người chơi có thể theo dõi ba thông tin gồm số tim còn lại, số bước đã đi và số kiện đang ở đúng vị trí.
3  Ví dụ ở màn đầu tiên
Robot xuất phát ngay bên trái kiện hàng. Người chơi nhấn phím phải hai lần. Lần đầu, kiện tiến sát ô đích. Lần thứ hai, kiện nằm trên dấu cộng và màn chơi kết thúc.

Hình 1. Bố trí màn 1 lúc xuất phát, sau bước thứ nhất và sau bước thứ hai.

4  Các quy luật chơi chính
Di chuyển. Mỗi lần nhấn phím mũi tên, W, A, S, D hoặc nút hướng trên màn hình, robot đi một ô theo hướng tương ứng. Một bước đi hợp lệ, kể cả bước có đẩy kiện, làm bộ đếm tăng một.
Đẩy kiện. Robot phải đứng sát kiện và đẩy theo đường thẳng. Ô kế tiếp theo hướng đẩy phải trống. Robot tiến vào vị trí cũ của kiện. Người chơi chỉ đẩy được một kiện mỗi lần và không thể kéo kiện về phía mình.
Mất tim và bật lùi. Mỗi màn bắt đầu với ba tim. Robot mất một tim khi va tường, bước vào ngõ cụt chỉ có một lối ra hoặc cố đẩy kiện bị tường hay kiện khác chặn. Game cũng trừ một tim nếu phát hiện cú đẩy làm kẹt hàng, chẳng hạn khi kiện sắp lọt vào góc kín ngoài ô đích. Robot bật về ô trước, kiện giữ nguyên vị trí và bộ đếm bước giữ nguyên.
Hoàn tác và chơi lại. Khi còn tim, nhấn Z để hoàn tác bước hợp lệ gần nhất. Robot và kiện vừa đẩy trở về vị trí trước bước đó. Số tim đã mất vẫn được giữ nguyên. Nhấn R để xếp lại toàn bộ màn hiện tại và bắt đầu với ba tim.
Thắng và thua. Khi mọi kiện cùng nằm trên các ô đích, người chơi được chuyển sang màn kế tiếp. Nếu hết tim, robot dừng di chuyển và người chơi cần chơi lại màn hiện tại. Xếp xong kho thứ 30 là hoàn thành trò chơi.
5  Thiết kế độ khó qua 30 màn
Các màn được sắp theo số bước tối thiểu cần để giải. Màn 1 cần 2 bước, màn 10 cần 11 bước, màn 20 cần 21 bước và màn 30 cần 31 bước. Người chơi vẫn có thể hoàn thành màn bằng một đường đi dài hơn.
Ở màn có nhiều kiện, thứ tự đẩy trở thành một phần của câu đố. Chẳng hạn, một kiện dừng ngay trước lối hẹp có thể che mất chỗ robot cần đứng để đẩy kiện thứ hai. Người chơi phải quan sát cả đường đi của kiện lẫn khoảng trống cho robot quay lại.
