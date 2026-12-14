# Phân tích bài 4: lộ trình Ahamove

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| **Menu chính** | Lựa chọn `1`-`5` (`str`) | Chuyển sang chức năng tương ứng | Nhập ngoài `1`-`5`: `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.` |
| **1. Xem lộ trình** | Không nhập | `1. Kho Quận 1 -> 2. Chợ Bến Thành -> ...` | Lộ trình rỗng: `Lộ trình trống.` |
| **2. Chèn điểm dừng** | Vị trí `pos` từ `1` đến `n + 1` (`int`), tên điểm (`str`, 1-40 ký tự) | `Đã chèn vào vị trí <i> (dịch <k> điểm).` | Không phải số nguyên: `Lỗi: Vị trí phải là số nguyên`<br>Ngoài khoảng: `Lỗi: Vị trí phải từ 1 đến <n + 1>`<br>Tên rỗng hoặc quá dài: `Lỗi: Tên điểm dừng phải có từ 1 đến 40 ký tự` |
| **3. Xóa điểm dừng** | Vị trí `pos` từ `1` đến `n` (`int`) | `Đã xóa <tên> (dịch <k> điểm).` | Không phải số nguyên: `Lỗi: Vị trí phải là số nguyên`<br>Lộ trình rỗng hoặc ngoài khoảng: `Lỗi: Vị trí phải từ 1 đến <n>` |
| **4. Sắp lại lộ trình** | Menu phụ `1` hoặc `2` (`str`), nếu chọn `2` thì nhập thêm `k` từ `1` đến `n` (`int`) | `Đã đảo ngược (<số> lần đổi chỗ).`<br>`Đã xoay (<số> lần đổi chỗ).` | Menu phụ khác `1`, `2`: `Lựa chọn không hợp lệ.`<br>`k` sai: `Lỗi: Vị trí phải là số nguyên` hoặc `Lỗi: Vị trí phải từ 1 đến <n>` |
| **5. Thoát** | Không nhập | `Chúc tài xế giao hàng thuận lợi!` rồi thoát | Không có |

## 2. Luồng chương trình

```text
BẮT ĐẦU
  route = make_route()            # 5 điểm mẫu
  LẶP VÔ HẠN:
    In menu 1-5
    Đọc choice
    NẾU choice == "1": In lộ trình
    NẾU choice == "2":
      Đọc pos, tên điểm
      THỬ: k = insert_stop(route, pos, tên); In "Đã chèn ... (dịch k điểm)."
      BẮT LỖI: In "Lỗi: ..."
    NẾU choice == "3":
      Đọc pos
      THỬ: (tên, k) = remove_stop(route, pos); In "Đã xóa ... (dịch k điểm)."
      BẮT LỖI: In "Lỗi: ..."
    NẾU choice == "4":
      In menu phụ 1-2, đọc sub
      NẾU sub == "1": k = reverse_route(route); In "Đã đảo ngược (k lần đổi chỗ)."
      NẾU sub == "2":
        Đọc k; THỬ: swaps = rotate_route(route, k); In "Đã xoay (swaps lần đổi chỗ)."
      NGƯỢC LẠI: In "Lựa chọn không hợp lệ."
    NẾU choice == "5": In lời chúc; THOÁT
    NGƯỢC LẠI: In "Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5."
KẾT THÚC
```

## 3. Số điểm phải dịch

Với lộ trình có `n` điểm, vị trí `p` tính từ 1:

| Thao tác | Vị trí 1 | Giữa (vị trí `p`) | Cuối | Big-O |
|---|---|---|---|---|
| **Chèn** | `n` điểm | `n - p + 1` điểm | `0` điểm (vị trí `n + 1`) | `O(n)` |
| **Xóa** | `n - 1` điểm | `n - p` điểm | `0` điểm (vị trí `n`) | `O(n)` |

- Chèn: thêm 1 ô ở cuối trước rồi dời dần từ cuối lên để không bị đè mất dữ liệu
- Xóa: dời các phần tử sau lên trước rồi bỏ ô cuối bằng `pop()` cho khỏi bị sót hay dư
- Xui nhất là chèn hoặc xóa ngay đầu lộ trình vì phải dịch gần hết `n` điểm

## 4. Xoay mảng bằng 3 lần đảo

Ví dụ chạy `rotate_route(route, k = 3)` trên 5 điểm mẫu:

| Bước | Lộ trình sau bước |
|---|---|
| Ban đầu | `Kho Quận 1, Chợ Bến Thành, Nhà thờ Đức Bà, Landmark 81, Thảo Điền` |
| Đảo đoạn đầu (2 phần tử) | `Chợ Bến Thành, Kho Quận 1, Nhà thờ Đức Bà, Landmark 81, Thảo Điền` |
| Đảo đoạn sau (3 phần tử) | `Chợ Bến Thành, Kho Quận 1, Thảo Điền, Landmark 81, Nhà thờ Đức Bà` |
| Đảo cả list | `Nhà thờ Đức Bà, Landmark 81, Thảo Điền, Kho Quận 1, Chợ Bến Thành` |

Coi `A` là `k - 1` điểm đầu, `B` là phần còn lại thì 3 lần đảo chạy kiểu này:

```text
A · B  →  A^R · B  →  A^R · B^R  →  (A^R · B^R)^R = B · A
```

Làm vậy thì đoạn `B` nhảy lên đầu còn `A` xuống cuối, thứ tự bên trong mỗi đoạn vẫn giữ nguyên

Số lần đổi chỗ tính ra là:

```text
floor((k - 1) / 2) + floor((n - k + 1) / 2) + floor(n / 2) ≈ n
```

Thử với `n = 5, k = 3` thì ra `1 + 1 + 2 = 4` lần, còn với `n = 200.000, k = 100.001` là `50.000 + 50.000 + 100.000 = 200.000` lần nên độ phức tạp vẫn là `O(n)`

Còn bộ nhớ phụ thì 3 lần đảo chỉ xài vài biến chỉ số với biến tạm để tráo chỗ nên tốn `O(1)`, đỡ hơn cách cắt lát `route[k-1:] + route[:k-1]` vì cách đó tạo list mới tốn tới `O(n)` bộ nhớ
