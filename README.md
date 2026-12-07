# Remove App & Path — Gỡ App và Xóa Đường Dẫn Bằng PowerShell

Script PowerShell gọn nhẹ cho phép nhập **tên app** (hoặc từ khóa) để gỡ gói ứng dụng và nhập **đường dẫn file/thư mục** để xóa trực tiếp.

---

## Cách Chạy Nhanh Bằng `irm | iex`

Mở **Windows PowerShell** hoặc **Terminal** (khuyên dùng quyền **Administrator** khi gỡ app hệ thống hoặc xóa thư mục được bảo vệ) và chạy:

```powershell
irm "https://raw.githubusercontent.com/anhduytan2000-netizen/delete-untratime/main/code" | iex
```
# Danh sách vùng cấm tuyệt đối không cho phép xóa
$VungCam = @("C:\Windows", "C:\Program Files", "C:\Program Files (x86)", "C:\ProgramData", "C:\Users\Default", "C:\System Volume Information")

foreach ($cam in $VungCam) {
    if ($DuongDanNhapVao -like "$cam*") {
        Write-Host "[CẢNH BÁO] Từ chối xóa! Đây là thư mục hệ thống hoặc phần mềm gốc." -ForegroundColor Red
        return
    }
}
