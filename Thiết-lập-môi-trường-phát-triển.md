Phần này liệt kê các công cụ cần cài đặt trước khi bắt đầu phát triển một ứng dụng thực tại trộn trên nền tảng Windows. 

# ARToolKit SDK
ARToolKit là bộ công cụ phát triển mã nguồn mở giúp xây dựng các ứng dụng thực tại trộn một cách dễ dàng. Download ARToolKit SDK tại <http://artoolkit.org/download-artoolkit-sdk>.
Phiên bản sử dụng trong hướng dẫn này là ARToolKit v5.3.1 trên Windows (Visual Studio 2013). Sau khi tải xong, chạy file cài đặt với các thiết lập mặc định.  

# Visual Studio
Visual Studio là một IDE mạnh mẽ để phát triển các dự án C/C++. Do các thư viện cần sử dụng được build trên Visual Studio 2013 nên cài đặt Visual Studio Community 2013 để không mất công build lại. Download tại <https://go.microsoft.com/fwlink/?LinkId=517284>. 
Chạy file cài đặt, sau khi đồng ý các chính sách của VS2013, bạn sẽ ở màn hình chọn các tính năng mở rộng, bỏ chọn tất cả và bấm install.  

![VS2013Setup](https://github.com/kienvu58/ARMediaPlayer/blob/master/docs/screenshots/vs2013setup.PNG)  

# Các thư viện phát triển
Hãy tạo một folder để chứa các thư viện phát triển, chẳng hạn `D:\VS2013Libs`, và các thư mục con như sau:
```
D:\VS2013Libs
├───bin
├───include
└───lib
```
Sau đó thêm thư mục này vào biến môi trường của Windows. Bấm tổ hợp phím `Windows + Pause`, chọn `Advanced system settings`, chọn `Environment Variables...` (hướng dẫn này cho Windows 10, các Windows khác tương tự).  
Một cửa sổ hiển ra, bấm `New...` để thêm một `Variable` mới với tên là `VS2013_LIBS` và `Value` là `D:\VS2013Libs` (đường dẫn đến thư mục vừa tạo ở trên). Sau đó double click vào biến `Path` và thêm giá trị `%VS2013_LIBS%\bin`. `OK` để lưu.

![envvars](https://github.com/kienvu58/ARMediaPlayer/blob/master/docs/screenshots/envvars.PNG)  

Các thư viện phát triển cần thiết là libvlc, SOIL, ARWrapper, glut. Để cho tiện bạn có thể download folder [VS2013Libs](https://github.com/kienvu58/ARMediaPlayer/tree/master/VS2013Libs) mình upload sẵn, rồi lưu tại folder bạn vừa tạo.  

## libvlc
libvlc là thư viện đa phương tiện mã nguồn mở. Trang chủ <https://www.videolan.org/>.  

## glut
glut là thư viện tiện ích để xây dựng các ứng dụng OpenGL.

## SOIL
SOIL là thư viện cho phép load các ảnh `jpg`, `png`.  

## ARWrapper
ARWrapper là một wrapper của ARToolKit cho ngôn ngữ C++.  



