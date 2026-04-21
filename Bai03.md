Quản lý tập trung, dễ bảo trì: chỉ cần sửa ở file application.properties nếu có thay đổi

Không cần biên dịch lại mã nguồn: sau khi viết xong sẽ biên dịch thành file .class
. Nếu hard-code thì mỗi lần đổi tên thì phải sửa lại code, build và deploy lại từ đầu
. application.properties chỉ cần sửa file text và khởi động lại app

Linh hoạt cho nhiều môi trường: Có thể tạo nhiều file cấu hình khác nhau cho từng công việc ví dụ như:

    application-dev.properties: Cho lập trình
    
    application-prod.properties: Cho server thật