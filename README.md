# BAI5
# HỌC PHẦN PHÁT TRIỂN ỨNG DỤNG MÃ NGUỒN MỞ
## GIÁO VIÊN HƯỚNG DẪN	:	THS.ĐỖ DUY CỐP
## HỌ TÊN SINH VIÊN 	:	NGUYỄN THỊ XUÂN PHƯƠNG
## MSSV 	:	K225480106054
## LỚP	:	K58KTP
## A. LÝ THUYẾT:
1. Docker là gì?
      Docker là một nền tảng mã nguồn mở giúp đóng gói, triển khai và chạy ứng dụng trong các môi trường độc lập gọi là container.
   
      Container chứa đầy đủ các thành phần cần thiết để ứng dụng hoạt động như:
   
Source code 

Runtime

libraries (thư viện)

Dependencies

Biến môi trường

   Nhờ đó, ứng dụng có thể chạy giống nhau trên mọi môi trường khác nhau như:
   
Máy cá nhân

Máy chủ nội bộ

Cloud server

Máy không có Internet

Ví dụ
Nếu một ứng dụng Node.js chạy tốt trên laptop cá nhân bằng Docker thì khi chuyển sang máy chủ khác, ứng dụng vẫn chạy ổn định mà không bị lỗi khác phiên 
       
bản thư viện hay hệ điều hành.
    
Các thành phần chính của Docker

ocker Engine: môi trường chạy Docker

Docker Image: khuôn mẫu chứa ứng dụng và thư viện

Docker Container: phiên bản đang chạy của image

Docker Hub: kho chứa image trực tuyến

Ví dụ chạy nginx:

docker run nginx

Lệnh trên sẽ:

Tải image nginx (nếu chưa có)

Tạo container
Chạy web server nginx

. Các từ khóa (Keywords) trong tệp `docker-compose.yml`

| Từ khóa | Ý nghĩa cấu trúc | Ví dụ minh họa |
| :--- | :--- | :--- |
| **`version`** | Định nghĩa phiên bản cấu hình của Docker Compose được sử dụng để đảm bảo tính tương thích với Docker Engine. | `version: '3.8'` |
| **`services`** | Khối khai báo gốc, bắt đầu danh sách các container dịch vụ sẽ được cấu hình và khởi tạo trong hệ thống. | `services:`<br>`  mariadb:` |
| **`image`** | Chỉ định tên và phiên bản bản vá (tag) của Docker Image mẫu tải từ Docker Hub để dựng container. | `image: influxdb:1.8` |
| **`container_name`** | Thiết lập tên cố định cho container khi chạy, giúp quản lý, kiểm tra logs và debug dễ dàng. | `container_name: app_nodered` |
| **`ports`** | Ánh xạ cổng dịch vụ công khai theo cú pháp: `Cổng_Máy_Host:Cổng_Trong_Container`. | `ports:`<br>`  - "80:80"` |
| **`environment`** | Thiết lập các biến môi trường cấu hình động bên trong container (như tài khoản, mật khẩu, tên DB...). | `environment:`<br>`  MYSQL_ROOT_PASSWORD: rootpassword` |
| **`volumes`** | Gắn vùng lưu trữ dữ liệu bền vững (từ thư mục máy host hoặc volume độc lập) vào bên trong container. | `volumes:`<br>`  - ./init.sql:/docker-entrypoint-initdb.d/init.sql` |
| **`networks`** | Định nghĩa mạng nội bộ cô lập để các container tham gia kết nối và giao tiếp trực tiếp với nhau bằng tên service. | `networks:`<br>`  - monitor_net` |
| **`depends_on`** | Thiết lập thứ tự ràng buộc khởi động, ép container này phải đợi container phụ thuộc sẵn sàng trước. | `depends_on:`<br>`  - mariadb` |
| **`command`** | Ghi đè câu lệnh thực thi mặc định bên trong container khi hệ thống bắt đầu khởi tạo (startup). | `command: sh -c "python app.py"` |
| **`restart`** | Cấu hình chính sách tự động khởi động lại container nếu nó gặp lỗi sập hoặc crash đột ngột. | `restart: always` |

---

## 3. Ưu điểm khi triển khai ứng dụng sử dụng Docker
* **Tính nhất quán môi trường (Write Once, Run Anywhere):** Loại bỏ triệt để lỗi *"Chạy trên máy cá nhân mượt mà nhưng lên máy chủ bị lỗi môi trường"*. Container đóng gói cô lập hoàn toàn.
* **Tối ưu hóa tài nguyên phần cứng:** Khởi động siêu tốc trong vài giây, chiếm dụng dung lượng ổ cứng và bộ nhớ RAM cực ít so với ảo hóa máy ảo VM thông thường.
* **Triển khai và mở rộng tự động:** Quản lý toàn bộ hạ tầng phức tạp bao gồm nhiều lớp dịch vụ chỉ thông qua một tệp cấu hình mã nguồn duy nhất, dễ dàng nhân bản và nâng cấp.

---

## 4. Các bước triển khai ứng dụng lên Máy chủ thật KHÔNG CÓ INTERNET (Offline)
* **Bước 1 (Chuẩn bị trên máy mạng):** Xây dựng, cấu hình các tệp mã nguồn và chạy thử nghiệm hệ thống hoàn chỉnh bằng Docker Compose trên máy tính cá nhân có kết nối Internet ổn định.
* **Bước 2 (Xuất đóng gói dữ liệu):** Sử dụng câu lệnh `docker save` để nén toàn bộ các cấu trúc Docker Images cần dùng thành các tệp tin lưu trữ offline có định dạng đuôi `.tar`.
* **Bước 3 (Di chuyển tài nguyên):** Sử dụng các thiết bị ngoại vi độc lập (USB, ổ cứng di động, mạng LAN nội bộ cô lập) để sao chép toàn bộ các tệp `.tar` này cùng với thư mục mã nguồn dự án (chứa file `docker-compose.yml`, code web, code API) sang máy chủ thật.
* **Bước 4 (Kích hoạt tại máy chủ Offline):** Tại máy chủ thật (đã được cài sẵn Docker Engine offline), sử dụng câu lệnh `docker load` để nạp các tệp `.tar` vào kho quản lý image cục bộ, sau đó khởi chạy hệ thống bằng lệnh `docker compose up -d` mà hoàn toàn không cần chạm vào Internet.

