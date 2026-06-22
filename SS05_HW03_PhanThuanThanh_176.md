# BÀI 3: Đọc hiểu & Dò lỗi qua Prompt (Quy trình Cải tiến đầu ra - Robustness & Maintainability)

### 1. Phân tích các lỗ hổng nghiêm trọng của mã nguồn ban đầu
Đoạn mã `transfer` ban đầu mắc phải 4 nhóm lỗ hổng chí mạng nếu triển khai trên môi trường Production (đặc biệt là hệ thống ngân hàng):

* **Vấn đề Transaction (Thiếu tính ACID - Nguyên tử):** Phương thức không có annotation `@Transactional`. Giả sử hệ thống trừ tiền tài khoản gửi (`save(from)`) thành công, nhưng máy chủ đột ngột mất điện hoặc lỗi DB khi cộng tiền tài khoản nhận (`save(to)`). Lúc này, tiền của người gửi bị mất nhưng người nhận không nhận được.
* **Validation dữ liệu đầu vào (Lỗ hổng Logic):** * Không kiểm tra `amount <= 0`: Kẻ gian có thể chuyển số tiền âm để gian lận (tài khoản gửi được cộng thêm tiền, tài khoản đích bị trừ tiền).
    * Không kiểm tra số dư (`balance < amount`): Cho phép người dùng chuyển vượt quá số dư, dẫn đến tài khoản bị âm tiền.
* **Xử lý Exception kém (Lỗi Runtime):** Việc sử dụng `.orElse(null)` khi không tìm thấy tài khoản là cực kỳ nguy hiểm. Ở các dòng tiếp theo, khi gọi `from.getBalance()`, hệ thống sẽ lập tức văng lỗi `NullPointerException` làm sập chương trình mà không đưa ra thông báo rõ ràng nào.
* **Hoàn toàn thiếu Logging:** Không ghi nhận log thời gian, ID giao dịch, hay trạng thái lỗi. Khi xảy ra khiếu nại hoặc tranh chấp, đội ngũ kỹ thuật không có dữ liệu để đối soát (Audit).

---

### 2. Chuỗi Prompt Cải tiến đầu ra (Iterative Prompting)

Dưới đây là chuỗi 3 prompt được thiết kế để yêu cầu AI gọt giũa mã nguồn từng bước một:

**Vòng 1 (Robustness - Tính mạnh mẽ):**
> "Hãy đóng vai là một Senior Java Developer. Đoạn code `transfer` trong lớp `AccountService` hiện tại đang thiếu các cơ chế bảo vệ an toàn. Hãy cập nhật mã nguồn để thực hiện các việc sau:
> 1. Kiểm tra nếu `fromAccountId` hoặc `toAccountId` không tồn tại, hãy ném ra ngoại lệ `AccountNotFoundException`.
> 2. Kiểm tra nếu `amount <= 0`, ném ra `InvalidAmountException`.
> 3. Kiểm tra số dư của tài khoản gửi có lớn hơn hoặc bằng `amount` không, nếu không đủ hãy ném ra `InsufficientBalanceException`."

**Vòng 2 (Maintainability/Clean Code - Dễ bảo trì):**
> "Rất tốt. Bây giờ hãy nâng cấp đoạn code vừa rồi để nó đạt chuẩn dự án Spring Boot thực tế.
> 1. Bổ sung annotation `@Transactional` vào phương thức để đảm bảo tính nguyên tử (Atomicity) của giao dịch.
> 2. Tích hợp thư viện Lombok bằng cách thêm annotation `@Slf4j`. Hãy ghi log ở mức `INFO` khi bắt đầu và kết thúc giao dịch, ghi log ở mức `ERROR` kèm chi tiết nguyên nhân khi có ngoại lệ xảy ra trước khi ném ngoại lệ đó đi."

**Vòng 3 (Context-specific Tuning - Tinh chỉnh bối cảnh):**
> "Hoàn hảo. Ở vòng cuối cùng này, hãy hoàn thiện nghiệp vụ:
> 1. Thay đổi kiểu trả về của hàm từ `void` sang một đối tượng `TransactionResult` (chứa các trường: `boolean success`, `String message`, `String transactionId`).
> 2. Viết thêm một class JUnit 5 Test (`AccountServiceTest`) sử dụng Mockito để giả lập (mock) `AccountRepository`. Chỉ cần viết một Test Case duy nhất để kiểm thử kịch bản: Giao dịch chuyển tiền bị thất bại và ném ra `InsufficientBalanceException` do số dư không đủ."

---

### 3. Mã nguồn tối ưu cuối cùng (Kết quả do AI sinh ra)

