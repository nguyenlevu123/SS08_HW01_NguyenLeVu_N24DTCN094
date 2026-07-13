# SS08_HW01_NguyenLeVu_N24DTCN094

# BÀI 1: Thực hành Tích hợp & Sinh Code - Import giao dịch JSON

## 1. Phân tích các trường hợp biên khi đọc chuỗi JSON từ hệ thống Core Banking cũ

Trong bối cảnh SecureBank cần nhập dữ liệu giao dịch từ hệ thống Core Banking cũ, dữ liệu đầu vào ở dạng chuỗi JSON thô thường có chất lượng không ổn định. Vì đây là dữ liệu cũ, có thể được xuất từ nhiều nguồn khác nhau hoặc được lưu dưới dạng raw string, hệ thống mới không thể tin tưởng hoàn toàn vào cấu trúc và giá trị bên trong JSON.

Các trường hợp biên có thể xảy ra gồm:

### 1.1. Lỗi về cấu trúc JSON

Chuỗi JSON có thể bị sai định dạng, thiếu dấu ngoặc vuông, thiếu dấu ngoặc nhọn, thiếu dấu phẩy giữa các object hoặc thiếu dấu nháy kép ở key/value. Nếu không xử lý an toàn, lỗi này có thể làm toàn bộ tiến trình import bị dừng.

Ví dụ lỗi:

```json
[
  { "id": "TXN001", "amount": 100000, "status": "SUCCESS", "transactionDate": "2026-07-13T10:15:00" }
  { "id": "TXN002", "amount": 200000, "status": "FAILED", "transactionDate": "2026-07-13T11:00:00" }
]
```

Đoạn trên thiếu dấu phẩy giữa hai object.

### 1.2. Lỗi về mã giao dịch id

Trường `id` là khóa nhận diện giao dịch. Nếu `id` bị null, rỗng hoặc chỉ chứa khoảng trắng, giao dịch không thể được định danh chính xác. Những dòng này cần bị bỏ qua và ghi log lỗi.

Ví dụ:

```json
{ "id": "", "amount": 100000, "status": "SUCCESS", "transactionDate": "2026-07-13T10:15:00" }
```

### 1.3. Lỗi về amount

Trường `amount` có thể gặp nhiều lỗi như:

- amount bị null.
- amount là chuỗi chữ, ví dụ `"abc"`.
- amount chứa ký tự đặc biệt, ví dụ `"100@000"`.
- amount bằng 0.
- amount là số âm.
- amount vượt quá giới hạn hợp lý của hệ thống.

Vì đây là dữ liệu tiền tệ, không nên dùng `double` để xử lý tiền trong hệ thống thực tế. Vì vậy, bài làm sử dụng `BigDecimal` để đảm bảo độ chính xác khi xử lý số tiền.

### 1.4. Lỗi về status

Trường `status` chỉ được nhận một trong hai giá trị:

```text
SUCCESS
FAILED
```

Nếu dữ liệu có status khác, ví dụ `PENDING`, `DONE`, `ERROR`, `OK`, hoặc null, thì giao dịch không hợp lệ và cần bị bỏ qua.

### 1.5. Lỗi về transactionDate

Trường `transactionDate` có thể sai định dạng, bị null hoặc chứa thời gian không hợp lệ.

Ví dụ:

```json
{ "transactionDate": "13/07/2026" }
```

Nếu hệ thống yêu cầu định dạng ISO-8601 như `2026-07-13T10:15:00`, thì dữ liệu trên có thể không parse được sang `LocalDateTime`.

### 1.6. Lỗi từng dòng không được làm sập toàn bộ tiến trình

Trong quy trình import dữ liệu lớn, một vài giao dịch lỗi không nên làm hỏng toàn bộ batch import. Cách xử lý phù hợp là:

- Dòng hợp lệ thì parse và thêm vào `List<TransactionDTO>`.
- Dòng lỗi thì ghi log nguyên nhân.
- Tiếp tục xử lý các dòng tiếp theo.
- Nếu toàn bộ JSON bị sai cấu trúc không đọc được thì ghi log lỗi cấp tiến trình và trả về danh sách rỗng hoặc ném exception tùy thiết kế.

---

## 2. Nội dung Prompt tối ưu do thiết kế

