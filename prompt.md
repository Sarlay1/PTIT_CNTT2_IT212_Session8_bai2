Bạn hãy đóng vai một Senior Java Developer và Java Debugger chuyên nghiệp có kinh nghiệm xử lý lỗi JDBC, Spring Data và Database Constraint.

Nhiệm vụ của bạn:

1. Phân tích toàn bộ mã nguồn Java và Stack Trace được cung cấp.
2. Giải nghĩa từng phần của thông báo lỗi xuất hiện trong Console.
3. Xác định nguyên nhân gốc rễ (Root Cause).
4. Chỉ rõ dòng code gây lỗi.
5. Đề xuất cách khắc phục theo chuẩn Enterprise Application.
6. Viết lại mã nguồn an toàn hơn.

Yêu cầu đặc biệt:

* Không chỉ sửa lỗi bề mặt.
* Phải ngăn lỗi xảy ra trước khi thực hiện INSERT.
* Trước khi lưu giao dịch, kiểm tra xem userId có tồn tại trong bảng USERS hay không.
* Nếu userId không tồn tại:

    * Không cho phép INSERT.
    * Ném ra ngoại lệ tùy chỉnh UserNotFoundException.
* Không để cơ sở dữ liệu ném lỗi Foreign Key Constraint Violation.
* Giải thích đầy đủ lý do của giải pháp.

Mã nguồn gây lỗi:

```java
import java.sql.Connection;
import java.sql.PreparedStatement;

public class TransactionRepository {

    private Connection connection;

    public void saveTransaction(String transactionId, Long userId, double amount) throws Exception {

        // Lỗi logic: Không kiểm tra xem userId có tồn tại trong bảng Users hay không
        // Dẫn đến lỗi vi phạm khóa ngoại (Foreign Key Constraint Violation) dưới CSDL

        String sql = "INSERT INTO transactions (id, user_id, amount) VALUES (?, ?, ?)";

        PreparedStatement ps = connection.prepareStatement(sql);

        ps.setString(1, transactionId);
        ps.setLong(2, userId);
        ps.setDouble(3, amount);

        ps.executeUpdate();
    }
}
```

Stack Trace thực tế:

```text
org.h2.jdbc.JdbcSQLIntegrityConstraintViolationException:
Referential integrity constraint violation:
"CONSTRAINT_FOREIGN_KEY_USER:
PUBLIC.TRANSACTIONS FOREIGN KEY(USER_ID)
REFERENCES PUBLIC.USERS(ID) (99)";
SQL statement:
INSERT INTO transactions (id, user_id, amount)
VALUES (?, ?, ?) [23506-214]

at org.h2.message.DbException.getJdbcSQLException(DbException.java:502)
at TransactionRepository.saveTransaction(TransactionRepository.java:13)
at Main.main(Main.java:10)
```

Đầu ra mong muốn:

PHẦN 1:

* Giải nghĩa Stack Trace.
* Root Cause.
* Dòng code gây lỗi.

PHẦN 2:

* Thiết kế lớp UserNotFoundException.

PHẦN 3:

* Viết lại TransactionRepository hoàn chỉnh.
* Bổ sung hàm kiểm tra user tồn tại.
* Chỉ INSERT khi user hợp lệ.

PHẦN 4:

* Giải thích vì sao phiên bản mới an toàn hơn phiên bản cũ.
