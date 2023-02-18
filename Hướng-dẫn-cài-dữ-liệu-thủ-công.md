Nếu bạn không muốn sử dụng bộ cài hoặc không dùng Windows thì có thể tự cài thủ công như sau:

# 1. Tải và cài [Obsidian](https://obsidian.md/) và [Git](https://git-scm.com/download/) 
# 2. Tải kho dữ liệu
Bật terminal lên và nhập vào những lệnh sau:
```
git config --global core.quotePath false
git config --global core.longpaths true
git config --global core.autocrlf true
git config --global core.safecrlf false
```

Ở lệnh tiếp theo, thay `D:\` bằng đường dẫn bạn muốn lưu dữ liệu vào (VD: `D:\folder A\folder B\`). Lưu ý cần có dấu `\` ở sau cùng để đường dẫn hoàn chỉnh có dạng `D:\folder A\folder B\Obsidian và Git cho quản lý dự án`. Máy Mac dùng `/` thay cho `\`.
```
git clone https://github.com/QuaCau-TheSphere/LandofSpheres "D:\Land of Spheres"
git config --global --add safe.directory *
```

# 3. Thiết lập cho kho dữ liệu
Tải và copy hết tất cả những [file này](https://github.com/QuaCau-TheSphere/LOS-Installer/tree/main/Setup/SFX/B%E1%BB%99%20c%C3%A0i%20ch%C3%ADnh/Resources/.obsidian) vào thư mục `.obsidian` tại nơi cài.

# 4. Mở bản đồ
Khi mở vault xem file `== Bản đồ dành cho người mới ==` trước.