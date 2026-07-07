# BÀI 2: Tối ưu Prompt (Thực hành viết Prompt giải nghĩa Stack Trace và gỡ lỗi)

## Nội dung Prompt sau khi tối ưu

```
Bạn là một chuyên gia gỡ lỗi Java (Java Debugger Senior).

Dưới đây là mã nguồn gây lỗi và Stack Trace thực tế:

--- Mã nguồn (UserManager.java) ---
import java.util.List;

public class UserManager {
    private List<String> users;

    public void addUser(String user) {
        users.add(user);
    }
}

--- Stack Trace ---
Exception in thread "main" java.lang.NullPointerException: Cannot invoke "java.util.List.add(Object)" because "this.users" is null
    at UserManager.addUser(UserManager.java:7)
    at Main.main(Main.java:6)

Yêu cầu:
1. Phân tích nguyên nhân gốc rễ (Root Cause) của lỗi.
2. Đề xuất cách sửa chữa an toàn nhất bằng cách khởi tạo danh sách users là new ArrayList<>().
3. Đảm bảo không phá vỡ tính bao đóng (Encapsulation) của OOP: không public hóa trường users, không expose danh sách trực tiếp ra ngoài.
4. Trình bày mã nguồn Java hoàn chỉnh đã sửa trong khối code markdown.
```

---

## Đoạn mã nguồn Java hoàn chỉnh do AI sinh ra

```java
import java.util.ArrayList;
import java.util.List;

public class UserManager {
    private List<String> users;

    public UserManager() {
        this.users = new ArrayList<>();
    }

    public void addUser(String user) {
        if (user == null) {
            throw new IllegalArgumentException("User cannot be null");
        }
        users.add(user);
    }

    public List<String> getUsers() {
        return new ArrayList<>(users);
    }

    public int getUserCount() {
        return users.size();
    }

    public boolean removeUser(String user) {
        return users.remove(user);
    }
}
```

**Giải thích:**
- **Root Cause**: Biến `users` là `null` vì chưa được khởi tạo (thiếu constructor khởi tạo `ArrayList`).
- **Cách sửa**: Thêm constructor khởi tạo `this.users = new ArrayList<>()`.
- **Bao đóng**: Trường `users` vẫn là `private`. Phương thức `getUsers()` trả về bản sao (`new ArrayList<>(users)`) để ngăn bên ngoài sửa danh sách gốc. Thêm validation `addUser` và các phương thức tiện ích.
