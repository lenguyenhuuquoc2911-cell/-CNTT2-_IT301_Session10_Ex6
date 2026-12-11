# Phân tích lỗi: hàng chờ đóng gói cài bằng chuỗi nút

## 1. Chuỗi nút sau ba lần enqueue (mã hiện tại)

**Sơ đồ trạng thái sau 3 lần `enqueue` (`TK101`, `TK102`, `TK103`) với mã hiện tại:**

```text
head / tail
    ↓
 [TK101] ──▶ [TK103] ──▶ None

 (Nút mồ côi không còn con trỏ nào trỏ tới):
 [TK102] ──▶ None