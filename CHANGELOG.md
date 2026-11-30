# Changelog

Tất cả các thay đổi đáng chú ý của dự án này sẽ được ghi nhận tại đây.
Định dạng dựa trên [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [Unreleased]

### Added

- Thêm tính năng tự động phát hiện outliers bằng thuật toán IQR (#42).

## [1.2.0] - 2026-11-28

### Added

- Bổ sung module `AutoCleaner` hỗ trợ Pandas 2.0.

### Fixed

- Sửa lỗi memory leak khi xử lý tệp CSV lớn hơn 1 GB (#38).

### Security

- Cập nhật NumPy lên 1.26.4 để giảm rủi ro tràn bộ nhớ đệm.
