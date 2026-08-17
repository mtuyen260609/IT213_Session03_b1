**Bài 1: Phân tích & Lựa chọn cấu hình đa môi trường**

**1. Phương án chốt: Chọn Phương án B**

*Lý do:*

- **Về cơ chế Spring Profiles:** Cách B làm đúng theo chuẩn của Spring Boot luôn là chia file cấu hình theo định dạng `application-{profile}.properties`. Khi chạy thì mình chỉ cần trỏ `spring.profiles.active` vào profile tương ứng (thông qua file gốc hoặc truyền tham số lúc chạy) là Spring tự động nạp đúng file. Rất gọn và đúng bài.
- **Tính đóng gói, cô lập:** Code chạy ở môi trường nào thì chỉ thấy cấu hình của môi trường đó thôi. Việc tách hẳn cấu hình local (Ollama) và cloud (OpenAI) ra hai file riêng biệt giúp dự án không bị nhiễu. Đồng thời cũng an toàn hơn, tránh được vụ vô tình rò rỉ API key khi không cần thiết.
- **Dễ bảo trì:** Tách bạch thế này sau này maintain dễ hơn nhiều. Lúc cần đổi model hay cập nhật API key trên production thì cứ mở đúng file `application-cloud.properties` ra sửa, chả sợ ảnh hưởng gì tới lúc ae đang dev ở local. Khi deploy cũng chỉ cần set lại tham số môi trường, hoàn toàn không cần chạm tới file Java hay comment code.

---

**2. Phân tích các lỗi của Phương án A và C**

*Phương án A (Gộp tất cả vào một file):*
- Lỗi lớn nhất ở đây là nguy cơ xung đột Bean. Do dự án có xài cả 2 thư viện của Ollama và OpenAI, nên nếu để cấu hình cả 2 thằng phơi ra trong cùng một file, cơ chế Auto-configuration của Spring AI sẽ quét thấy và hì hục tạo luôn cả 2 Bean `ChatModel`. Đến lúc app chạy và cần inject interface `ChatModel` vào các service, Spring nó sẽ văng lỗi `NoUniqueBeanDefinitionException` vì có đến 2 bean mà nó không biết phải ưu tiên lấy thằng nào.
- Cách này cũng rất "tù" ở chỗ mỗi lần muốn đổi môi trường chắc lại phải chui vào file properties comment rồi uncomment từng dòng bằng tay. Dễ thao tác nhầm hoặc lúc đưa lên server lại quên chưa sửa.

*Phương án C (Tự chế properties):*
- Đầu tiên là sai syntax cấu hình. Spring AI người ta quy định dùng `base-url` (ví dụ `spring.ai.ollama.base-url`) chứ không phải mỗi chữ `url` như đề đưa.
- Lỗi chí mạng nhất là tự chế ra cái key `spring.ai.active-model-type=ollama`. Cái Auto-configuration của Spring AI làm gì có tính năng nào đọc cái key này để quyết định tạo bean.
- Vì Spring nó không hiểu cái key lạ hoắc này, nên nó sẽ không tự động cấu hình Bean `ChatModel` cho mình luôn. Kết quả là app tịt, không chạy được. Muốn app chạy thì lập trình viên bắt buộc phải đẻ thêm class `@Configuration` bằng Java, lôi mấy cái key tự chế kia vào rồi tự code if-else để khởi tạo Bean bằng tay. Điều này vi phạm thẳng cánh yêu cầu *"không cần sửa đổi bất kỳ dòng mã nguồn Java nào"* của đề bài. Nên phương án này loại từ vòng gửi xe.