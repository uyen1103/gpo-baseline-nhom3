# GPO Baseline - Nhóm 3

Kho lưu trữ tài liệu, script, bản sao lưu GPO, báo cáo và minh chứng cho dự án triển khai Group Policy baseline.

## Nhóm và phân công

| Thành viên | Vai trò chính |
|---|---|
| Châu Hoàng Phúc | Kiến trúc, DC01, tích hợp VM, firewall GPO, sự cố và rollback, demo |
| Nguyễn Thảo Uyên | Script OU/user/nhóm, GPO tài khoản/audit/endpoint, backup GPO, rollback |
| Đoàn Lê Hồng Yến | Thiết kế GPO, test matrix, minh chứng E-series, timeline sự cố, runbook |

Môi trường: domain `g03.lab`, mạng LAB-DOM3 (172.16.3.0/24), VM chạy trên VMware Workstation (DC01, SRV01, CLI01, CLI02). Việc cụ thể và hạn xem trong Google Sheet Backlog của nhóm.

## Cấu trúc

Bố cục theo mục "Cấu trúc hồ sơ nộp bài" của Case Study, bổ sung các thư mục riêng cho đề tài GPO.

- `Baseline/` - Trạng thái trước và sau (`Baseline_1.txt`, `Baseline_2.txt`).
- `Transcript/` - Transcript PowerShell.
- `MinhChung/` - Minh chứng, mỗi mã một thư mục (`E01/`, `E03/`, ...).
- `Script/` - Script tạo OU/user, tạo GPO, sao lưu/khôi phục, xuất báo cáo.
- `GPO_Backup/` - Bản sao lưu GPO theo phiên bản (`v1/`, `v2/`).
- `KiemThu/` - Test matrix và kết quả kiểm thử.
- `Demo/` - Tài liệu phục vụ demo.

Biên bản sự cố đặt ở gốc repo, tên `BienBanSuCo_INC-G03-01`.

## Nguyên tắc sử dụng

- Ghi phiên bản, thời điểm và người thực hiện cho các thay đổi GPO.
- Kiểm tra script và bản sao lưu trên môi trường thử nghiệm trước khi áp dụng.
- Không lưu mật khẩu, khóa, thông tin xác thực hoặc dữ liệu cá nhân không cần thiết trong repository.
- Rà soát và loại bỏ thông tin nhạy cảm khỏi báo cáo, log và ảnh chụp trước khi đưa vào repository.
- Ghi rõ bước khôi phục và xác minh trong runbook trước khi triển khai thay đổi.

## Quy ước commit

- Mỗi commit một việc, thông điệp theo dạng `loại: nội dung ngắn (mã task)`, ví dụ `scripts: thêm Script/ou_user.ps1 (T07)`.
- Loại thường dùng: `docs`, `scripts`, `gpo-backup`, `reports`, `evidence`, `tests`, `logs`, `fix`.
- Trước khi commit: kiểm tra không có mật khẩu, khóa, token, tên tài khoản thật trong file và ảnh.
- Mỗi thay đổi GPO ghi một dòng vào nhật ký thay đổi (người đề xuất, người phê duyệt, thời điểm, kiểm tra, hoàn tác).
- Ảnh và log minh chứng đặt tên theo mã E, ví dụ `E07_gpo-account_gpresult_CLI01.png`.
- Không commit file máy ảo (`.vmdk`, `.vmx`, `.iso`, `.zip`).

## Bắt đầu

Bổ sung script, test matrix và minh chứng tương ứng. Các thư mục hiện có là khung dự án; chưa chứa cấu hình GPO hoặc script triển khai.
