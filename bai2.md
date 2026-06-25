PHÂN TÍCH STACK TRACE

Lỗi:

JdbcSQLIntegrityConstraintViolationException

Ý nghĩa:

H2 Database phát hiện vi phạm ràng buộc toàn vẹn dữ liệu (Integrity Constraint).

Thông báo:

FOREIGN KEY(USER_ID)
REFERENCES USERS(ID)

nghĩa là cột USER_ID trong bảng TRANSACTIONS phải tham chiếu đến một ID đã tồn tại trong bảng USERS.

Giá trị gây lỗi:

(99)

Hệ thống đang cố lưu giao dịch cho userId = 99 nhưng trong bảng USERS không tồn tại bản ghi có ID = 99.

Dòng code gây lỗi:

```java
ps.executeUpdate();
```

Khi thực hiện INSERT, Database kiểm tra Foreign Key và phát hiện vi phạm nên ném ngoại lệ.

ROOT CAUSE

Nguyên nhân gốc rễ không nằm ở câu lệnh INSERT.

Nguyên nhân thực sự là thiếu bước kiểm tra sự tồn tại của user trước khi lưu giao dịch.

Hệ thống phụ thuộc hoàn toàn vào Database để phát hiện lỗi.

Điều này dẫn đến:

* Ngoại lệ xuất hiện ở runtime.
* Hệ thống có thể bị gián đoạn.
* Thông báo lỗi khó hiểu đối với người dùng cuối.

THIẾT KẾ USERNOTFOUNDEXCEPTION

```java
public class UserNotFoundException extends Exception {

    public UserNotFoundException(Long userId) {
        super("User không tồn tại với ID: " + userId);
    }
}
```

TRANSACTIONREPOSITORY ĐÃ SỬA

```java
import java.sql.Connection;
import java.sql.PreparedStatement;
import java.sql.ResultSet;

public class TransactionRepository {

    private Connection connection;

    public TransactionRepository(Connection connection) {
        this.connection = connection;
    }

    private boolean userExists(Long userId) throws Exception {

        String sql = "SELECT COUNT(*) FROM users WHERE id = ?";

        try (PreparedStatement ps = connection.prepareStatement(sql)) {

            ps.setLong(1, userId);

            ResultSet rs = ps.executeQuery();

            if (rs.next()) {
                return rs.getInt(1) > 0;
            }

            return false;
        }
    }

    public void saveTransaction(
            String transactionId,
            Long userId,
            double amount)
            throws Exception {

        if (!userExists(userId)) {
            throw new UserNotFoundException(userId);
        }

        String sql =
                "INSERT INTO transactions(id, user_id, amount) VALUES (?, ?, ?)";

        try (PreparedStatement ps =
                     connection.prepareStatement(sql)) {

            ps.setString(1, transactionId);
            ps.setLong(2, userId);
            ps.setDouble(3, amount);

            ps.executeUpdate();
        }
    }
}
```

GIẢI THÍCH

Phiên bản cũ:

* Không kiểm tra user tồn tại.
* Để Database phát hiện lỗi.
* Gây Foreign Key Constraint Violation.

Phiên bản mới:

* Chủ động xác thực dữ liệu đầu vào.
* Ném UserNotFoundException với thông điệp rõ ràng.
* Ngăn lỗi trước khi INSERT.
* Dễ bảo trì và debug hơn.
* Tuân thủ nguyên tắc Fail Fast trong phát triển ứng dụng doanh nghiệp.
