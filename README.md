# Spring Boot DDD & N-Layer Architecture Demo

Dự án này là minh họa cho việc áp dụng kiến trúc đa tầng (N-Layer) kết hợp với các nguyên lý thiết kế hướng tên miền (Domain-Driven Design - DDD) trong một ứng dụng Spring Boot sử dụng Multi-Maven Modules.

## 1. Tổng quan Kiến trúc

Dự án được chia thành các Layer (tầng) rõ rệt để đảm bảo tính phân tách trách nhiệm (Separation of Concerns). Mối quan hệ giữa các tầng tuân thủ nguyên tắc: **Các tầng bên ngoài phụ thuộc vào các tầng bên trong, nhưng tầng Domain (trung tâm) không phụ thuộc vào bất kỳ tầng nào khác.**

```mermaid
graph TD
    UI[Presentation Layer - Controller] --> App[Application Layer - Application/Service]
    App --> Domain[Domain Layer - Core Business]
    Infrastructure[Infrastructure Layer - Persistence/Auth] -.-> Domain
    Infrastructure -.-> App
```

## 2. Cấu trúc Modules & Trách nhiệm

Dự án sử dụng Multi-module Maven, mỗi module đại diện cho một phần của kiến trúc:

| Module | Tương ứng Layer | Trách nhiệm chính |
| :--- | :--- | :--- |
| **Domain** | **Domain Layer** | Chứa các thực thể (Entities), Aggregate Roots, Repository Interfaces và Domain Services. Đây là trái tim của ứng dụng. |
| **Controller** | **Presentation Layer** | Chứa các REST Controller, xử lý các HTTP Request và chuyển đổi dữ liệu thành các lời gọi đến Application Services. |
| **Service** | **Implementation Layer** | Chứa các triển khai cụ thể (Implementations) của các Service interfaces định nghĩa trong Domain. Xử lý logic nghiệp vụ phối hợp. |
| **Application** | **Application Layer** | Chứa class khởi tạo Spring Boot, cấu hình (Configuration) và các dữ liệu khởi tạo (Seed data). |
| **AuthServer** | **Security Layer** | Xử lý xác thực (Authentication) và phân quyền (Authorization) sử dụng JWT. |

---

## 3. Các thành phần Core DDD trong dự án

### Aggregate Root & Entity
- **File:** `Domain/.../aggregate/Customer.java`
- Là thành phần chính mang logic nghiệp vụ. Trong dự án này, `Customer` đóng vai trò là một **Aggregate Root** - điểm truy cập duy nhất để quản lý các thông tin liên quan đến khách hàng.

### Repository Interface
- **File:** `Domain/.../repository/CustomerRepository.java`
- Định nghĩa các "hợp đồng" để truy xuất dữ liệu. Lưu ý rằng `Domain` chỉ định nghĩa **Interface**, việc triển khai thực tế (biến nó thành SQL/NoSQL) sẽ do Infrastructure lo liệu (trong dự án này là Spring Data JPA).

### Domain Service (Abstraction)
- **File:** `Domain/.../service/CustomerService.java`
- Chứa các logic nghiệp vụ không thuộc về riêng một Entity nào hoặc cần sự phối hợp giữa nhiều thành phần.

---

## 4. Quy trình vận hành Code (Workflow)

Khi một người dùng muốn tạo một khách hàng mới, quy trình sẽ diễn ra như sau:

1.  **Request:** Người dùng gửi POST request tới `CustomerController` (trong module **Controller**).
2.  **Mapping:** `CustomerController` tiếp nhận request, trích xuất tham số và gọi đến `CustomerService.createCustomer()`.
3.  **Orchestration:** Hệ thống sẽ tìm đến bản triển khai `CustomerServiceImpl` (trong module **Service**). Tại đây, logic nghiệp vụ được thực hiện.
4.  **Domain Logic:** Đối tượng `Customer` (Aggregate) được khởi tạo với dữ liệu hợp lệ.
5.  **Persistence:** `CustomerServiceImpl` gọi `CustomerRepository.save()`. Nhờ Spring Data JPA, dữ liệu sẽ được lưu xuống DB (H2/MySQL).
6.  **Response:** Kết quả trả về từ Repository được map lại thành Entity hoặc DTO và gửi ngược lại cho người dùng thông qua Controller.

---

## 5. Tại sao lại dùng mô hình này?

1.  **Dễ bảo trì:** Thay đổi cơ sở dữ liệu (Infrastructure) không ảnh hưởng đến logic nghiệp vụ (Domain).
2.  **Dễ kiểm thử (Testability):** Có thể viết Unit Test cho tầng Domain mà không cần khởi động Database hay Web Server.
3.  **Tính rõ ràng:** Mỗi tệp tin, mỗi module đều có một nhiệm vụ duy nhất.
4.  **Khả năng mở rộng:** Dễ dàng thêm các module mới (ví dụ module gửi Email, module Log) mà không phá vỡ cấu trúc hiện có.

---

## 6. Hướng dẫn chạy dự án

### Yêu cầu
- Java 11+
- Maven 3.6+

### Các bước thực hiện
1.  Clone dự án về máy.
2.  Di chuyển vào thư mục gốc và chạy lệnh build:
    ```bash
    mvn clean install
    ```
3.  Chạy ứng dụng bằng cách khởi động module **Application**:
    ```bash
    mvn spring-boot:run -pl Application
    ```

### Kiểm tra API
- Lấy danh sách khách hàng: `GET http://localhost:8080/customers`
- Tạo khách hàng: `POST http://localhost:8080/customers?name=Antigravity&job=AI`
- Console H2 (Database): `http://localhost:8080/h2-console`