## B. THỰC HÀNH

Cấu hình các dịch vụ cơ bản ban đầu bao gồm mariadb (cơ sở dữ liệu lưu trữ), influxdb (cơ sở dữ liệu chuỗi thời gian) và một phần của nodered.

<img width="692" height="413" alt="image" src="https://github.com/user-attachments/assets/96cc10ed-f373-4186-a2bb-b2cf630eff60" />


Cấu hình phần còn lại của file compose, hiển thị chi tiết các thiết lập môi trường (environment) của grafana và dịch vụ web server nginx để chạy giao diện frontend.


<img width="712" height="425" alt="image" src="https://github.com/user-attachments/assets/38c7d6fa-7634-4604-b181-21d66daaf2cb" />


Mã nguồn Backend viết bằng Flask (Python) định nghĩa API /api/realtime để kết nối vào MariaDB, truy vấn dữ liệu mới nhất từ bảng sensor_data và trả về định dạng JSON.


<img width="734" height="413" alt="image" src="https://github.com/user-attachments/assets/8a6f89ba-2e9b-4954-9b81-c65dac088270" />


Mã nguồn Frontend hiển thị giao diện giám sát thời gian thực (Realtime Monitor) sử dụng JavaScript (fetch API) để tự động cập nhật dữ liệu từ Flask API mỗi 2 giây và tích hợp biểu đồ Grafana qua thẻ iframe.


<img width="734" height="413" alt="image" src="https://github.com/user-attachments/assets/9cea9d13-e16a-4806-9d6c-4a3deb69779f" />


Trạng thái hoạt động thực tế của hệ thống. Ảnh này rất quan trọng vì chứng minh tất cả 6 container của dự án (btvn_iot-...) đều đang ở trạng thái Up (chạy thành công) và các cổng (ports) được map chính xác.


<img width="734" height="413" alt="image" src="https://github.com/user-attachments/assets/193d4fcb-da7b-4d5b-8d2d-dc2ef7f977b5" />


Minh chứng cấu hình bảng cơ sở dữ liệu sensor_data trong MariaDB. Ảnh hiển thị cấu trúc gồm các trường id (khóa chính), value (kiểu float) và timestamp (thời gian mặc định hiện tại).


<img width="735" height="414" alt="image" src="https://github.com/user-attachments/assets/45c91408-575b-4918-9eea-96162507519d" />

Luồng xử lý dữ liệu (Flow) hoàn chỉnh trong Node-RED. Ảnh minh họa trực quan cách Node-RED nhận dữ liệu (Inject), chuyển đổi/xử lý (Function), rồi đẩy đồng thời vào cơ sở dữ liệu MariaDB và InfluxDB.


<img width="734" height="392" alt="image" src="https://github.com/user-attachments/assets/2f8b8872-7017-4303-97c5-0cf0ebe71bab" />


Hiển thị giao diện Web giám sát thời gian thực với tiêu đề "HỆ THỐNG GIÁM SÁT THỜI GIAN THỰC", ô hiển thị giá trị MariaDB (27.50) kèm mốc thời gian, và biểu đồ lịch sử được nhúng từ Grafana bên dưới.


<img width="654" height="853" alt="image" src="https://github.com/user-attachments/assets/9ecf6d92-93ff-4685-8600-0b51d5e75db8" />


Cấu hình Data Source trong Grafana. Ảnh hiển thị bước thêm mới một nguồn dữ liệu kiểu InfluxDB với URL kết nối là http://influxdb:8086.


<img width="654" height="853" alt="image" src="https://github.com/user-attachments/assets/cdc5d9c1-a295-4137-9a93-62e8090f57c7" />


Chi tiết cấu hình kết nối InfluxDB phần dưới, bao gồm việc điền thông tin Database là history_db (khớp với file docker-compose) và nhấn nút "Save & test" báo xanh thành công (Data source is working). (Ảnh này rất nên giữ vì chứng minh kết nối DB thành công).


<img width="734" height="414" alt="image" src="https://github.com/user-attachments/assets/f06a94b2-614e-4ed6-9610-9f82e4137f08" />



Giao diện thiết lập biểu đồ (Panel) trong Grafana. Ảnh hiển thị việc viết câu lệnh Query để lấy dữ liệu từ measurement nhằm vẽ biểu đồ thời gian thực.


<img width="733" height="417" alt="image" src="https://github.com/user-attachments/assets/6a2ffb21-cb22-49c1-91d2-ad99005d5642" />


Kết quả giao diện Grafana Dashboard hoàn chỉnh sau khi cấu hình thành công, hiển thị một biểu đồ đường (Line chart) trực quan hóa dữ liệu theo thời gian.


<img width="734" height="413" alt="image" src="https://github.com/user-attachments/assets/45bd91b3-4d54-466a-8536-7d95c0270710" />


Giao diện cấu hình chia sẻ Panel (Share Panel) trong Grafana để lấy mã nhúng.



<img width="734" height="413" alt="image" src="https://github.com/user-attachments/assets/3490655a-07cc-4251-afa7-b6b29bb66e9a" />



