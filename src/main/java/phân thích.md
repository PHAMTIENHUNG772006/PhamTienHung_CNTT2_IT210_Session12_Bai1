Starter trong Spring Boot là một tập hợp các dependency được cấu hình sẵn để phục vụ một mục đích cụ thể (ví dụ: web, JPA, security).

Khi chúng ta thêm spring-boot-starter-web vào pom.xml hoặc build.gradle, nó sẽ tự động kéo về tất cả thư viện cần thiết để xây dựng ứng dụng web



Các thư viện nhỏ lẻ mà spring-boot-starter-web gom lại
Thay vì phải khai báo từng dependency, Starter này bao gồm:

Spring MVC (spring-web, spring-webmvc) → hỗ trợ kiến trúc Model-View-Controller, REST API.

Jackson → để chuyển đổi JSON ↔ Java Object.

Validation API (hibernate-validator) → hỗ trợ kiểm tra dữ liệu đầu vào.

Tomcat (embedded) → máy chủ web tích hợp, chạy ứng dụng mà không cần cài đặt server ngoài.

Logging (spring-boot-starter-logging với Logback) → cấu hình logging mặc định.