```text
Hãy đóng vai trò là Senior Java Developer có kinh nghiệm xử lý dữ liệu tài chính trong hệ thống ngân hàng.

Bối cảnh:
SecureBank cần tích hợp và nhập danh sách giao dịch từ hệ thống Core Banking cũ. Dữ liệu đầu vào là một chuỗi JSON thô, có thể chứa nhiều dòng lỗi như id giao dịch bị rỗng, amount bị âm, amount là chữ, status không hợp lệ hoặc transactionDate sai định dạng. Hệ thống cần parse dữ liệu an toàn, không để một dòng lỗi làm sập toàn bộ tiến trình import.

Nhiệm vụ:
Thiết kế và viết mã nguồn Java 17 cho class TransactionParser để phân tích chuỗi JSON thô và chuyển đổi thành danh sách TransactionDTO hợp lệ.

1. Input:
- Một chuỗi JSON thô đại diện cho danh sách giao dịch.
- Mỗi giao dịch gồm các trường:
  - id
  - amount
  - status
  - transactionDate
- Dữ liệu đầu vào có thể chứa các dòng lỗi biên:
  - id null hoặc rỗng.
  - amount null.
  - amount là chuỗi chữ như "abc".
  - amount chứa ký tự đặc biệt.
  - amount <= 0.
  - status không thuộc "SUCCESS" hoặc "FAILED".
  - transactionDate sai định dạng.

2. Processing:
- Sử dụng Java 17.
- Sử dụng thư viện Jackson ObjectMapper để parse JSON.
- Tạo TransactionDTO dưới dạng Java record gồm:
  - String id
  - BigDecimal amount
  - String status
  - LocalDateTime localDateTime
- Kiểm duyệt dữ liệu biên:
  - id không được null hoặc rỗng.
  - amount phải là số hợp lệ và lớn hơn 0.
  - status chỉ được nhận "SUCCESS" hoặc "FAILED".
  - transactionDate phải parse được sang LocalDateTime.
- Nếu một giao dịch không hợp lệ:
  - Bỏ qua giao dịch đó.
  - Ghi log lỗi rõ nguyên nhân.
  - Không làm sập toàn bộ tiến trình đọc.
- Nếu toàn bộ JSON bị sai định dạng:
  - Ghi log lỗi cấp tiến trình.
  - Trả về danh sách rỗng.

3. Output:
- Trả về List<TransactionDTO> chỉ chứa các giao dịch hợp lệ.
- In log mô phỏng quá trình xử lý:
  - Bắt đầu parse JSON.
  - Số dòng đọc được.
  - Dòng hợp lệ.
  - Dòng bị bỏ qua và nguyên nhân.
  - Tổng số giao dịch hợp lệ sau khi parse.

4. Language / Technical constraints:
- Java 17.
- Spring Boot style.
- Jackson ObjectMapper.
- Lombok @Slf4j để ghi log.
- Không dùng double để xử lý tiền tệ, ưu tiên BigDecimal.
- Mã nguồn phải rõ ràng, dễ bảo trì, có tách hàm validate riêng.

Yêu cầu Dry-run:
Đừng viết code ngay. Trước tiên hãy trình bày luồng xử lý từng bước ở mức có thể kiểm chứng:
1. Phác thảo thuật toán parse JSON.
2. Liệt kê cách xử lý từng loại lỗi dữ liệu biên.
3. Dry-run bằng văn bản với một JSON mẫu có cả dòng hợp lệ và dòng lỗi.
4. Sau cùng mới sinh mã nguồn Java hoàn chỉnh gồm:
   - TransactionDTO record.
   - RawTransaction helper class nếu cần.
   - TransactionParser class.
   - Ví dụ main hoặc test demo để chạy thử.
```

---

## 3. Minh chứng chạy thực tế - Text log phản hồi của AI

### 3.1. Phác thảo thuật toán

