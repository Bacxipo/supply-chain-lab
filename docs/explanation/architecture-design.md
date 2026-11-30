# Kien truc va lua chon thuat toan

## Vi sao tach AutoCleaner?

`AutoCleaner` gom cac buoc xu ly co the mo rong: nhan dien gia tri khuyet, dien hoac loai bo gia tri va chuan hoa kieu du lieu. Tach mot API cao hon giup nguoi dung khong can quan ly tung buoc.

## Async I/O va Multiprocessing

Neu I/O la diem nghen, Async I/O co the xu ly nhieu yeu cau ma khong tao thread hoac process. No giu may chu goc nhe hon va phu hop voi cac request da dang thoi gian cho.

Multiprocessing phu hop hon khi thuat toan chiem CPU va du lieu duoc chia thanh cac phan doc lap. Nhung no co chi phi khi serialize du lieu, khoi tao process va dong bo Shared Memory.

Lua chon hien tai uu tien Async I/O cho pipeline I/O-bound va dung Multiprocessing neu profiling xac nhan CPU-bound.
