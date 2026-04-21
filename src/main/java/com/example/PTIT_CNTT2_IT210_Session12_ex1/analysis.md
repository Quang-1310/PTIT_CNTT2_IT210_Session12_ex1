spring-boot-starter-web được gọi là "Starter" vì:

Tính đóng gói: Nó không chứa code thực thi, mà thực chất là một tệp cấu hình (thường là pom.xml hoặc build.gradle) chứa một danh sách các phụ thuộc (dependencies) cần thiết để bắt đầu một loại ứng dụng cụ thể.

Quản lý phiên bản tập trung: Bạn chỉ cần khai báo phiên bản của Starter, Spring Boot sẽ tự động chọn các phiên bản của các thư viện con sao cho chúng hoạt động hoàn hảo với nhau (tránh lỗi xung đột thư viện - Dependency Hell).

Triết lý "Opinionated": Spring "quyết định hộ" bạn những gì là tốt nhất và phổ biến nhất để xây dựng một ứng dụng Web, giúp bạn bắt tay vào viết code ngay lập tức thay vì ngồi cấu hình.

Nó giúp chúng ta không phải khai báo những thư viện nhỏ lẻ:
spring-webmvc
tomcat