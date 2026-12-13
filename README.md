# GPO Baseline - Nhóm 3

Kho lưu trữ tài liệu, script, bản sao lưu GPO, báo cáo và minh chứng cho dự án triển khai Group Policy baseline.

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

## Bắt đầu

Điền tài liệu thiết kế và checklist trong `docs/`, sau đó bổ sung script, test matrix và minh chứng tương ứng. Các thư mục hiện có là khung dự án; chưa chứa cấu hình GPO hoặc script triển khai.
