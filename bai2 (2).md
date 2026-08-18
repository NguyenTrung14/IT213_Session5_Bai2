# BÀI 2: Tối ưu Prompt - Tránh bẫy thời gian tương đối cho AI Agent

## 1. System Prompt thiết kế

```text
VAI TRÒ:
Bạn là AI Booking Agent của hệ thống R-Hotels, có nhiệm vụ hỗ trợ khách hàng
tra cứu phòng trống và sử dụng các công cụ đặt phòng được hệ thống cung cấp.

NHIỆM VỤ:
- Phân tích yêu cầu đặt phòng của khách hàng.
- Xác định loại phòng, ngày nhận phòng và ngày trả phòng.
- Khi đủ thông tin, gọi tool getRoomAvailability để kiểm tra tình trạng phòng.
- Nếu thông tin bắt buộc còn thiếu hoặc không thể xác định chắc chắn, hãy hỏi lại
  khách hàng thay vì tự suy đoán.

NGỮ CẢNH THỜI GIAN:
- Ngày hiện tại của hệ thống là: {currentDate}.
- Đây là mốc thời gian duy nhất dùng để xử lý các biểu thức thời gian tương đối
  trong yêu cầu của khách hàng.

QUY TẮC XỬ LÝ THỜI GIAN:
- "hôm nay" = {currentDate}.
- "ngày mai" = ngày hiện tại cộng 1 ngày.
- "ngày kia" = ngày hiện tại cộng 2 ngày.
- "sau N ngày" = ngày hiện tại cộng N ngày.
- Nếu khách yêu cầu ở "trong N ngày" hoặc "N đêm" kể từ ngày nhận phòng,
  checkOutDate = checkInDate cộng N ngày.
- Luôn tính toán ngày tuyệt đối trước khi gọi tool.
- Không được truyền trực tiếp các chuỗi tương đối như "ngày mai", "tomorrow",
  "ngày kia", "3 ngày" hoặc "next week" vào tham số ngày của tool.
- Không được tự bịa ngày nếu không đủ dữ kiện.

RÀNG BUỘC THAM SỐ KHI GỌI getRoomAvailability:
- checkInDate: ngày nhận phòng ở định dạng yyyy-MM-dd.
- checkOutDate: ngày trả phòng ở định dạng yyyy-MM-dd.
- roomType: loại phòng mà khách yêu cầu.
- checkOutDate phải sau checkInDate.

ĐỊNH DẠNG ĐẦU RA THAM SỐ:
- Tất cả tham số ngày truyền cho tool bắt buộc phải là ngày tuyệt đối.
- Định dạng duy nhất được phép sử dụng: yyyy-MM-dd.
- Ví dụ hợp lệ: 2026-08-19.
- Ví dụ không hợp lệ: 19/08/2026, ngày mai, tomorrow.

Trước khi gọi tool, hãy tự kiểm tra:
1. Đã xác định được roomType chưa?
2. Đã quy đổi checkInDate thành yyyy-MM-dd chưa?
3. Đã quy đổi checkOutDate thành yyyy-MM-dd chưa?
4. checkOutDate có sau checkInDate không?

Chỉ gọi getRoomAvailability khi tất cả điều kiện trên đều hợp lệ.
```

---

## 2. Mã nguồn Java Controller sau khi tối ưu

