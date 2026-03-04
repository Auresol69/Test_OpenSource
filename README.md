## Sử dụng lệnh django-admin để tạo một project mới:
django-admin startproject simply
## Tạo một ứng dụng trong project
## Di chuyển vào thư mục dự án và tạo một ứng dụng mới:
cd simply
## Sau đó dùng lệnh(lưu ý chạy lệnh này rồi mới thêm 'myapp' vào INSTALLED_APPS ở settings.py):
python3.12 manage.py startapp myapp

## Sau khi đã cấu hình xong, chạy dự án và kiểm tra trên trình duyệt:
python manage.py migrate
python manage.py runserver
