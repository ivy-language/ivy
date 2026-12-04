# Cấu trúc C++ bị Vyn từ bỏ

- **Trạng thái**: Accepted (I1) — nguồn duy nhất cho danh sách drop của 0.7
- **Ngày**: 2026-08-20 (Accepted: 2026-12-01)
- **Hợp đồng 0.7**: [vyn07.md](vyn07.md)

---

## 1. Tổng quan

Vyn là subset của C++: chỉ giữ những gì tinh hoa nhất, cấu trúc nào không thể
đảm bảo an toàn — hoặc bị thay thế hoàn toàn bởi cú pháp khác — đều bị loại khỏi
ngôn ngữ. Tài liệu này ghi lại từng quyết định loại bỏ, lý do, và cách thay thế.

Mỗi mục loại bỏ đều an toàn nhờ **one-way source compatibility**: Vyn ⊂ C++,
nên ai thực sự cần cấu trúc đã loại thì compile file đó bằng clang/g++ — không
mất khả năng nào, chỉ mất sự tiện.

Tính năng **chưa thiết kế** — chưa từng bị loại, chỉ là self-host không cần nên bị bỏ qua —
ghi ở [deferred.md](deferred.md), không ghi ở đây.

---

## 2. Danh sách loại bỏ đã thi hành

| # | Cấu trúc | Site | Fixture |
|---|---|---|---|
| 2.1 | `union` | `parser.vyn:3439` (khai báo), `:3382` (biểu thức) | `parser/err/i1_union.vyn` |
| 2.2 | `constinit` | `parser.vyn:3445` (khai báo), `:3390` (biểu thức) | `parser/err/i1_constinit.vyn` |
| 2.3 | `try` / `catch` / `throw` | `parser.vyn:3560` (câu lệnh), `:3407` (biểu thức) | `parser/err/i1_exceptions.vyn` |
| 2.4 | `goto` / label | `parser.vyn:3552` (câu lệnh), `:3415` (biểu thức) | `parser/err/i1_goto.vyn` |
| 2.5 | `final` | `parser.vyn:4577` | `parser/err/i1_final.vyn` |
| 2.6 | `using namespace` | `parser.vyn:4703` | `parser/err/i1_using_namespace.vyn` |

Mỗi dòng có **một** câu báo lỗi nêu tên cấu trúc và cách thay thế; fixture
pin đúng chuỗi đó trong golden. Câu báo lỗi là hợp đồng: đổi chữ phải đổi
fixture trong cùng commit.

### 2.1. `union`

**Quyết định**: loại hoàn toàn, kể cả trong `unsafe`.

**Lý do**:

1. Vyn phân tích lifetime/move theo từng field; union không có khái niệm field
   "đang sống", nên không thể quyết định field nào cần chạy destructor hay
   field nào đang bị move.
2. Type-punning (`int` ↔ `float` qua cùng vùng nhớ) phá giả định của C2; muốn
   đọc byte thô thì đã có `reinterpret_cast` trong `unsafe`.
3. ABI cần layout chồng lấn thì viết bằng C và `import cpp`, không cần union
   trong ngôn ngữ.

**Thay thế**: struct có tag + `switch`; hoặc unsafe cast khi thật sự cần ABI.

```vyn
struct Value {
    int32 tag;      // 0 = i, 1 = f
    int32 i;
    float32 f;
}
```

**Site**: `parser.vyn:3439` (`dropped_decl_keyword`, namespace/block scope),
`:3382` (vị trí biểu thức).
**Fixture**: `selfhost/corpus/parser/err/i1_union.vyn`.

### 2.2. `constinit`

**Quyết định**: loại; `const` + khởi tạo bằng hằng đã đủ.

**Lý do**: `constinit` chỉ khác `const` ở chỗ bắt buộc khởi tạo tĩnh và cấm
khởi tạo động. Vyn không có global mutable state (mọi biến toàn cục là `const`
hoặc hằng), nên khác biệt đó không tồn tại — giữ lại chỉ là cú pháp thừa.

**Thay thế**: `const int32 answer = 42;`

**Site**: `parser.vyn:3445`, `:3390`.
**Fixture**: `selfhost/corpus/parser/err/i1_constinit.vyn`.

### 2.3. `try` / `catch` / `throw`

**Quyết định**: loại; lỗi là giá trị, không phải luồng điều khiển ẩn.

**Lý do**:

1. Unwinding cần runtime (bảng landing-pad, personality routine) — Vyn không
   có runtime ngoài `std/rt.vyn`.
2. `throw` đi xuyên qua khung hình mà compiler không thấy, nên borrow/lifetime
   đã chứng minh trước đó có thể sai tại điểm `catch`.
3. Lỗi phải hiện trong chữ ký hàm; `expected<T, E>` làm điều đó, `throw` thì không.

**Thay thế**: `expected<T, E>` ([std/expected.vyn](../std/expected.vyn)),
`optional<T>`; hàm trả mã lỗi + `switch`.

```vyn
fn parse(text: str) -> expected<int32, ParseError> {
    // return ParseError::BadDigit;
}
```

**Site**: `parser.vyn:3560` (câu lệnh `try`/`throw`), `:3407` (biểu thức).
**Fixture**: `selfhost/corpus/parser/err/i1_exceptions.vyn`.

### 2.4. `goto` / label

**Quyết định**: loại; không có label trong grammar.

**Lý do**:

