Nếu bạn không muốn sử dụng bộ cài hoặc không dùng Windows thì có thể tự cài thủ công như sau:

# 1. Tải và cài [Obsidian](https://obsidian.md/) và [Git](https://git-scm.com/download/) 
# 2. Clone vault 
Bật terminal lên và nhập vào những dòng sau:
```
git config --global core.quotePath false
git config --global core.longpaths true
git config --global core.autocrlf true
git config --global core.safecrlf false

git clone https://github.com/QuaCau-TheSphere/LandofSpheres "%vaultPath%"
git config --global --add safe.directory *
```


# 3. Tải và copy hết tất cả những [file này](https://github.com/QuaCau-TheSphere/LOS-Installer/tree/main/Setup/SFX/B%E1%BB%99%20c%C3%A0i%20ch%C3%ADnh/Resources/.obsidian) vào thư mục `.obsidian` tại nơi cài.