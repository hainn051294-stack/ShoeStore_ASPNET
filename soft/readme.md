# Phần mềm cần cài đặt

## Danh sách phần mềm để chạy dự án

| # | Phần mềm | Bắt buộc? | Link tải |
| --- | --- | --- | --- |
| 1 | .NET SDK 8.0 | Có | <https://dotnet.microsoft.com/download/dotnet/8.0> |
| 2 | Visual Studio 2022 Community (17.8+) — chọn workload **ASP.NET and web development** | Có (nếu chạy bằng VS) | <https://visualstudio.microsoft.com/downloads/> |
| 3 | SQL Server LocalDB | Có | Có sẵn khi cài Visual Studio 2022 (tùy chọn **SQL Server Express LocalDB** trong installer) |
| 4 | SQL Server Management Studio (SSMS) 2022 | Tùy chọn — chỉ cần khi chạy file SQL thủ công | <https://learn.microsoft.com/sql/ssms/download-sql-server-management-studio-ssms> |

## Cài đặt nhanh nhất (2 bước)

1. Cài **Visual Studio 2022 Community**, tích chọn workload **ASP.NET and web development** → LocalDB được cài kèm theo.
2. Cài thêm **.NET SDK 8.0** nếu VS bản cũ hơn 17.8 (kiểm tra: mở CMD gõ `dotnet --version`).

Xong cả 2 bước là mở `ShopBanGiay.sln` → F5 → chạy được ngay, không cần cài thêm gì khác.

## Ghi chú

- Máy đã cài Visual Studio 2022 đầy đủ thì **bỏ qua bước cài SSMS và SQL Server riêng**.
- Máy không có LocalDB (chỉ có SQL Server 2022 Express/Developer): chạy `Database\ShopBanGiay.sql` bằng SSMS rồi sửa connection string trong `appsettings.json` — xem chi tiết tại `setup/readme.md`.
