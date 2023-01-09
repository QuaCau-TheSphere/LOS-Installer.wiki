[1. Tôi không tải được bộ cài](https://github.com/QuaCau-TheSphere/LOS-Installer/wiki/1.-T%C3%B4i-kh%C3%B4ng-t%E1%BA%A3i-%C4%91%C6%B0%E1%BB%A3c-b%E1%BB%99-c%C3%A0i "1. Tôi không tải được bộ cài · QuaCau-TheSphere/LOS-Installer Wiki")

[2. Bộ cài báo tôi chưa cài winget](https://github.com/QuaCau-TheSphere/LOS-Installer/wiki/2.-B%E1%BB%99-c%C3%A0i-b%C3%A1o-t%C3%B4i-ch%C6%B0a-c%C3%A0i-winget "2. Bộ cài báo tôi chưa cài winget · QuaCau-TheSphere/LOS-Installer Wiki")

[3. Bộ cài chỉ chạy được hết phần chuẩn bị thì không làm gì nữa](https://github.com/QuaCau-TheSphere/LOS-Installer/wiki/3.-B%E1%BB%99-c%C3%A0i-ch%E1%BB%89-ch%E1%BA%A1y-%C4%91%C6%B0%E1%BB%A3c-h%E1%BA%BFt-ph%E1%BA%A7n-chu%E1%BA%A9n-b%E1%BB%8B-th%C3%AC-kh%C3%B4ng-l%C3%A0m-g%C3%AC-n%E1%BB%AFa "3. Bộ cài chỉ chạy được hết phần chuẩn bị thì không làm gì nữa · QuaCau-TheSphere/LOS-Installer Wiki")

[Tôi đã thử mọi cách nhưng đều không thể bật được màn hình cài đặt](https://github.com/QuaCau-TheSphere/LOS-Installer/wiki/T%C3%B4i-%C4%91%C3%A3-th%E1%BB%AD-m%E1%BB%8Di-c%C3%A1ch-nh%C6%B0ng-%C4%91%E1%BB%81u-kh%C3%B4ng-th%E1%BB%83-b%E1%BA%ADt-%C4%91%C6%B0%E1%BB%A3c-m%C3%A0n-h%C3%ACnh-c%C3%A0i-%C4%91%E1%BA%B7t "Tôi đã thử mọi cách nhưng đều không thể bật được màn hình cài đặt · QuaCau-TheSphere/LOS-Installer Wiki")

# Tôi không tải được bộ cài
Theo quy định của Microsoft, các phần mềm khi cài đặt cần phải có một chứng chỉ ký mã hoá ([code signing certificate](https://www.youtube.com/watch?v=K98SSsKfcNs)). Hiện nay bọn mình chưa có tiền để mua chứng chỉ này, nên Windows sẽ rất gắt gao trong việc sử dụng nó. 

Một số trình duyệt khi bấm vào sẽ hiện thông báo này:  
![](https://i.imgur.com/apKjHxym.png) 

Bấm vào dấu 3 chấm để tải về:  
![](https://i.imgur.com/uJ4oa8bm.png) 

Trình duyệt sẽ rất cố gắng để không cho bạn tải xuống, bằng cách hỏi lại lần nữa nhưng lần này lại giấu đi nút cho phép. Bạn phải bấm vào *Show more* để thấy được:  
![](https://i.imgur.com/6cQcAGYm.png) 

Bạn có thể phụ bọn mình báo cho Microsoft biết đây là file an toàn bằng cách bấm *Report this app as safe* ở dòng ở giữa:  
![](https://i.imgur.com/3qAR3KQm.png) 

Sau khi tải về bạn hãy bật file lên. Windows vẫn sẽ tiếp tục hỏi bạn tiếp:  
![](https://i.imgur.com/gWyTfdbm.png) 

Bấm vào *More info* để thấy được nút *Run anyway*:  
![](https://i.imgur.com/SAzsiVXm.png) 

# Windows không cho tôi chạy bộ cài
Sau khi hết Windows Defender Smartscreen hỏi thì sẽ đến User Account Control hỏi:  
![](https://i.imgur.com/SPwOzSH.png)

Trong quá trình cài thì bộ cài cũng sẽ cài thêm những phần mềm quan trọng khác như Obsidian, Git, và màn hình này sẽ tiếp tục bật ra. Nếu bạn không muốn bị phiền nhiễu thì có thể bấm vào *Show more details* để có thể tiếp tục bấm vào *Change when these notifications appear*:  
![](https://i.imgur.com/WVL0aBz.png)

Kéo thanh trượt xuống dưới cùng (*Never notify*) rồi bấm *OK*:  
![](https://i.imgur.com/ekX1nsZ.png) 

Chọn *Yes*:  
![](https://i.imgur.com/gIE83ar.png)

Bấm đúp vào bộ cài để chạy lần nữa. Nếu suôn sẻ máy sẽ bật lên màn hình chuẩn bị cho bộ cài:  
![](https://i.imgur.com/b2t0jLK.png) 


# Bộ cài chỉ hiện một cửa sổ đen rồi hết
Nếu bạn chỉ chạy được tới đây rồi không thấy gì nữa:  
![Màn hình đen của cmd cho script "Chuẩn bị"](https://i.imgur.com/ovgzl6K.png)

thì có thể đây là do các chương trình quét virus nhận nhầm. Hãy **tạm ngừng các chương trình quét virus** rồi thử lại. 

## Cách tắt Windows Security có sẵn trên máy
Bấm đúp vào icon của Windows Security trên thanh taskbar:  
![](https://winaero.com/blog/wp-content/uploads/2017/03/Windows-Defender-Security-Center-icon.png) 

Ở mục *Virus & threat protection settings*, chọn *Manage settings*:  
![](https://i.imgur.com/yrwjMLLm.png) 

Tắt *Real-time protection* như trong hình:  
![](https://i.imgur.com/FszcWF6m.png) 