```text
Bước 1: Nhận vào một chuỗi JSON thô.
Bước 2: Kiểm tra chuỗi JSON có null hoặc rỗng hay không.
Bước 3: Sử dụng Jackson ObjectMapper để parse chuỗi JSON thành danh sách RawTransaction.
Bước 4: Duyệt từng RawTransaction.
Bước 5: Với mỗi giao dịch:
        - Kiểm tra id.
        - Kiểm tra amount.
        - Kiểm tra status.
        - Kiểm tra transactionDate.
Bước 6: Nếu giao dịch hợp lệ, map sang TransactionDTO và thêm vào danh sách kết quả.
Bước 7: Nếu giao dịch không hợp lệ, ghi log lỗi và bỏ qua dòng đó.
Bước 8: Nếu JSON tổng thể sai định dạng, ghi log lỗi cấp tiến trình và trả về danh sách rỗng.
Bước 9: Trả về List<TransactionDTO> hợp lệ.
```

### 3.2. Cách xử lý lỗi dữ liệu biên

```text
1. JSON null hoặc rỗng:
   - Ghi log error.
   - Trả về danh sách rỗng.

2. JSON sai định dạng:
   - ObjectMapper ném JsonProcessingException.
   - Ghi log error.
   - Trả về danh sách rỗng.

3. id null hoặc rỗng:
   - Ghi log warn.
   - Bỏ qua giao dịch.

4. amount null:
   - Ghi log warn.
   - Bỏ qua giao dịch.

5. amount là chữ hoặc chứa ký tự đặc biệt:
   - Khi convert sang BigDecimal sẽ phát sinh NumberFormatException.
   - Ghi log warn.
   - Bỏ qua giao dịch.

6. amount <= 0:
   - Ghi log warn.
   - Bỏ qua giao dịch.

7. status không hợp lệ:
   - Chỉ chấp nhận SUCCESS hoặc FAILED.
   - Nếu khác hai giá trị trên thì ghi log warn và bỏ qua.

8. transactionDate sai định dạng:
   - Khi parse LocalDateTime sẽ phát sinh DateTimeParseException.
   - Ghi log warn.
   - Bỏ qua giao dịch.
```

### 3.3. Dry-run bằng dữ liệu mẫu

#### Input JSON mẫu

```json
[
  {
    "id": "TXN001",
    "amount": "1500000",
    "status": "SUCCESS",
    "transactionDate": "2026-07-13T10:15:00"
  },
  {
    "id": "",
    "amount": "500000",
    "status": "SUCCESS",
    "transactionDate": "2026-07-13T11:00:00"
  },
  {
    "id": "TXN003",
    "amount": "abc",
    "status": "SUCCESS",
    "transactionDate": "2026-07-13T12:00:00"
  },
  {
    "id": "TXN004",
    "amount": "-100000",
    "status": "FAILED",
    "transactionDate": "2026-07-13T13:00:00"
  },
  {
    "id": "TXN005",
    "amount": "900000",
    "status": "PENDING",
    "transactionDate": "2026-07-13T14:00:00"
  },
  {
    "id": "TXN006",
    "amount": "700000",
    "status": "SUCCESS",
    "transactionDate": "13/07/2026"
  }
]
```

#### Log mô phỏng quá trình xử lý

```text
INFO  TransactionParser - Start parsing raw JSON transactions.
INFO  TransactionParser - Total raw transactions received: 6.

INFO  TransactionParser - Transaction TXN001 is valid. Added to result list.

WARN  TransactionParser - Skip transaction at index 1: id must not be null or blank.

WARN  TransactionParser - Skip transaction TXN003: amount must be a valid number. Raw amount = abc.

WARN  TransactionParser - Skip transaction TXN004: amount must be greater than 0. Raw amount = -100000.

WARN  TransactionParser - Skip transaction TXN005: invalid status. Accepted values are SUCCESS or FAILED. Raw status = PENDING.

WARN  TransactionParser - Skip transaction TXN006: invalid transactionDate format. Expected ISO format yyyy-MM-ddTHH:mm:ss. Raw transactionDate = 13/07/2026.

INFO  TransactionParser - Parsing completed. Valid transactions: 1.
```

#### Output hợp lệ

```text
[
  TransactionDTO[
    id=TXN001,
    amount=1500000,
    status=SUCCESS,
    localDateTime=2026-07-13T10:15
  ]
]
```

---

## 4. Mã nguồn Java hoàn chỉnh do AI sinh ra

### 4.1. TransactionDTO.java