1. `goto` nhảy qua khởi tạo biến → đối tượng chưa được dựng đã bị dùng, đúng
   loại lỗi mà borrow checker phải chứng minh là không xảy ra.
2. Self-host không cần: mọi chỗ dùng `goto` trong C++ cũ đều viết lại được
   bằng vòng lặp + hàm phụ (đã làm khi port).

**Thay thế**: tách vòng lặp thành hàm, dùng `break`/`continue`/`return`;
cleanup bằng destructor/`defer`-style scope.

**Site**: `parser.vyn:3552` (câu lệnh), `:3415` (biểu thức).
**Fixture**: `selfhost/corpus/parser/err/i1_goto.vyn`.

### 2.5. `final`

**Quyết định**: loại; 0.7 không có devirtualize tường minh.

**Lý do**: `final` chưa từng tồn tại trong ngôn ngữ, nên không có hành vi nào
để đo. Nhận `final` bây giờ là hứa rằng compiler sẽ dùng nó để bỏ dispatch ảo —
việc chưa có trong codegen. Không hứa thì đừng nhận cú pháp.

**Thay thế**: không cần — `virtual` + dispatch thường; devirtualize tự động
thuộc 7.x nếu có số đo.

**Site**: `parser.vyn:4577`.
**Fixture**: `selfhost/corpus/parser/err/i1_final.vyn`.

### 2.6. `using namespace`

**Quyết định**: loại; `using X = ...` (alias) vẫn giữ.

**Lý do**: name lookup phụ thuộc thứ tự `#include`/`import` của file khác —
đúng thứ "hành vi phụ thuộc môi trường" mà Vyn loại bỏ. Một cái tên trong file
phải chỉ đúng một khai báo nhìn thấy được trong chính file đó.

**Thay thế**: `import math;` + gọi `math::sqrt`; hoặc alias tường minh
`using Vec = math::Vec;`.

**Site**: `parser.vyn:4703`.
**Fixture**: `selfhost/corpus/parser/err/i1_using_namespace.vyn`.

### 2.7. Giới hạn đã biết: dạng viết chưa có hook riêng

Sáu cấu trúc ở bảng trên được nhận diện và báo đúng câu. Bốn dạng *viết* khác
của cùng cấu trúc chưa có nhánh riêng, nên người dùng vẫn bị chặn nhưng bằng
câu lỗi chung của parser (đo bằng stage1 của commit này, `-c` từng file):

| Viết | Câu hiện tại | Ghi chú |
|---|---|---|
| `virtual void f() final { }` | `expected '{' for method body or ';' for a declaration` | hook `final` chỉ chạy sau tên class/struct, không chạy sau tên method |
| `using namespace std;` trong thân hàm | `unexpected token in expression` | hook `parser.vyn:4703` chỉ ở file scope |
| `union { ... };` trong thân struct | `expected field or method declaration in struct body` | `parse_struct_body` chưa gọi `dropped_decl_keyword()` |
| nhãn `x:` (không có `goto`) | `expected ';' after expression` | `goto` có hook, nhãn đứng một mình thì không |

Cả bốn vẫn là **lỗi compile**, không phải cú pháp được nhận: khác biệt nằm ở
chất lượng thông điệp, không ở quyết định loại bỏ. Mở rộng hook là việc của
7.x; fixture `i1_*` pin những dạng đã có hook.

---

## 3. Đã chốt, chưa thi hành: `T a(x)` (direct-initialization)

**Quyết định**: loại hoàn toàn — kể cả trong `unsafe`. **Chưa thi hành** ở 0.7:
parser vẫn nhận `T a(args)` như call constructor cho struct; với kiểu vô hướng
nó rơi vào nhánh gọi hàm và báo `undeclared function`. Đây là thay đổi breaking
(mọi fixture dùng constructor dạng ngoặc tròn sẽ đổi), nằm ngoài bảng 8 cấu
trúc của I1, nên dời sang 7.x.

**Lý do**:

1. **Most vexing parse**: `T x();` là khai báo hàm, không phải biến. `T x{}` luôn
   là biến — bỏ dạng ngoặc tròn loại cả lớp ambiguity này.
2. **Narrowing**: `int a{0.5}` báo lỗi lúc compile; `int a(0.5)` truncate im lặng.
3. **Thừa với scalar**: `T x = e` và `T x{e}` bao phủ mọi trường hợp.
4. **Không bán năng lực nào**: khác cast/`malloc`, `T a(x)` không mở khoá gì mà
   `=`/`{}` không làm được — nên `unsafe` không hồi sinh nó (*unsafe chỉ cấp
   năng lực, không hồi sinh cú pháp*).

**Thay thế**:

```vyn
int32 a = 0;        // copy-init
int32 a{0};         // list-init (không narrowing)
Widget w = Widget{1, 2};   // builder/factory
```

**Khi thi hành** (7.x): cải thiện câu báo lỗi tại chỗ gặp `(` sau tên biến:

```
error: direct-initialization `T a(x)` is not supported in Vyn;
       use `=` or `{ }` instead
```

---

## 4. Các mục tiếp theo

- [ ] `T a(x)` — thi hành như mô tả §3 (breaking, 7.x).
- [ ] `new` / `delete` ngoài `unsafe` — đã cấm, thông điệp nằm ở HIR chứ không
      phải danh sách drop này.
- [ ] C++ compatibility types (`int`, `float`, `double`) — chỉ khi
      `#pragma vyn cnumber` ([types.md](types.md)).
