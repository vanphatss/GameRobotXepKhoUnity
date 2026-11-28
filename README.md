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


