# Kế hoạch Vyn 0.7 — Hoàn thành ngôn ngữ

- **Trạng thái**: 🚧 Sẵn sàng chạy — chưa sửa dòng code nào
- **Cập nhật**: 2026-11-29 (rev 2 — sau review: cắt provenance, thêm điều khoản breaking, thêm I3b)
- **Người tạo**: User + AI
- **Tiền đề**: [OLD_PLAN2.md](file:///d:/project/Vyn/ivyc/OLD_PLAN2.md) (0.5 = `H0`–`H9`, **0.6 = toàn bộ H10**, ✅), [OLD_PLAN1.md](file:///d:/project/Vyn/ivyc/OLD_PLAN1.md) (0.1, ✅)
- **Mã bước**: `I0`–`I6` + `I3b` cho 0.7.0; dòng 7.x tiếp nối bằng `I7`, `I8`, … (§8). `H0`–`H9` là 0.5, `H10` là 0.6 — ba dải mã tách rời để grep lịch sử không lẫn.

---

## 0. Bản đồ phiên bản

| Version | Phạm vi | Trạng thái |
|---|---|---|
| **0.5** | Self-host: port compiler sang Vyn, xoá `src/**` (`H0`–`H9`) | ✅ 2026-11-22 |
| **0.6** | **Toàn bộ H10** — bug-compat, 57 mục loại A `fixed`/`accepted` | ✅ 2026-11-28, **chưa đóng dấu, chưa tag** |
| **0.7** | **Toàn bộ kế hoạch này** — hoàn thành ngôn ngữ, cho phép breaking có kiểm soát | 🚧 |
| **0.7.1** … **0.7.n** | Từng gói `I7`, `I8`, … của dòng 7.x (§8) | 📋 chờ mở |
| **0.8** | **Chỉ thư viện** — không cú pháp, không thiết kế ngôn ngữ | 🔒 sau khi 7.x đóng |

Version trong code vẫn `0.5.0` (`selfhost/app/buildinfo.vyn:19`, default `-Version` ở
`selfhost/build.ps1:52`): dòng 0.6 đã xong về kỹ thuật nhưng **chưa có mốc phát hành**.
I0 đóng dấu `0.6.0`; I6 đóng dấu `0.7.0`.

Toàn bộ dòng **7.x** là hoàn thiện ngôn ngữ; **0.8 chỉ làm thư viện**. Mã `I` chạy liên
tục qua các bản 7.x (`I7`, `I8`, …), không đánh lại từ `I0`.

---

## 1. Mục tiêu

### 1.0. Điều khoản nền: 0.7 là pre-1.0 — breaking change được phép, có kiểm soát

Đây là điều khoản đứng **trên** mọi nguyên tắc khác trong tài liệu này. Không có nó,
kế hoạch sẽ tự trói mình vào việc giữ nguyên hành vi sai (như giữ `unsafe` kiêm nhiệm
tắt borrow check) chỉ vì sợ golden đỏ.

**Được phép** đổi hành vi đã có, kể cả hành vi đang được golden đóng băng, **nếu** đủ ba
điều kiện:

1. **Có mục changelog** `CHANGELOG.md` mục `0.7.0`, ghi rõ *cũ → mới* và lý do.
2. **Diagnostic chỉ đúng chỗ cần sửa**: code cũ dùng hành vi bị bỏ phải báo lỗi tại
   đúng dòng/cột đó, kèm hướng sửa (`unverified { }`, `static_assert`, …), không báo
   lan sang dòng khác.
3. **Self-host + `std/` migrate sạch trước I6**, golden được re-bless có
   `provenance=expected:I<x>`.

Golden là **lưới an toàn**, không phải hiến pháp: nó bắt hỏng ngoài ý muốn, không cấm
sửa thiết kế sai. Mọi thay đổi đã chốt ở I1/I3/I3b/I4 đều được phép cập nhật golden.
Ngược lại, re-bless mà không có mục changelog + diagnostic đúng chỗ là **vi phạm**.

### 1.1. Ba thứ cần đóng

1. **Bề mặt ngôn ngữ** — mỗi cấu trúc còn bị từ chối phải có quyết định *implement*
   hoặc *drop + thay thế*, kèm fixture. Không còn trạng thái lửng `yet`.
2. **Ownership** — `unverified { }` chạy thật, **và `unsafe` không còn quyền tắt B1/B2**.
   Năm năng lực được đo bằng số (`--audit-unsafe`), không suy luận.
3. **Người dùng** — mỗi tính năng có trang tài liệu + fixture; không trang nào mô tả
   thứ compiler chưa làm.

### 1.2. Không thuộc 0.7.0 — nhưng vẫn thuộc 7.x (§8)

Không mục nào dưới đây chuyển sang 0.8: **0.8 chỉ có thư viện.**

- `unverified fn` → **I7 (0.7.1)**.
- Provenance side-table, note dataflow, `--warn-unverified-escape` → **I8 (0.7.2)**
  (cần summary callee, nên phải sau I7).
- `has_mutable` → counter (borrow lồng nhau đúng nghĩa) → **I9 (0.7.3)**.
- Sửa C2 (`unsafe` thôi tắt bounds check) → **I10 (0.7.4)**, sau khi chốt ngữ nghĩa.

---

## 2. Nguyên tắc

| # | Nguyên tắc | Nội dung |
|---|-----------|----------|
| P1 | **Đo trước khi sửa** | `--audit-*` chạy trước, sửa sau. Số liệu ghi vào `selfhost/I_NOTES.md`, không tạo báo cáo riêng |
| P2 | **File + dòng + reachability** | Mọi khẳng định kèm chỗ đọc được **và** đường chạy thật. Ghi rõ *dòng guard* hay *dòng khai báo hàm* — hai thứ khác nhau (`check_return` khai báo `:1631`, guard `:1643`) |
| P3 | **Một mục một commit** | Code + fixture + golden + changelog cùng commit; message `I<x>: <mô tả>` |
| P4 | **Không đổi layout record** | Stride pool là số viết cứng (§3.3). Thêm field phải sửa **mọi** literal trong cùng commit |
| P5 | **Golden có provenance** | Record mới ghi `provenance=expected:I<x>`; re-bless hợp lệ theo §1.0 |
| P6 | **Cột không-làm** | Mỗi mục bắt buộc có dòng *Không làm* |
| P7 | **Tài liệu đi cùng** | Trang chỉ đổi sang *shipped* khi fixture xanh; trang không được mô tả thứ đã bị cắt khỏi 0.7 |
| P8 | **Baseline bất động** | I0 chốt số liệu; so sánh với baseline, không so với trí nhớ |
| P9 | **Breaking có kiểm soát** | Ba điều kiện §1.0 cho **mỗi** thay đổi hành vi; không gộp nhiều breaking vào một commit |

---

## 3. Xuất phát điểm (đo tại 2026-11-29)

| Số liệu | Giá trị | Nguồn |
|---|---|---|
| Fixture corpus | **1116** `.vyn` — codegen 291, hir 440, interp 24, lexer 46, mir 98, parser 112, pp 105 | `selfhost/corpus/**` |
| Golden | **1114** fixture × **10** mode (`lex,tokens,ast,hir,mir,llvm,c,o,run,link`), format 1 | `selfhost/golden/manifest.txt:2-3` |
| Cổng oracle-free | `check_golden.ps1`, gọi từ `build.ps1:477-508` | `selfhost/build.ps1` |
| Cổng tái lập | `check_repro.ps1` | `selfhost/check_repro.ps1:1-10` |
| Version trong code | `0.5.0` — dòng 0.6 chưa đóng dấu | `selfhost/app/buildinfo.vyn:19`, `build.ps1:52` |
| `unverified` trong compiler | **0 hit** | grep `selfhost/**/*.vyn` |
| Khối `unsafe {` trong selfhost+std (không corpus) | **1707** trong **37** file (`selfhost` 1646/30 + `std` 61/7) | đo 2026-11-29, khối lượng migrate của I3b; corpus riêng: 104 khối/101 file, chỉ re-bless |
| `require_unsafe` (năng lực A) | **15** call site, định nghĩa `hir_builder.vyn:1185` | |

### 3.1. Đã có spec, chưa có code

- [spec/ownership.md](file:///d:/project/Vyn/ivyc/spec/ownership.md) §7 (năm năng lực, ngữ nghĩa `unverified`,
  vì sao không early-return, C1 là guard thật, C2 nợ kỹ thuật) và §8 (Phase 0/1/2) — thiết kế xong.
- [docs/Ownership/Unsafe_vs_Unverified.md](file:///d:/project/Vyn/ivyc/docs/Ownership/Unsafe_vs_Unverified.md) — 241 dòng,
  trạng thái *accepted design, not shipped*.
- 0.7 **không tranh luận lại thiết kế**. Việc còn lại là implement + dọn hành vi cũ.

### 3.2. Năm năng lực và chỗ chặn (dùng cho I2/I3/I3b)

| Nhóm | Nội dung | Chỗ chặn |
|---|---|---|
| **A** | quyền thao tác thô | `hir_builder.vyn:1185` `require_unsafe`, 15 call site |
| **B1** | 4 diagnostic borrow/lifetime | guard `1273` (`check_borrow`, khai báo `1272`, trả `bool`), `1369` (`check_assign_borrow`, `1368`, `void`), `1643` (`check_return`, `1631`, `void`), `1755` (`check_ref_binding`, `1754`, `void`) |
| **B2** | state borrow | guard `1431` (`register_borrower`, `1429`); release `1467-1526` |
| **C1** | move-state ở MIR | `2149`, `2411`, `mark_moved_out` `2436` — **guard thật**, `unverified` giữ; xem §7.4 |
| **C2** | bỏ bounds check array tĩnh | `emitter.vyn:974` ← `:2515`; cờ đặt ở `mir_builder.vyn:1852` — **giữ** |

`check_store` (`1804`, guard `1805`) là guard thứ 8 trên `unsafe_depth_`: **không tới được ngoài `unsafe`**,
còn trong `unsafe` interpreter dùng nó có chủ đích (comment `1797-1803`); thuộc I4, không I3b.

Tổng cộng **8** chỗ đọc `unsafe_depth_` để chặn kiểm tra. I3b gỡ **5** (B1×4 + B2);
còn lại `2149`/`2411` (C1, `unverified` chạy lại) và `1805` (chờ I4). `1852` không nằm trong 8:
nó đặt cờ `in_unsafe` cho codegen (C2), vẫn giữ nguyên.

### 3.3. Stride viết cứng (lý do P4)

| Record | Stride | Site |
|---|---|---|
| `HExpr` / `HStmt` | 152 / 136 | `hir_builder.vyn:380` / `:383` |
| `AExpr` / `AStmt` | 176 / 136 | `parser.vyn:383` / `:384` |
| `AFunction` | 248 | `parser.vyn:372`, `:399` |
| `BorrowState` / `ActiveRef` | 24 / 32 | `mir_builder.vyn:722` / `:727` |

`sizeof` không tin được ở đây: `selfedgeprobe.vyn:49-54` ghi rõ nó báo thiếu với struct
lồng import. Thêm field mà quên literal → ghi lẫn record kế tiếp, **golden không bắt được**.

---

## 4. Bảng bước

| Mã | Tên | Sản phẩm | Breaking? | Không làm |
|---|---|---|---|---|
| **I0** | Đóng dấu 0.6 + baseline | bump `0.6.0` (`buildinfo.vyn:19` + `build.ps1:52`), tag `0.6.0`, mở `I_NOTES.md` | — | không sửa code |
| **I1** | Hợp đồng ngôn ngữ 0.7 | `spec/vyn07.md` (link) + `spec/dropped.md` nâng *Accepted* (nguồn duy nhất) | có (bind mới) | không implement cả 8 cấu trúc |
| **I1b** | Bốn lỗi layout lộ ra khi làm I1 | `lower_new` (vptr), guard đệ quy, `layout_struct`, `max_align_t`; 4 fixture | có (`sizeof` của struct kế thừa đổi) | không mở lại base-walk `MStruct.bnames` |
| **I1c** | Năm lỗ hổng bốn review I1b chỉ ra | `layout_spec` phẳng, `cvis_` theo chỉ số toàn cục, init-list vptr, `new` template-id, depth>64; 4 fixture | có (`sizeof` của specialization đổi) | không đổi ABI `max_align_t`, không sửa `sizeof(A[N])` |
| **I2** | Đo trước khi sửa | `--audit-unsafe`, `--audit-mir-after-hir-error`, `audit_unsafe.ps1`, 3 số trong `I_NOTES.md` | — | không đổi ngôn ngữ, không sửa guard |
| **I3** | `unverified { }` | keyword + block + suppress tại 5 site B | — (thêm mới) | không đổi codegen, không đụng C1/C2 |
| **I3b** | Tước B1/B2 khỏi `unsafe` | gỡ 5 guard + migrate selfhost/std | **có, lớn** | không đụng C1/C2, không đổi `unverified` |
| **I4** | Chốt 3 lỗ hổng (pin hành vi) | `has_mutable`, `check_store`, C2 = nợ có tên | không (chỉ pin/xoá code chết) | không đổi counter, không sửa C2 |
| **I5** | Std ↔ docs khớp | bảng 13 module ↔ trang; cập nhật 2 trang ownership | không | không viết module mới |
| **I6** | Phát hành 0.7.0 | bump `0.7.0`, `CHANGELOG.md`, README, tag | — | không đổi ngôn ngữ sau I3b |

**Thứ tự**: I0 → I1 → I1b → I1c → I2 → I3 → I3b → I4 → I5 → I6.
I1b chen vào ngay sau I1 vì nó sửa đúng đường mà I1 vừa thống nhất; nó độc lập với
I2/I3 nên có thể hoãn, nhưng **phải** xong trước I6. I1c đóng nốt các lỗ hổng mà
bốn review của I1b chỉ ra, nên đứng ngay sau I1b.
I2 **phải** trước I3b: không có số đo thì không biết wave migrate lớn cỡ nào.
I3 **phải** trước I3b: tước B1/B2 khỏi `unsafe` chỉ an toàn khi đã có chỗ để migrate sang.

---

## 5. Chi tiết từng bước

### I0 — Đóng dấu 0.6 và chụp baseline

1. Đóng dấu dòng 0.6 (**của H10**): `buildinfo.vyn:19` và `build.ps1:52` → `0.6.0`,
   kèm comment `build.ps1:23`/`:40` và ví dụ ở `bootstrap/README.md:46`; tag `0.6.0`
   (chỉ khi user đồng ý).
2. `build.ps1 -SelfLink -Golden` → ghi số check, số fixture, SHA self-link, stage1 == stage2.
3. `check_repro.ps1` → ghi kết quả.
4. Tạo `selfhost/I_NOTES.md` (format `H10_NOTES.md`): mỗi mục có số + `file:dòng`.

**Gate**: 4 số khớp §3. **Không làm**: không sửa code, không sửa golden.

### I1 — Hợp đồng ngôn ngữ 0.7

**Một nguồn sự thật**: [spec/dropped.md](file:///d:/project/Vyn/ivyc/spec/dropped.md) giữ **danh sách drop**
(nâng *Draft* → *Accepted*, mỗi mục có lý do + thay thế + fixture). `spec/vyn07.md`
**chỉ link** sang, không chép lại nội dung — tránh hai nguồn lệch nhau.

| Cấu trúc | Site | Quyết định | Ghi chú |
|---|---|---|---|
| `static_assert` | `parser.vyn:3617`, `hir_builder.vyn:5317` | **implement** | kiểm tra biểu thức hằng ở HIR; không đụng MIR/codegen |
| trừ con trỏ | `hir_builder.vyn:6970`, `emitter.vyn:3001` | **implement** | năng lực **A**: chỉ trong `unsafe`, kết quả theo phần tử |
| `union` | `parser.vyn:3439`, `:3382` | **drop** | struct có tag + `switch`; mở lại sau 1.0 nếu cần ABI |
| `constinit` | `parser.vyn:3445`, `:3390` | **drop** | `const` + khởi tạo bằng hằng |
| `try`/`catch`/`throw` | `parser.vyn:3560`, `:3407` | **drop** | `expected<T,E>` (`std/expected.vyn`), `optional<T>` |
| `goto` / label | `parser.vyn:3552`, `:3415` | **drop** | tách vòng lặp thành hàm; `break`/`continue`/`return` đã đủ |
| `final` | `parser.vyn:4577` | **drop** | chưa từng tồn tại trong ngôn ngữ ⇒ không có gì để đo; không có devirtualize tường minh ở 0.7 |
| `using namespace` | `parser.vyn:4703` | **drop** | `import` tường minh; `using X = ...` vẫn giữ |

`final` và `constinit` **không** còn dòng *đo trước khi quyết*: chúng bị parser từ chối,
nên "đo" là vô nghĩa — chỉ có drop hoặc implement, và cả hai đã chốt ở trên.

Cách làm: dòng *drop* → viết lại câu báo lỗi cho đúng spec (tên tính năng + thay thế)
+ fixture chẩn đoán pin câu đó + một mục trong `dropped.md`. Dòng *implement* → fixture
dương (chạy đúng) + fixture âm (giá trị không phải hằng → lỗi sạch, đúng dòng/cột).

**Ngoài bảng 10 site**: hai cấu trúc bị parser từ chối bằng lỗi chung chứ không có thông điệp
`not supported` — **lambda/closure** và **function pointer** (đo bằng `--hir`: `auto f = []...`
và `int32 (*fp)(int32)` đều dừng ở parse). Cả hai **không phải bị loại**: self-host không cần
nên bị bỏ qua, chưa ai thiết kế. Chúng ghi ở [spec/deferred.md](file:///d:/project/Vyn/ivyc/spec/deferred.md),
tài liệu là *chờ thiết kế*, và quyết định implement thuộc 7.x (§8) — không thêm vào bảng 8 cấu trúc.

**Gate**: mọi site `not supported` còn lại — 11 site cho 6 cấu trúc drop (10 trong
`parser.vyn`: `union`/`constinit` mỗi cấu trúc hai chỗ khai báo + biểu thức, exceptions
và goto mỗi cấu trúc hai chỗ câu lệnh + biểu thức, `final`, `using namespace`; 1 ở
`hir_builder.vyn:6970` cho `p + q`) — đều có dòng trong bảng **và** fixture; hai dòng
*implement* có fixture dương + âm (`static_assert`, `p - q`); `dropped.md` là nguồn duy
nhất; không còn câu nào chứa `yet`.
**Không làm**: không implement cả 8; không đổi cú pháp đang chạy (vì vậy `T a(x)` vẫn
chỉ là mục *chưa thi hành* của `dropped.md` §3).

**Trạng thái (2026-12-01)**: xong — số đo và golden ở [selfhost/I_NOTES.md](file:///d:/project/Vyn/ivyc/selfhost/I_NOTES.md) §I1.

### I1b — Bốn lỗi layout lộ ra khi làm I1

I1 chốt "kích thước struct là layout emitter in ra". Đo lại chính đường đó thì lộ bốn lỗi
**có trước I1** — cùng một số đo trên stage1 của `46979ec` (trước I1) và của `185a495`,
nên không phải regression, nhưng cả bốn nằm đúng trên đường vừa thống nhất (kích thước,
`new`, `sizeof`, `p - q`) và phải đóng trước `I6`.

| # | Lỗi | Mức | Đo được | Gốc | Cách sửa |
|---|---|---|---|---|---|
| 1 | `new T(args)` ghi tham số đầu vào **slot vptr**, object trên heap không có vtable | **BLOCKER** | `new P(5); p->f()` → `-1073741819`; IR: `getelementptr %struct.P, ..., i32 0, i32 0` rồi `store i32 5` | `lower_new` (`emitter.vyn:4337-4360`) lặp index theo `MStruct.fields`, vốn **không có** vptr, còn kiểu in ra thì có; `init_vptr` chỉ chạy ở nhánh `alloca` | cộng 1 vào index khi `sd.is_poly` + `store ptr @_ZTV...` sau `zeroinitializer` |
| 2 | field **by-value tự tham chiếu** làm compiler tràn stack | MAJOR | `struct S { S s; int32 x; }; new S()` → compile `-1073741571` (`0xC00000FD`), IR dở dang `{ %struct.S, i32 }` | `sizeof_type` → `struct_size` (`emitter.vyn:1419`) ↔ `sizeof_align`/`struct_align` (`:1370`/`:1389`) đệ quy không guard, không visited set; HIR thoát được vì đọc mảng đã tính sẵn | chặn ở front end (kiểu chứa chính nó by-value), như C++ — gọn hơn guard trong emitter |
| 3 | `sizeof()` fold vẫn tính **base subobject** | MAJOR | `sizeof(PolyD)` = 32, trong khi `%struct.PolyD` = `{ ptr, i32, i32 }` = 16 | `layout_struct` (`hir_builder.vyn:1550`) cộng dồn base + vptr từng tầng, ngược với kiểu đã flatten | dùng danh sách field đã flatten, cùng nguồn với `%struct` |
| 4 | `max_align_t` in `i8` nhưng sized 8 | MINOR | `struct S { max_align_t m; int8 b; }` → `(&s + 1) - &s` = 0: GEP stride 2, `sdiv i64 ..., 16` | `llvm_type` (`emitter.vyn:1288`) hard-code `i8`, `sizeof_type`/`sizeof_align` coi là 8 | in kiểu thật và cho `sizeof` khớp kiểu đó |

Thứ tự nên làm: **1 → 3 → 4 → 2**. #1 là crash runtime duy nhất trong bốn; #3 là chỗ
duy nhất còn `sizeof` ≠ layout in ra, nên sửa cùng lúc với #4 (cùng một nguồn kích thước);
#2 chỉ là chẩn đoán, không ảnh hưởng layout hợp lệ.

**Gate**: mỗi lỗi một fixture riêng (`codegen/256`…`258`) — #1, #3, #4 là fixture dương
(chạy đúng), #2 là fixture âm (lỗi sạch, đúng dòng/cột); `build.ps1 -SelfLink -Golden` xanh,
mỗi fixture `codegen/` liên kết thêm 13 record và 14 check. #3 bless lại các fixture có
`static_assert(sizeof(...))` trên struct kế thừa; #4 bless lại record của fixture duy nhất
nhắc `max_align_t` và `std-vym` nếu kiểu đổi.
**Không làm**: không mở lại `MStruct.bnames` (base không phải subobject của kiểu in ra —
I1 round 4 đã chốt); không đổi layout của struct **không** kế thừa; không đụng `unsafe`/borrow
(I3b).

**Trạng thái (2026-12-01): xong** — bốn lỗi đã đóng, số đo và golden ở
[selfhost/I_NOTES.md](file:///d:/project/Vyn/ivyc/selfhost/I_NOTES.md) §I1 (round 6); mục
*Caveats* của PR #2 đã gỡ bốn mục này. Fixture: `codegen/256_new_poly_args.vyn`,
`257_sizeof_layout.vyn`, `258_max_align_t.vyn`,
`hir/type/e_56_struct_contains_itself.vyn`; gate `13404` check / `1134` fixture,
`298` link. Chín fixture cũ bless lại `-Reason I1b` (tám fixture `new` + `15_sizeof_struct_virtual_base`).

### I1c — Năm lỗ hổng bốn review I1b chỉ ra

Bốn review độc lập — DeepSeek V4.1 Flash, GPT-6 Luna, Claude Haiku 5.5,
DeepAI Cyber (`reasoning_effort=medium`) — đều kết luận I1b *needs work*.
Ba lỗi được ≥2 model chỉ ra và đo lại được trên stage1 của `77ccb3b`; hai lỗi
còn lại chỉ đọc code. Không fixture I1b nào phủ chúng: round 6 chỉ đo
`layout_struct` và `new` không template.

| # | Lỗi | Đo được | Gốc | Cách sửa |
|---|---|---|---|---|
| 1 | `layout_spec` cộng nguyên base subobject | `sizeof(D<int32>)` = 32, stride = 16 | `layout_spec` (`hir_builder.vyn:9446`) tự lặp base + field riêng | dựng `flat_off_`/`flat_align_` rồi `add_flat_fields(gidx, 0)` như `layout_struct` |
| 2 | `cvis_` cấp `nstructs+1` nhưng index bằng `nstructs+k` | spec thứ hai ghi quá khối (đọc code) | `find_struct` trả `n+k` (`:2087`); `walk_by_value` ghi `cvis_[fi]` | cấp `nstructs + ntoks + 17`, zero cùng dải (`:446`) |
| 3 | Init-list ghi phần tử 0 vào slot vptr | `P p = {5}`: `p.id()+p.x` = 7, `x` mất | `lower_init_list_into` (`emitter.vyn:4415`) không `init_vptr`, GEP index 0 | gọi `init_vptr` sau `zeroinitializer`, cộng `slot_base` khi `is_poly` |
| 4 | `new Box<int32>(7)` giữ kiểu chưa resolve | type error `Box<int32_t>*` ← `Box*` | `build_new` (`hir_builder.vyn:7569`) copy `a.type` | `resolve_alias` + `resolve_template_struct_type` trước khi tăng `ptr_depth` |
| 5 | Cạnh base trỏ lại struct trên đường đi; depth>64 cắt im lặng | đọc code: `st != 0` return (`:1646`); `:1599` | như cột gốc | `st == 1` → `err_struct_contains_itself`; depth>64 → `err_struct_nests_too_deep` (`:1043`) |

**Không làm**: không đổi `max_align_t` (đã ghi ABI MSVC 8/8 vào `spec/vyn07.md`
§3), không sửa `sizeof(A[N])` — lỗi cũ, tách khỏi phạm vi I1c; không đổi layout
struct không template.

**Gate**: bốn fixture mới — `codegen/259_new_template_args.vyn`,
`260_sizeof_spec_layout.vyn`, `261_init_list_poly.vyn`,
`hir/type/e_57_cycle_via_spec.vyn`; cuối cùng `13457` check / `1138` fixture /
`301` link, stage1/2/self-link `F0EF4FF5…669F`.

### I2 — Đo trước khi sửa

Theo [spec/ownership.md](file:///d:/project/Vyn/ivyc/spec/ownership.md) §8 mục *0.7.0 — I2*.

1. `--audit-unsafe`: mỗi dòng 4 cột `file:dòng | nhóm (một hoặc nhiều trong A/B1/B2/C1/C2) |
   entry point | ghi chú`, gộp theo site — một site có thể mang nhiều nhóm. Entry point hôm nay
   là `main` (flag chỉ có trên CLI của `main.vyn`; `cgdrive`/`mirdrive` chưa arm), **không** phải
   caller nội bộ. Chạy hàng loạt bằng `selfhost/audit_unsafe.ps1`. Đây là bản đồ wave migrate
   cho I3b.
2. `--audit-mir-after-hir-error`: dưới flag, `main.vyn` không dừng khi HIR lỗi mà vẫn chạy
   `mb_` trên unit đã bị từ chối (`mirdrive.vyn:133` giữ nguyên `if (hd == 0)`; driver đó không
   nằm trong build.ps1 nên đo qua `main`), đếm số lần C1 chạm trên toàn 1116 fixture. Mọi hit
   **bắt buộc** nằm trên unit HIR đã từ chối (tautology): dùng làm control, không dùng để kết luận
   về unit HIR chấp nhận. Kết luận C1 dựa trên probe `for` increment trong §7.4/I_NOTES.
3. Fixture pin C2: `codegen/26_array_unsafe.vyn` đã có record `llvm` trong golden (index trong
   `unsafe` → IR **không** có `icmp`/`__vyn_panic`); bản sao bỏ `unsafe` cho ra check. Không
   thêm fixture mới, chỉ ghi lại phép đo.

**Gate**: 3 số trong `I_NOTES.md`; `build.ps1 -SelfLink -Golden` xanh khi flag tắt.
**Không làm**: không sửa guard, không đổi ngôn ngữ.

### I3 — `unverified { }`

1. **Lexer/parser**: `unverified` là keyword, chỉ dạng block. `unverified fn` → lỗi sạch,
   gợi ý 7.1 (`I7`).
2. **HIR**: block là **stmt kind mới**, không thêm field vào `HStmt` (stride 136,
   `hir_builder.vyn:383`). Không cấp năng lực A: bên trong vẫn `require_unsafe` như thường.
3. **MIR — đây là chỗ dễ code nhầm nhất.** Suppression nằm ở **đúng 4 site B1** (mỗi site gọi
   `diag()` tại chỗ), cộng **1 hook B2** không in gì; không sửa `diag()` dùng chung (sửa `diag()`
   là tắt sạch mọi diagnostic MIR, vi phạm danh sách đóng 4 mục):

   | Site | Hàm | Kiểu trả về | Sửa gì |
   |---|---|---|---|
   | `1273` | `check_borrow` (`1272`) | `bool` | nhánh reject: không in, `return false`, **không** tăng `shared_count`, **không** set `has_mutable` |
   | `1369` | `check_assign_borrow` (`1368`) | `void` | nhánh reject: không in, không đổi state, `return` |
   | `1643` | `check_return` (`1631`) | `void` | như trên |
   | `1755` | `check_ref_binding` (`1754`) | `void` | như trên |
   | `1431` | `register_borrower` (`1429`) | state | bỏ early-return; **không có `diag()` để suppress** — `unverified` **vẫn đăng ký** (B2 chạy), khớp `--audit-unsafe`; đi cặp với `release_borrows_in_scope` để không âm, không rò |

   Dùng helper `in_unverified()` (đọc `unverified_depth_`) bọc **tại chỗ**; nhánh chấp nhận
   chạy y như cũ, kể cả đăng ký. **Không flip guard `unsafe_depth_` nào** trong I3.
4. **Fixture bắt buộc** (6): arena escape hợp lệ; cùng code không `unverified` → fail;
   escape bị reject nhưng suppress → biên dịch, không panic; accounting sau block không âm;
   `unverified { unsafe { } }` và `unsafe { unverified { } }`; use-after-move trong
   `unverified` **vẫn** lỗi — HIR chặn use thường, C1 chặn use ở increment `for`
   (`docs/Ownership/Unsafe_vs_Unverified.md` §3, probe `3:28`).
5. **Slot effect trên `AFn`**: nếu chưa có field trống, thêm 1 slot phải sửa **cả hai**
   literal 248 (`parser.vyn:372`, `:399`) trong cùng commit + chạy lại `selfedgeprobe`.
6. Cập nhật `spec/ownership.md` §7.2/§7.3 nếu câu chữ lệch với 5 site ở trên.

**Gate**: 6 fixture + golden `expected:I3`; cặp âm/dương chứng minh keyword đổi hành vi.
**Không làm**: không đổi codegen, không đổi `unsafe`, không đụng C1/C2, không provenance,
không lint, không `unverified fn`.

### I3b — Tước B1/B2 khỏi `unsafe` (breaking, mục lớn nhất)

Mục tiêu: sau I3b, `unsafe { }` = **A + C2**, hết. Nó không còn quyền tắt borrow/lifetime —
đó là việc của `unverified { }`. Đây là điều khoản §1.0 được dùng thật.

1. **Gỡ đúng 5 guard** trên `unsafe_depth_`: `1273`, `1369`, `1431`, `1643`, `1755`.
   **Giữ**: `2149`, `2411` (C1 — `unverified` chạy lại check move, xem §7.4; đây là chỗ
   migration **siết**, không nới) và `1852` (cờ `in_unsafe` cho C2).
   `1805` (`check_store`) thuộc I4 — không xoá ở đây.
2. **Đo wave**: dùng số từ I2 + `--audit-unsafe`. Đếm tĩnh: corpus 101 file / 104 khối
   `unsafe`; `selfhost` (không corpus) 30 file / 1646 khối; `std` 7 file / 61 khối — vậy
   **37 file compiler / 1707 khối** phải migrate, corpus chỉ re-bless. Bảng site của runner
   (`selfhost/I_NOTES.md`): 102 B1, 30 C2, 0 B2, 5617 A, 5737 site trên **42** file dựng được
   (44 trừ `std/alloc.vyn`, `std/start.vyn` không parse).
   Mỗi chỗ selfhost/std vỡ sau khi gỡ guard là một site phải migrate sang `unverified { }`
   (hoặc `unsafe { unverified { } }` nếu cần cả hai năng lực).
3. **Migrate theo thư mục**, mỗi thư mục một commit (`hir/`, `mir/`, `codegen/`, `app/`,
   `parsing/`, `std/`), mỗi commit chạy `build.ps1 -SelfLink` để stage1 == stage2.
4. **Re-bless golden** `expected:I3b` cho các fixture đổi hành vi; ghi `CHANGELOG.md`
   mục *breaking*: `unsafe` không còn tắt B1/B2 → dùng `unverified { }`.
5. Cập nhật bảng năng lực `spec/ownership.md` §7.1: hàng `unsafe` của B1/B2 thành *không*;
   cập nhật `docs/Ownership/Unsafe_vs_Unverified.md` §3/§5/§6.

**Gate**: stage1 == stage2; `check_golden.ps1` xanh với golden mới; `--audit-unsafe`
báo **0** site còn tắt B1/B2 qua `unsafe`; selfhost + std biên dịch sạch.
**Không làm**: không đụng C1/C2/A; không đổi `unverified`; không nới lỏng kiểm tra nào khác.

**Rủi ro**: đây là mục có thể phình to nhất. Nếu wave vượt dự toán, chia commit nhỏ hơn —
**không** đẩy sang bản sau (để muộn thì breaking càng đau) và **không** âm thầm giữ lại guard nào.

### I4 — Chốt ba lỗ hổng (pin hành vi, không sửa)

0.7.0 **pin** hành vi hiện tại; sửa ở `I9`/`I10` (§8). Mỗi mục: fixture + một dòng spec.

1. **`has_mutable` là boolean** (`1256-1284`, release `1432-1445`): không mô hình hoá hai
   mutable borrow lồng nhau. 0.7: ghi thành **giới hạn có tên** trong `spec/ownership.md`
   + fixture pin hành vi. **Không** đổi thành counter (đổi sẽ đổi semantics trên toàn 1114
   fixture và có thể đụng `BorrowState`) — counter là **I9** (§8).
2. **`check_store` chết** (`1805`, comment `1797-1803`): xoá cùng guard, ghi lý do
   (*dead by construction*) vào `I_NOTES.md`. Không làm nó "tới được" trong 0.7.
3. **C2 thành nợ có tên**: `spec/ownership.md` §7.5 + fixture từ I2; ghi rõ *sửa ở `I10`* (§8).

**Gate**: 2 fixture mới (nested mutable, C2) + 1 dòng spec cho mỗi mục.
**Không làm**: không đổi counter, không sửa `emitter.vyn:953`, không thêm kiểm tra mới.

### I5 — Std ↔ tài liệu khớp

`std/` 13 module: `alloc`, `expected`, `hash_map`, `hash_set`, `io`, `math`, `optional`,
`slice`, `start`, `string`, `unique_ptr`, `vector`, `rt` — `docs/Standard_Modules/` 9 trang.

1. Bảng 13 ↔ 9; `alloc`, `start`, `rt` quyết định *API người dùng* (thêm trang) hay
   *nội bộ runtime* (ghi rõ trong `std/README` nếu có, hoặc đầu file).
2. [docs/Ownership/Unsafe_and_Casts.md](file:///d:/project/Vyn/ivyc/docs/Ownership/Unsafe_and_Casts.md) trỏ sang
   `Unsafe_vs_Unverified.md` (một câu + link).
3. `Unsafe_vs_Unverified.md`: §4 (provenance) đánh dấu **sau 0.7.0 (`I8`)**, §9 tách hàng 0.7
   (blocks + `unsafe` mất B1/B2) và 7.x (note + `unverified fn`); trạng thái → *shipped*
   sau I3b, kèm số fixture.

**Gate**: không module nào vừa không có trang vừa không có ghi chú nội bộ; hai trang
ownership link hai chiều; không trang nào còn hứa provenance trong 0.7.
**Không làm**: không viết module mới, không đổi API std.

### I6 — Phát hành 0.7.0

1. `buildinfo.vyn:19` → `0.7.0`, `build.ps1:52` → `0.7.0`, comment `:23`/`:40`,
   ví dụ ở `bootstrap/README.md:46`.
2. `CHANGELOG.md` mục `0.7.0`: mọi breaking (I1 drops, I1b `sizeof` của struct kế thừa
   và `new` trên struct đa hình, I3b) theo dạng *cũ → mới*, kèm
   hướng migrate; mọi tính năng mới (`static_assert`, trừ con trỏ trong `unsafe`,
   `unverified { }`).
3. README + `docs/` index: bỏ mọi câu *chưa có*; ghi rõ lộ trình 7.x (§8).
4. Chạy 7 cổng §6; tag `0.7.0` (khi user yêu cầu).

**Gate**: 7/7 cổng xanh, `I_NOTES.md` đủ 9 mục (I0, I1, I1b, I2, I3, I3b, I4, I5, I6).
**Không làm**: không đổi ngôn ngữ sau I3b; không nhét việc của `I7`+ vào 0.7.0.

---

## 6. Cổng kiểm chứng

| # | Cổng | Lệnh | Điều kiện xanh |
|---|---|---|---|
| G1 | Self-link | `powershell -File selfhost/build.ps1 -SelfLink -Golden` | stage1 == stage2, 1114 fixture × 10 mode, 0 failure |
| G2 | Tái lập | `powershell -File selfhost/check_repro.ps1` | `.obj`/`.vym`/`.exe` byte-identical giữa hai cây |
| G3 | CI dogfood | CI trên `main` | xanh trên checkout **không** có `src/` |
| G4 | Layout | `grep -n '__vyn_alloc(.* \* [0-9]' selfhost` | mọi thay đổi stride nằm trong commit có nêu lý do |
| G5 | Dẫn chứng | review tay | mọi khẳng định có `file:dòng`; ghi rõ *guard* hay *khai báo hàm* |
| G6 | Fixture âm | `check_golden.ps1` | mỗi tính năng mới có ≥ 1 fixture phải **fail** |
| G7 | Breaking | `CHANGELOG.md` + review | mỗi thay đổi hành vi có mục changelog, diagnostic đúng chỗ, selfhost+std migrate sạch |

---

## 7. Quyết định cần user chốt

1. **I0** — đóng dấu `0.6.0` cho dòng H10 rồi tag luôn? H10 xong 2026-11-28 nhưng
   `buildinfo.vyn:19` / `build.ps1:52` vẫn `0.5.0`, nên 0.6 hiện chỉ là tên gọi.
2. **I3b** — chấp nhận đây là mục có thể phình to nhất (1707 khối `unsafe` trong 37 file
   là trần trên của wave migrate)? Không đổi scope, chỉ chia commit.

Các quyết định trước đây đã chốt và **không** hỏi lại: I1 policy (2 implement + 6 drop),
cắt provenance khỏi 0.7.0 (nay là `I8`), I4 pin hành vi thay vì đổi counter,
`unverified fn` ngoài 0.7.0 (nay là `I7`).

---

## 8. Dòng 7.x — lộ trình hoàn thiện ngôn ngữ

0.7.0 là **bản đầu của dòng 7.x**, không phải bản đóng ngôn ngữ. Mọi việc ngôn ngữ còn lại
vẫn nằm trong 7.x; **0.8 chỉ có thư viện** — không cú pháp, không thiết kế, không đổi ngữ
nghĩa ownership. Mỗi bản 7.x mở **đúng một gói** `I<n>` với cùng kỷ luật §1.0.

| Bản | Mã | Gói | Điều kiện vào |
|---|---|---|---|
| 0.7.0 | I0–I6 | đóng ba thứ ở §1.1 (kế hoạch này) | — |
| 0.7.1 | **I7** | `unverified fn` (effect ở chữ ký; slot `AFn` đã chừa từ I3) | có use case FFI/API public thật |
| 0.7.2 | **I8** | provenance side-table + note dataflow + `--warn-unverified-escape` | sau I7 (cần summary callee) |
| 0.7.3 | **I9** | `has_mutable` → counter, borrow lồng nhau đúng nghĩa | I3b đã ổn định ít nhất một bản |
| 0.7.4 | **I10** | C2: `unsafe` thôi tắt bounds check (hoặc định nghĩa lại bằng lời) | chốt ngữ nghĩa `unsafe` cho array |
| 0.7.n | **I<n>** | lambda/closure + function pointer — **chờ thiết kế**, không phải bị loại (self-host không cần; câu hỏi mở ở [spec/deferred.md](file:///d:/project/Vyn/ivyc/spec/deferred.md)) | thiết kế xong mới mở gói |
| 0.7.n | **I<n>** | mọi thứ ngôn ngữ phát sinh trong lúc làm | ghi vào bảng này, **không** nhét vào bản đang chạy |

Luật của dòng 7.x:

1. 7.x chỉ nhận **ngôn ngữ, ngữ nghĩa, chẩn đoán, tài liệu ngôn ngữ**. Việc thư viện → 0.8.
2. Nếu một việc buộc phải đổi cú pháp/ngữ nghĩa thì nó **thuộc 7.x**, không được đẩy sang 0.8.
3. Mỗi bản 7.x tự đóng: bump `buildinfo.vyn:19` + `build.ps1:52`, mục `CHANGELOG.md`, tag.
4. Số `I` chạy liên tục qua các bản — không đánh lại từ `I0`.
5. Một gói chỉ mở khi bản trước đã xanh đủ cổng §6; không làm song song hai gói ngôn ngữ.

**Điều kiện đóng 7.x (mở 0.8)**: §1.1 đủ ba mục, bảng trên hết dòng `chờ`, và không còn
cấu trúc nào bị từ chối bằng `not supported in the Vyn subset` mà chưa có quyết định.

Việc nhỏ, biết trước là không đáng một bản riêng (`union` mở lại như năng lực A nếu cần ABI;
`check_store` reachability nếu I4 chọn giữ) ghi ở đây, gộp vào bản 7.x gần nhất có liên quan —
không tạo bản chỉ để làm một dòng.

---

## 9. Liên kết

- [OLD_PLAN2.md](file:///d:/project/Vyn/ivyc/OLD_PLAN2.md) — 0.5 (`H0`–`H9`) + 0.6 (H10)
- [spec/vyn05.md](file:///d:/project/Vyn/ivyc/spec/vyn05.md) — spec 0.5, gốc của `vyn07.md`
- [spec/ownership.md](file:///d:/project/Vyn/ivyc/spec/ownership.md) — §7/§8 thiết kế `unsafe`/`unverified`
- [spec/dropped.md](file:///d:/project/Vyn/ivyc/spec/dropped.md) — **nguồn duy nhất** danh sách drop
- [spec/deferred.md](file:///d:/project/Vyn/ivyc/spec/deferred.md) — tính năng **chờ thiết kế** (không phải bị loại)
- [docs/Ownership/Unsafe_vs_Unverified.md](file:///d:/project/Vyn/ivyc/docs/Ownership/Unsafe_vs_Unverified.md)
- [selfhost/app/H10_NOTES.md](file:///d:/project/Vyn/ivyc/selfhost/app/H10_NOTES.md) — format cho `I_NOTES.md`

