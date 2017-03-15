# Tạo project mới
Mở Visual Studio 2013, bạn sẽ ở `Start Page`, chọn `New Project...` (hoặc `Ctrl + Shift + N`). Trong `Templates > Visual C++` chọn `Empty Project`, đặt tên project là `HelloVisualStudio`, rồi bấm `OK`.  

![hellovs1](https://github.com/kienvu58/ARMediaPlayer/blob/master/docs/screenshots/hellovs1.PNG)

Visual Studio sẽ tạo một project trống cho bạn. Phía bên phải là tab `Solution Explorer`, tại đây bạn có thể thấy cấu trúc file của project. Chuột phải vào `HelloVisualStudio` chọn `Add > New Item...` hoặc `Ctrl + Shift + A`, một cửa sổ hiện ra, bạn đặt tên cho file là `main.cpp` rồi bấm `Add`.  

![hellovs2](https://github.com/kienvu58/ARMediaPlayer/blob/master/docs/screenshots/hellovs2.PNG)

Bạn có thể nhập một đoạn code C++ vào file `main.cpp` vừa tạo. Chọn `Build > Build Solution` (hoặc `Ctrl + Shift + B`) để biên dịch code, rồi `Debug > Start Debugging` (hoặc `F5`) để chạy chương trình. Với đoạn code dưới đây, dòng chữ `Hello, Visual Studio!` sẽ được hiện trên màn hình dòng lệnh.  
```C++
#include <iostream>

int main()
{
	std::cout << "Hello, Visual Studio!" << std::endl;
	system("pause");
	return 0;
}
```
Như vậy, bạn đã có thể bắt đầu lập trình C++ trên Visual Studio. Phần tiếp theo sẽ nói về cách thêm các thư viện ngoài vào project.

# Thêm các thư viện ngoài
Như ở hướng dẫn trước, [Thiết lập môi trường phát triển](https://github.com/kienvu58/ARMediaPlayer/wiki/Thi%E1%BA%BFt-l%E1%BA%ADp-m%C3%B4i-tr%C6%B0%E1%BB%9Dng-ph%C3%A1t-tri%E1%BB%83n), chúng ta đã tạo một thư mục chứa các thư viện cần thiết để phát triển một ứng dụng thực tại trộn, và đặt biết môi trường cho thư mục này là `VS2013_LIBS`. Trong phần này, chúng ta sẽ thêm các thư viện này vào project Visual Studio.  
Trên thanh `Menu`, bạn chọn `Project > HelloVisualStudio Properties...`. Một cửa sổ hiện ra, ta cần phải chỉnh sửa tại ba vị trí.  
Đầu tiên, mở `Configuration Properties > C/C++ > General`, bấm vào ô cạnh `Additional Include Directories`, chọn dấu mũi tên rồi `<Edit...>`. Cửa sổ mới hiện ra, bạn chọn `New Lines` hoặc double click vào một dòng và thêm `$(VS2013_LIBS)\include`. Kết quả đạt được như hình dưới.

![hellovs3](https://github.com/kienvu58/ARMediaPlayer/blob/master/docs/screenshots/hellovs3.PNG)

Tiếp theo, mở `Configuration Properties > Linker > General, làm như trên với `Additional Library Directories`, và thêm `$(VS2013_LIBS)\lib`. Kết quả như hình dưới.

![hellovs4](https://github.com/kienvu58/ARMediaPlayer/blob/master/docs/screenshots/hellovs4.PNG)

Cuối cùng, mở `Configuration Properties > Linker > Input`, thêm vào `Additional Dependencies` các dòng `glut32.lib`  `SOILd.lib` `ARWrapper.lib` `OpenGL32.lib` `libvlc.lib` `libvlccore.lib`. Bấm `OK` để lưu.

![hellovs5](https://github.com/kienvu58/ARMediaPlayer/blob/master/docs/screenshots/hellovs5.PNG)

Việc thêm các thư viện như vậy là hoàn tất, trong các hướng dẫn tiếp theo, ta sẽ tạo các project khác, bạn sẽ phải lặp lại việc thêm thư viện ở trên.  
Project ví dụ trong phần này có thể tìm thấy ở [HelloVisualStudio](https://github.com/kienvu58/ARMediaPlayer/tree/master/HelloVisualStudio).  
