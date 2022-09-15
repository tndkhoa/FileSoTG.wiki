# I. Lần đầu mở sổ, quay hoài không lên 
Mở 1 excel lên (đừng mở file sổ) rồi chọn File - > options -> Trust center - > Trust center settings - > chọn Macro Settings -> Tích vào Trust access ...!

[Lỗi không mở được File sổ](https://imgur.com/qVfG7m3)

# II. Lỗi Could not load some object
[Lỗi Could not load some object](https://imgur.com/21QOIEx)
Thì làm theo cách sau :

Down file MSCOMCTL.OCX (https://drive.google.com/open?id=1f4jYdZRhhB-vXqlgiddO2esMIrP4EkRs)
Chép vào thư mục “C:\WINDOWS\SYSWOW64”

Nhấn nút window, nhấn cmd , click chuột phải vào Command Prompt chọn “Run as Administrator”
[Command Prompt](https://imgur.com/bKz8tqR)

Dán 2 dòng lệnh sau vào :
cd C:\WINDOWS\SYSWOW64    (Nhấn Enter)

REGSVR32 MSCOMCTL.OCX   (Nhấn Enter)

Nếu máy báo :
"DLL ..... succeeded" 
[Thành Công](https://imgur.com/Vn5WWlV)

Nghĩa là đã thành công. Khởi động lại Excel





# III. Lỗi MAC ...
Cài đặt Addin Solver
Vào File – Options – Addins – Go - chọn Solver Add-in

# IV. Excel chậm
Các bạn sau khi cài Office 2019 Cần làn các thao tác sau để File chạy nhanh hơn 
1. File>Options>Advanced>Display, Sau đó check "Disable Hardware Graphics Acceleration"
2. Chọn Default Printer là Microsoft Print to PDF (Không chọn máy in mạng, vì rất dể gây chậm). Lúc in thì mình mới chọn máy in.
3. Nên đặt các file trên máy tính của mình rồi mới thao tác, hạn chế thao tác file ngay trên server.
4. File > Account > (Account Privacy) Manage Settings > Bỏ chọn Enable Optional Connected expriences, bỏ chọn Optinal Diagnostic data, Let Office download online content...


# V. Lỗi chặn marco trên Sharepoints hoặc máy chủ :
Nhấn nút Windown, nhấn "Internet options" ->Chọn tab "Security" -> Chọn Trusted Sites -> Nhấn nút "Sites" -> ĐIền vào ô Add this website ... từng nội dung sau : (Nhớ bỏ tích Require server verification ... trước khi add)

file://192.168.1.250/data

https://dailythuetruonggia-my.sharepoint.com

https://dailythuetruonggia.sharepoint.com