```java
import java.math.BigDecimal;
import java.time.LocalDateTime;

public record TransactionDTO(
        String id,
        BigDecimal amount,
        String status,
        LocalDateTime localDateTime
) {
}
```

### 4.2. RawTransaction.java

```java
public class RawTransaction {

    private String id;
    private String amount;
    private String status;
    private String transactionDate;

    public RawTransaction() {
    }

    public RawTransaction(String id, String amount, String status, String transactionDate) {
        this.id = id;
        this.amount = amount;
        this.status = status;
        this.transactionDate = transactionDate;
    }

    public String getId() {
        return id;
    }

    public String getAmount() {
        return amount;
    }

    public String getStatus() {
        return status;
    }

    public String getTransactionDate() {
        return transactionDate;
    }

    public void setId(String id) {
        this.id = id;
    }

    public void setAmount(String amount) {
        this.amount = amount;
    }

    public void setStatus(String status) {
        this.status = status;
    }

    public void setTransactionDate(String transactionDate) {
        this.transactionDate = transactionDate;
    }
}
```

### 4.3. InvalidTransactionDataException.java

```java
public class InvalidTransactionDataException extends RuntimeException {

    public InvalidTransactionDataException(String message) {
        super(message);
    }
}
```

### 4.4. TransactionParser.java

```java
import com.fasterxml.jackson.core.JsonProcessingException;
import com.fasterxml.jackson.core.type.TypeReference;
import com.fasterxml.jackson.databind.DeserializationFeature;
import com.fasterxml.jackson.databind.ObjectMapper;
import lombok.extern.slf4j.Slf4j;

import java.math.BigDecimal;
import java.time.LocalDateTime;
import java.time.format.DateTimeParseException;
import java.util.ArrayList;
import java.util.List;

@Slf4j
public class TransactionParser {

    private static final String STATUS_SUCCESS = "SUCCESS";
    private static final String STATUS_FAILED = "FAILED";

    private final ObjectMapper objectMapper;

    public TransactionParser() {
        this.objectMapper = new ObjectMapper()
                .configure(DeserializationFeature.FAIL_ON_UNKNOWN_PROPERTIES, false);
    }

    public List<TransactionDTO> parse(String rawJson) {
        log.info("Start parsing raw JSON transactions.");

        if (rawJson == null || rawJson.isBlank()) {
            log.error("Raw JSON input must not be null or blank.");
            return List.of();
        }

        List<RawTransaction> rawTransactions;

        try {
            rawTransactions = objectMapper.readValue(
                    rawJson,
                    new TypeReference<List<RawTransaction>>() {
                    }
            );
        } catch (JsonProcessingException exception) {
            log.error("Failed to parse raw JSON. Reason: {}", exception.getMessage(), exception);
            return List.of();
        }

        log.info("Total raw transactions received: {}.", rawTransactions.size());

        List<TransactionDTO> validTransactions = new ArrayList<>();

        for (int index = 0; index < rawTransactions.size(); index++) {
            RawTransaction rawTransaction = rawTransactions.get(index);

            try {
                TransactionDTO transactionDTO = validateAndMap(rawTransaction);
                validTransactions.add(transactionDTO);
                log.info("Transaction {} is valid. Added to result list.", transactionDTO.id());
            } catch (InvalidTransactionDataException exception) {
                log.warn("Skip transaction at index {}. Reason: {}", index, exception.getMessage());
            }
        }

        log.info("Parsing completed. Valid transactions: {}.", validTransactions.size());
        return validTransactions;
    }

    private TransactionDTO validateAndMap(RawTransaction rawTransaction) {
        if (rawTransaction == null) {
            throw new InvalidTransactionDataException("transaction object must not be null");
        }

        String id = validateId(rawTransaction.getId());
        BigDecimal amount = validateAmount(rawTransaction.getAmount(), id);
        String status = validateStatus(rawTransaction.getStatus(), id);
        LocalDateTime localDateTime = validateTransactionDate(rawTransaction.getTransactionDate(), id);

        return new TransactionDTO(id, amount, status, localDateTime);
    }

    private String validateId(String id) {
        if (id == null || id.isBlank()) {
            throw new InvalidTransactionDataException("id must not be null or blank");
        }
        return id.trim();
    }

    private BigDecimal validateAmount(String rawAmount, String transactionId) {
        if (rawAmount == null || rawAmount.isBlank()) {
            throw new InvalidTransactionDataException(
                    "amount must not be null or blank. Transaction id = " + transactionId
            );
        }

        BigDecimal amount;

        try {
            amount = new BigDecimal(rawAmount.trim());
        } catch (NumberFormatException exception) {
            throw new InvalidTransactionDataException(
                    "amount must be a valid number. Transaction id = "
                            + transactionId
                            + ", raw amount = "
                            + rawAmount
            );
        }

        if (amount.compareTo(BigDecimal.ZERO) <= 0) {
            throw new InvalidTransactionDataException(
                    "amount must be greater than 0. Transaction id = "
                            + transactionId
                            + ", raw amount = "
                            + rawAmount
            );
        }

        return amount;
    }

    private String validateStatus(String status, String transactionId) {
        if (status == null || status.isBlank()) {
            throw new InvalidTransactionDataException(
                    "status must not be null or blank. Transaction id = " + transactionId
            );
        }

        String normalizedStatus = status.trim().toUpperCase();

        if (!STATUS_SUCCESS.equals(normalizedStatus) && !STATUS_FAILED.equals(normalizedStatus)) {
            throw new InvalidTransactionDataException(
                    "invalid status. Accepted values are SUCCESS or FAILED. Transaction id = "
                            + transactionId
                            + ", raw status = "
                            + status
            );
        }

        return normalizedStatus;
    }

    private LocalDateTime validateTransactionDate(String rawDateTime, String transactionId) {
        if (rawDateTime == null || rawDateTime.isBlank()) {
            throw new InvalidTransactionDataException(
                    "transactionDate must not be null or blank. Transaction id = " + transactionId
            );
        }

        try {
            return LocalDateTime.parse(rawDateTime.trim());
        } catch (DateTimeParseException exception) {
            throw new InvalidTransactionDataException(
                    "invalid transactionDate format. Expected ISO format yyyy-MM-ddTHH:mm:ss. Transaction id = "
                            + transactionId
                            + ", raw transactionDate = "
                            + rawDateTime
            );
        }
    }
}
```

