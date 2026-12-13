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

- `docs/` - Đề cương, thiết kế, runbook, bàn giao và checklist nghiệm thu/không nghiệm thu.
- `scripts/` - Script tạo OU/user, tạo GPO, sao lưu/khôi phục, thu thập minh chứng và xuất báo cáo.
- `gpo-backup/` - Bản sao lưu GPO theo phiên bản (`v1/`, `v2/`).
- `reports/` - Báo cáo gpresult, RSoP và Get-GPOReport.
- `evidence/` - Minh chứng theo giai đoạn: setup, before, after và incident.
- `tests/` - Test matrix và kết quả kiểm thử.
- `logs/` - Change log, phiếu phê duyệt, Security log và biên bản sự cố.
- `demo/` - Tài liệu và tài nguyên phục vụ demo.

## Nguyên tắc sử dụng

- Ghi phiên bản, thời điểm và người thực hiện cho các thay đổi GPO.
- Kiểm tra script và bản sao lưu trên môi trường thử nghiệm trước khi áp dụng.
- Không lưu mật khẩu, khóa, thông tin xác thực hoặc dữ liệu cá nhân không cần thiết trong repository.
- Rà soát và loại bỏ thông tin nhạy cảm khỏi báo cáo, log và ảnh chụp trước khi đưa vào repository.
- Ghi rõ bước khôi phục và xác minh trong runbook trước khi triển khai thay đổi.

## Quy ước commit

- Mỗi commit một việc, thông điệp theo dạng `loại: nội dung ngắn (mã task)`, ví dụ `scripts: thêm ou_user.ps1 (T07)`.
- Loại thường dùng: `docs`, `scripts`, `gpo-backup`, `reports`, `evidence`, `tests`, `logs`, `fix`.
- Trước khi commit: kiểm tra không có mật khẩu, khóa, token, tên tài khoản thật trong file và ảnh.
- Mỗi thay đổi GPO ghi một dòng vào `logs/change_log.md` (người đề xuất, người phê duyệt, thời điểm, kiểm tra, hoàn tác).
- Ảnh và log minh chứng đặt tên theo mã E, ví dụ `E07_gpo-account_gpresult_CLI01.png`.
- Không commit file máy ảo (`.vmdk`, `.vmx`, `.iso`, `.zip`).

## Bắt đầu

Điền tài liệu thiết kế và checklist trong `docs/`, sau đó bổ sung script, test matrix và minh chứng tương ứng. Các thư mục hiện có là khung dự án; chưa chứa cấu hình GPO hoặc script triển khai.
