| Đo | Trước khi sửa | Sau khi sửa |
|---|---|---|
| Bề rộng `main` | 960 px | 351 px |
| Bề rộng khung đặt lịch tính đến viền | 1012 px | 351 px |
| Mép phải khung đặt lịch (lề trái của nó cộng bề rộng tính đến viền) so với mép màn hình 390 px | 1012 px (vượt quá mép phải màn hình 622 px) | 370.5 px (nằm trong màn hình, cách mép phải 19.5 px) |
| Có phải kéo ngang mới đọc hết trang | Có | Không |
| `font-size` của `h1` ở cỡ Trung bình / cỡ Lớn | 30 px / 30 px | 30 px / 37.5 px |

1. **Vì sao khung đặt lịch rộng 100% mà vẫn tràn?**
   Do mặc định CSS dùng `box-sizing: content-box`, nên `width: 100%` của `.booking-box` chỉ tính phần nội dung bên trong (bằng bề rộng của `main`). Phần đệm `padding: 24px` (trái + phải = 48 px) và viền `border: 2px` (trái + phải = 4 px) được cộng thêm ra ngoài, làm tổng bề rộng tính đến viền là `100% + 52 px`, bị tràn ra khỏi `main` (trước khi sửa là `960 + 52 = 1012 px`, và kể cả khi `main` còn `351 px` thì nếu thiếu `border-box` vẫn thành `403 px > 390 px`). Khi thêm `* { box-sizing: border-box; }`, `width: 100%` đã bao gồm cả đệm và viền nên khung vừa khít với `main`.

2. **Vì sao đệm, viền giữ `px` vẫn ổn khi chữ lớn theo cài đặt?**
   Vì đệm, lề và viền đóng vai trò tạo khoảng thở và đường khung trang trí cố định; giữ bằng `px` giúp khoảng cách không bị phình to theo cỡ chữ, nhường tối đa chiều rộng màn hình (điện thoại) cho phần chữ đang phóng lớn. Các hộp nội dung không bị khóa `height` nên vẫn tự giãn theo chiều dọc khi chữ to lên và xuống dòng nhiều hơn.