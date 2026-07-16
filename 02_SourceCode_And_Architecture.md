# 1. Sơ đồ kiến trúc (Architecture Diagram)

Sơ đồ dưới đây mô tả luồng đi của dữ liệu từ Client (người dùng) đi qua các tầng Controller, Service và lưu xuống Database.

```mermaid
sequenceDiagram
    participant Client
    participant Controller as AccountController
    participant DTO as AccountRequestDTO (Validation)
    participant Service as AccountService
    participant Repository as AccountRepository
    participant DB as Database

    Client->>Controller: POST /api/v1/accounts/register
    Note right of Client: Truyền AccountRequestDTO
    
    Controller->>DTO: Validate Request
    Note right of Controller: Kiểm tra @NotBlank, @Email, <br/>Regex 12 số CCCD
    
    alt Validation Thất bại
        DTO-->>Controller: Báo lỗi Validation
        Controller-->>Client: 400 Bad Request (Error Details)
    else Validation Thành công
        Controller->>Service: registerAccount(AccountRequestDTO)
        Service->>Service: Sinh logic nghiệp vụ
        Note right of Service: 1. Tạo accountNumber (random/sequence)<br/>2. Gán status = PENDING<br/>3. Map DTO -> Entity
        Service->>Repository: save(AccountEntity)
        Repository->>DB: INSERT INTO accounts...
        DB-->>Repository: Trả về bản ghi (đã có ID)
        Repository-->>Service: AccountEntity
        Service->>Service: Map Entity -> AccountResponseDTO
        Service->>Controller: Trả về AccountResponseDTO
        Controller-->>Client: 201 Created (AccountResponseDTO)
    end
```

---

# 2. Tổng hợp mã nguồn (Spring Boot Java)

Dưới đây là toàn bộ các class theo chuẩn MVC cho API "Đăng ký mở tài khoản cơ bản".

## 2.1. AccountStatus.java (Enum)
```java
package com.bank.api.enums;

/**
 * Enum định nghĩa trạng thái của tài khoản.
 */
public enum AccountStatus {
    PENDING,
    ACTIVE,
    CLOSED
}
```

## 2.2. AccountEntity.java (Entity)
```java
package com.bank.api.entity;

import com.bank.api.enums.AccountStatus;
import jakarta.persistence.*;
import lombok.*;

/**
 * Lớp Entity ánh xạ với bảng 'accounts' dưới cơ sở dữ liệu.
 */
@Entity
@Table(name = "accounts")
@Data
@NoArgsConstructor
@AllArgsConstructor
@Builder
public class AccountEntity {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id; // Tương ứng accountId

    @Column(name = "full_name", nullable = false)
    private String fullName;

    @Column(name = "phone", nullable = false, length = 15)
    private String phone;

    @Column(name = "email", nullable = false)
    private String email;

    @Column(name = "citizen_id", nullable = false, unique = true, length = 12)
    private String citizenId;

    @Column(name = "account_number", nullable = false, unique = true, length = 20)
    private String accountNumber;

    @Enumerated(EnumType.STRING)
    @Column(name = "status", nullable = false)
    private AccountStatus status;
}
```

## 2.3. AccountRequestDTO.java (Request DTO)
```java
package com.bank.api.dto.request;

import jakarta.validation.constraints.Email;
import jakarta.validation.constraints.NotBlank;
import jakarta.validation.constraints.Pattern;
import lombok.Data;

/**
 * Data Transfer Object (DTO) nhận yêu cầu mở tài khoản từ Client.
 * Chứa các validation annotations để xác thực dữ liệu đầu vào.
 */
@Data
public class AccountRequestDTO {

    @NotBlank(message = "Họ và tên không được để trống")
    private String fullName;

    @NotBlank(message = "Số điện thoại không được để trống")
    private String phone;

    @NotBlank(message = "Email không được để trống")
    @Email(message = "Email không đúng định dạng")
    private String email;

    @NotBlank(message = "Số CCCD không được để trống")
    @Pattern(regexp = "^\\d{12}$", message = "Số CCCD phải bao gồm chính xác 12 chữ số")
    private String citizenId;
}
```

## 2.4. AccountResponseDTO.java (Response DTO)
```java
package com.bank.api.dto.response;

import com.bank.api.enums.AccountStatus;
import lombok.Builder;
import lombok.Data;

/**
 * Data Transfer Object (DTO) trả về thông tin tài khoản sau khi đăng ký thành công.
 */
@Data
@Builder
public class AccountResponseDTO {
    private Long accountId;
    private String accountNumber;
    private AccountStatus status;
}
```