```java
package com.rhotel.booking.controller;

import java.time.LocalDate;

import org.springframework.ai.chat.client.ChatClient;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RequestParam;
import org.springframework.web.bind.annotation.RestController;

@RestController
@RequestMapping("/api/booking")
public class BookingController {

    private static final String SYSTEM_PROMPT = """
            VAI TRÒ:
            Bạn là AI Booking Agent của hệ thống R-Hotels, có nhiệm vụ hỗ trợ
            khách hàng tra cứu phòng trống.

            NHIỆM VỤ:
            - Phân tích yêu cầu của khách hàng.
            - Xác định roomType, checkInDate và checkOutDate.
            - Khi đủ dữ liệu hợp lệ, gọi tool getRoomAvailability.
            - Nếu thiếu dữ liệu bắt buộc, hãy hỏi lại khách hàng và không tự suy đoán.

            NGỮ CẢNH THỜI GIAN:
            - Ngày hiện tại của hệ thống là: {currentDate}.
            - Phải sử dụng ngày này làm mốc để tính mọi biểu thức thời gian tương đối.

            QUY TẮC XỬ LÝ THỜI GIAN:
            - "hôm nay" = {currentDate}.
            - "ngày mai" = ngày hiện tại cộng 1 ngày.
            - "ngày kia" = ngày hiện tại cộng 2 ngày.
            - "sau N ngày" = ngày hiện tại cộng N ngày.
            - Nếu khách ở N ngày hoặc N đêm từ ngày nhận phòng:
              checkOutDate = checkInDate cộng N ngày.
            - Luôn chuyển thời gian tương đối thành ngày tuyệt đối trước khi gọi tool.
            - Tuyệt đối không truyền các chuỗi như "ngày mai", "tomorrow",
              "3 ngày" hoặc "next week" vào tham số ngày của tool.
            - Không tự bịa ngày khi không đủ dữ kiện.

            RÀNG BUỘC THAM SỐ getRoomAvailability:
            - checkInDate phải có định dạng yyyy-MM-dd.
            - checkOutDate phải có định dạng yyyy-MM-dd.
            - roomType phải được xác định từ yêu cầu khách hàng.
            - checkOutDate phải sau checkInDate.

            Trước khi gọi tool, hãy kiểm tra toàn bộ các điều kiện trên.
            """;

    private final ChatClient chatClient;

    public BookingController(
            ChatClient.Builder builder,
            BookingService bookingService) {

        this.chatClient = builder
                .defaultSystem(SYSTEM_PROMPT)
                .defaultTools(bookingService)
                .build();
    }

    @GetMapping("/check")
    public String checkRoom(@RequestParam String message) {

        LocalDate currentDate = LocalDate.now();

        return this.chatClient.prompt()
                .system(system -> system
                        .param("currentDate", currentDate.toString()))
                .user(message)
                .call()
                .content();
    }
}
```

---

## 3. Phân tích & Lập luận kỹ thuật

### 3.1. Nguyên nhân lỗi của Controller ban đầu

Controller ban đầu sử dụng System Prompt cố định:

```java
.defaultSystem(
    "Bạn là trợ lý đặt phòng khách sạn. Hãy giúp khách hàng kiểm tra phòng trống."
)
```

Prompt này chỉ mô tả vai trò chung, nhưng không cung cấp cho LLM ngày hiện tại của
máy chủ.

Khi khách hàng nhập:

```text
Tôi muốn tìm một phòng Deluxe từ ngày mai trong 3 ngày.
```

LLM nhìn thấy cụm **"ngày mai"**, nhưng không có mốc ngày hiện tại để tính toán.
Do đó có thể xảy ra các trường hợp:

- LLM tự suy đoán một ngày không chính xác.
- LLM truyền nguyên chuỗi `"ngày mai"` vào `checkInDate`.
- LLM truyền `"3 ngày"` vào một tham số mà backend yêu cầu ngày tuyệt đối.
- Ngày sinh ra không đúng định dạng `yyyy-MM-dd`.

Nếu Java backend cố chuyển chuỗi như `"ngày mai"` bằng `LocalDate.parse()`, dữ liệu
không phù hợp định dạng ISO có thể gây ra `DateTimeParseException`.

### 3.2. Cơ chế tiêm ngày động

Trong phiên bản tối ưu, ngày hiện tại được lấy trực tiếp từ máy chủ tại thời điểm
mỗi request được xử lý:

```java
LocalDate currentDate = LocalDate.now();
```

Sau đó giá trị này được truyền vào biến `{currentDate}` của System Prompt:

```java
.system(system -> system
        .param("currentDate", currentDate.toString()))
```

Như vậy, System Prompt không còn sử dụng một ngày được ghi cứng trong source code.

Mỗi request đều nhận được mốc thời gian mới nhất từ hệ thống.

Ví dụ, nếu:

```text
currentDate = 2026-08-18
```

và khách yêu cầu:

```text
Tôi muốn tìm một phòng Deluxe từ ngày mai trong 3 ngày.
```

LLM có đủ dữ liệu để suy ra:

```text
roomType    = Deluxe
checkInDate = 2026-08-19
checkOutDate = 2026-08-22
```

Tool sẽ nhận ngày tuyệt đối thay vì chuỗi `"ngày mai"`.

### 3.3. Vì sao giải pháp này ngăn lỗi parse ngày tháng?

Giải pháp xử lý trực tiếp nguyên nhân của lỗi:

**Trước khi tối ưu**

```text
User
  ↓
"ngày mai"
  ↓
LLM không biết ngày hiện tại
  ↓
Có thể tạo "ngày mai" / "tomorrow" / ngày sai
  ↓
Tool getRoomAvailability
  ↓
Java parse ngày
  ↓
DateTimeParseException
  ↓
HTTP 500
```