### 4.5. TransactionParserDemo.java

```java
import java.util.List;

public class TransactionParserDemo {

    public static void main(String[] args) {
        String rawJson = """
                [
                  {
                    "id": "TXN001",
                    "amount": "1500000",
                    "status": "SUCCESS",
                    "transactionDate": "2026-07-13T10:15:00"
                  },
                  {
                    "id": "",
                    "amount": "500000",
                    "status": "SUCCESS",
                    "transactionDate": "2026-07-13T11:00:00"
                  },
                  {
                    "id": "TXN003",
                    "amount": "abc",
                    "status": "SUCCESS",
                    "transactionDate": "2026-07-13T12:00:00"
                  },
                  {
                    "id": "TXN004",
                    "amount": "-100000",
                    "status": "FAILED",
                    "transactionDate": "2026-07-13T13:00:00"
                  },
                  {
                    "id": "TXN005",
                    "amount": "900000",
                    "status": "PENDING",
                    "transactionDate": "2026-07-13T14:00:00"
                  },
                  {
                    "id": "TXN006",
                    "amount": "700000",
                    "status": "SUCCESS",
                    "transactionDate": "13/07/2026"
                  }
                ]
                """;

        TransactionParser parser = new TransactionParser();
        List<TransactionDTO> transactions = parser.parse(rawJson);

        System.out.println("Valid transactions:");
        transactions.forEach(System.out::println);
    }
}
```

---

## 5. Kết luận

Prompt tối ưu cho bài toán import giao dịch JSON cần mô tả rõ 4 cấu phần kỹ thuật: Input, Processing, Output và Language/Technical constraints. Ngoài ra, do dữ liệu từ hệ thống Core Banking cũ thường có nhiều lỗi biên, prompt cần yêu cầu AI trình bày luồng xử lý từng bước và dry-run trước khi sinh code.

Cách thiết kế này giúp hạn chế lỗi nghiêm trọng như parse sai dữ liệu tiền tệ, bỏ sót transactionDate sai định dạng, làm sập toàn bộ batch import hoặc vô tình chấp nhận trạng thái giao dịch không hợp lệ.