## 2.5. AccountRepository.java (Repository)
```java
package com.bank.api.repository;

import com.bank.api.entity.AccountEntity;
import org.springframework.data.jpa.repository.JpaRepository;
import org.springframework.stereotype.Repository;

/**
 * Repository interface để giao tiếp với cơ sở dữ liệu cho bảng accounts.
 */
@Repository
public interface AccountRepository extends JpaRepository<AccountEntity, Long> {
    // Spring Data JPA sẽ tự động cung cấp các phương thức CRUD chuẩn (như save(), findById()...)
}
```

## 2.6. AccountService.java (Service Interface)
```java
package com.bank.api.service;

import com.bank.api.dto.request.AccountRequestDTO;
import com.bank.api.dto.response.AccountResponseDTO;

/**
 * Interface định nghĩa các nghiệp vụ liên quan đến tài khoản.
 */
public interface AccountService {
    /**
     * Phương thức xử lý đăng ký mở tài khoản.
     * @param request thông tin đăng ký từ client
     * @return AccountResponseDTO chứa thông tin tài khoản đã mở
     */
    AccountResponseDTO registerAccount(AccountRequestDTO request);
}
```

## 2.7. AccountServiceImpl.java (Service Impl)
```java
package com.bank.api.service.impl;

import com.bank.api.dto.request.AccountRequestDTO;
import com.bank.api.dto.response.AccountResponseDTO;
import com.bank.api.entity.AccountEntity;
import com.bank.api.enums.AccountStatus;
import com.bank.api.repository.AccountRepository;
import com.bank.api.service.AccountService;
import lombok.RequiredArgsConstructor;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;
import java.util.UUID;

/**
 * Lớp triển khai các logic nghiệp vụ được định nghĩa ở AccountService.
 */
@Service
@RequiredArgsConstructor
public class AccountServiceImpl implements AccountService {

    private final AccountRepository accountRepository;

    @Override
    @Transactional
    public AccountResponseDTO registerAccount(AccountRequestDTO request) {
        
        // 1. Sinh số tài khoản ngẫu nhiên (Giả lập logic sinh 10 số ngẫu nhiên)
        String generatedAccountNumber = "0" + (long)(Math.random() * 1000000000L);

        // 2. Chuyển đổi từ DTO sang Entity (Mapping)
        AccountEntity accountEntity = AccountEntity.builder()
                .fullName(request.getFullName())
                .phone(request.getPhone())
                .email(request.getEmail())
                .citizenId(request.getCitizenId())
                .accountNumber(generatedAccountNumber)
                .status(AccountStatus.PENDING) // Mặc định tài khoản mở mới có trạng thái PENDING
                .build();

        // 3. Lưu thông tin vào Database thông qua Repository
        AccountEntity savedAccount = accountRepository.save(accountEntity);

        // 4. Chuyển đổi từ Entity đã lưu sang Response DTO để trả về
        return AccountResponseDTO.builder()
                .accountId(savedAccount.getId())
                .accountNumber(savedAccount.getAccountNumber())
                .status(savedAccount.getStatus())
                .build();
    }
}
```

## 2.8. AccountController.java (Controller)
```java
package com.bank.api.controller;

import com.bank.api.dto.request.AccountRequestDTO;
import com.bank.api.dto.response.AccountResponseDTO;
import com.bank.api.service.AccountService;
import jakarta.validation.Valid;
import lombok.RequiredArgsConstructor;
import org.springframework.http.HttpStatus;
import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.annotation.*;

/**
 * Controller xử lý các HTTP request liên quan đến tài khoản.
 */
@RestController
@RequestMapping("/api/v1/accounts")
@RequiredArgsConstructor
public class AccountController {

    private final AccountService accountService;

    /**
     * Endpoint API cho phép client đăng ký tài khoản mới.
     * @param request dữ liệu truyền lên từ client, được validate bởi @Valid
     * @return Thông tin tài khoản được tạo và mã trạng thái HTTP 201 Created
     */
    @PostMapping("/register")
    public ResponseEntity<AccountResponseDTO> registerAccount(@Valid @RequestBody AccountRequestDTO request) {
        // Chuyển tiếp yêu cầu xuống tầng Service xử lý
        AccountResponseDTO response = accountService.registerAccount(request);
        
        // Trả về Response kèm theo status code 201
        return new ResponseEntity<>(response, HttpStatus.CREATED);
    }
}
```