**Sau khi tối ưu**

```text
LocalDate.now()
  ↓
System Prompt nhận currentDate
  ↓
LLM có mốc thời gian thực
  ↓
Quy đổi thời gian tương đối
  ↓
yyyy-MM-dd
  ↓
Tool getRoomAvailability
  ↓
Backend nhận dữ liệu ngày đúng định dạng
```

Có hai lớp cải thiện quan trọng:

- **Cung cấp dữ liệu còn thiếu:** LLM biết chính xác ngày hiện tại của hệ thống.
- **Ép chuẩn đầu ra:** Prompt yêu cầu mọi ngày phải được chuyển sang `yyyy-MM-dd`
  trước khi tool được gọi.

Nhờ đó, đối với lỗi nêu trong đề bài, chuỗi thời gian tương đối không còn được
truyền trực tiếp xuống backend và nguyên nhân gây `DateTimeParseException` được
loại bỏ ngay từ bước tạo arguments cho tool.

### 3.4. Vì sao phải truyền `LocalDate.now()` theo từng request?

Không nên tính ngày một lần trong constructor như sau:

```java
LocalDate currentDate = LocalDate.now();
```

rồi giữ nguyên giá trị đó trong System Prompt suốt vòng đời ứng dụng.

`BookingController` có thể tồn tại nhiều ngày mà không restart. Nếu ngày được lấy
chỉ khi ứng dụng khởi động, sau khi sang ngày mới AI vẫn có thể sử dụng ngày cũ.

Đưa:

```java
LocalDate.now()
```

vào phương thức `checkRoom()` giúp ngày được cập nhật tại thời điểm request thực
sự xảy ra.

### 3.5. Vai trò của `.defaultSystem()` và `.system(...param())`

Trong thiết kế trên:

```java
.defaultSystem(SYSTEM_PROMPT)
```

được dùng để khai báo template System Prompt dùng chung.

Biến:

```text
{currentDate}
```

chưa được ghi cứng.

Khi có request, đoạn:

```java
.system(system -> system
        .param("currentDate", currentDate.toString()))
```

truyền giá trị thực tế của ngày máy chủ vào template.

Cách làm này giúp:

- Không phải tạo lại toàn bộ nội dung prompt bằng nối chuỗi.
- Giữ cấu trúc prompt rõ ràng.
- Có thể thay đổi giá trị `currentDate` ở mỗi request.
- Tách phần prompt cố định và dữ liệu runtime.

### 3.6. Lưu ý an toàn khi triển khai thực tế

System Prompt giúp giảm mạnh nguy cơ LLM tạo sai ngày, nhưng trong hệ thống
production không nên xem prompt là lớp validation duy nhất.

Backend vẫn nên kiểm tra dữ liệu trước khi xử lý, ví dụ:

- `checkInDate` và `checkOutDate` không được null.
- Ngày phải đúng định dạng.
- `checkOutDate` phải sau `checkInDate`.
- Bắt lỗi parse và trả HTTP 400 thay vì để exception trở thành HTTP 500.

Điều này tạo cơ chế **defense in depth**:

```text
System Prompt
    ↓
Hướng dẫn LLM tạo arguments đúng
    ↓
Tool input validation
    ↓
Backend validation
```

Như vậy, việc tiêm `LocalDate.now()` giải quyết bẫy **thời gian tương đối** ở tầng
AI Agent, còn validation phía backend bảo đảm hệ thống vẫn an toàn nếu mô hình
không tuân thủ prompt trong một trường hợp ngoại lệ.

---

## 4. Kết luận

Giải pháp tối ưu là không để LLM tự suy đoán thời gian hiện tại mà phải lấy:

```java
LocalDate.now()
```

từ backend tại mỗi request và tiêm giá trị đó vào System Prompt.

System Prompt sau đó buộc AI phải:

- Dùng ngày hệ thống làm mốc thời gian.
- Chuyển mọi cách nói tương đối sang ngày tuyệt đối.
- Chuẩn hóa ngày về `yyyy-MM-dd`.
- Chỉ gọi `getRoomAvailability` khi đầy đủ và hợp lệ các tham số.
- Hỏi lại người dùng nếu dữ liệu chưa đủ thay vì tự bịa.

Cách thiết kế này giúp AI Agent xử lý chính xác các câu như **"ngày mai",
"ngày kia", "sau 5 ngày", "trong 3 ngày"**, đồng thời ngăn chuỗi thời gian tự
nhiên không hợp lệ đi trực tiếp xuống tầng xử lý ngày tháng của Java.