Dưới đây là thành quả mã nguồn Java đã được tối ưu hóa sau 3 vòng prompt, bao gồm lớp Service, lớp Model và Test Case.

#### Lớp AccountService.java
```java
import lombok.extern.slf4j.Slf4j;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;
import java.util.UUID;

@Slf4j
@Service
public class AccountService {

    private final AccountRepository accountRepository;

    public AccountService(AccountRepository accountRepository) {
        this.accountRepository = accountRepository;
    }

    @Transactional
    public TransactionResult transfer(Long fromAccountId, Long toAccountId, double amount) {
        log.info("Bắt đầu giao dịch chuyển {} từ tài khoản ID: {} sang tài khoản ID: {}", amount, fromAccountId, toAccountId);

        // 1. Validate số tiền
        if (amount <= 0) {
            log.error("Lỗi giao dịch: Số tiền chuyển (amount={}) không hợp lệ.", amount);
            throw new InvalidAmountException("Số tiền chuyển phải lớn hơn 0");
        }

        // 2. Validate tồn tại tài khoản
        Account from = accountRepository.findById(fromAccountId)
                .orElseThrow(() -> {
                    log.error("Lỗi giao dịch: Không tìm thấy tài khoản gửi (ID: {})", fromAccountId);
                    return new AccountNotFoundException("Tài khoản gửi không tồn tại");
                });

        Account to = accountRepository.findById(toAccountId)
                .orElseThrow(() -> {
                    log.error("Lỗi giao dịch: Không tìm thấy tài khoản nhận (ID: {})", toAccountId);
                    return new AccountNotFoundException("Tài khoản nhận không tồn tại");
                });

        // 3. Validate số dư
        if (from.getBalance() < amount) {
            log.error("Lỗi giao dịch: Tài khoản gửi (ID: {}) không đủ số dư. Số dư hiện tại: {}, Yêu cầu: {}", 
                    fromAccountId, from.getBalance(), amount);
            throw new InsufficientBalanceException("Số dư tài khoản không đủ để thực hiện giao dịch");
        }

        // Thực hiện chuyển tiền
        from.setBalance(from.getBalance() - amount);
        to.setBalance(to.getBalance() + amount);

        accountRepository.save(from);
        accountRepository.save(to);

        String transactionId = UUID.randomUUID().toString();
        log.info("Giao dịch thành công. Mã giao dịch (TX_ID): {}", transactionId);

        return new TransactionResult(true, "Chuyển tiền thành công", transactionId);
    }
}
import lombok.AllArgsConstructor;
import lombok.Data;

@Data
@AllArgsConstructor
public class TransactionResult {
    private boolean success;
    private String message;
    private String transactionId;
}
import org.junit.jupiter.api.Test;
import org.junit.jupiter.api.extension.ExtendWith;
import org.mockito.InjectMocks;
import org.mockito.Mock;
import org.mockito.junit.jupiter.MockitoExtension;
import java.util.Optional;
import static org.junit.jupiter.api.Assertions.assertEquals;
import static org.junit.jupiter.api.Assertions.assertThrows;
import static org.mockito.Mockito.*;

@ExtendWith(MockitoExtension.class)
public class AccountServiceTest {

    @Mock
    private AccountRepository accountRepository;

    @InjectMocks
    private AccountService accountService;

    @Test
    public void testTransfer_InsufficientBalance_ThrowsException() {
        // Arrange (Chuẩn bị dữ liệu giả lập)
        Long fromId = 1L;
        Long toId = 2L;
        double transferAmount = 5000.0;

        // Số dư tài khoản gửi chỉ có 1000.0, nhỏ hơn số tiền cần chuyển (5000.0)
        Account fromAccount = new Account(fromId, "John Doe", 1000.0);
        Account toAccount = new Account(toId, "Jane Smith", 0.0);

        when(accountRepository.findById(fromId)).thenReturn(Optional.of(fromAccount));
        when(accountRepository.findById(toId)).thenReturn(Optional.of(toAccount));

        // Act & Assert (Thực thi và Kiểm chứng)
        InsufficientBalanceException exception = assertThrows(
                InsufficientBalanceException.class,
                () -> accountService.transfer(fromId, toId, transferAmount)
        );

        // Kiểm tra thông báo lỗi có chính xác không
        assertEquals("Số dư tài khoản không đủ để thực hiện giao dịch", exception.getMessage());
        
        // Cực kỳ quan trọng: Xác minh rằng hàm save() của DB KHÔNG BAO GIỜ được gọi khi có lỗi
        verify(accountRepository, never()).save(any(Account.class));
    }
}