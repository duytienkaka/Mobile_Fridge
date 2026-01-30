# Fridge API Backend

Ứng dụng API backend cho ứng dụng quản lý tủ lạnh sử dụng ASP.NET Core.

## Cấu trúc dự án

- **Controllers/**: Chứa các API endpoints
- **Models/**: Định nghĩa cấu trúc dữ liệu
- **Services/**: Chứa logic nghiệp vụ
- **Interfaces/**: Định nghĩa các giao diện
- **DTOs/**: Data Transfer Objects cho API
- **Data/**: Database context và migrations

## Yêu cầu

- .NET 8.0 SDK trở lên
- Visual Studio 2022 hoặc VS Code

## Cài đặt

1. Mở terminal tại thư mục dự án
2. Khôi phục dependencies:
   ```
   dotnet restore
   ```

3. Chạy ứng dụng:
   ```
   dotnet run
   ```

Ứng dụng sẽ chạy tại `https://localhost:5001`

## API Endpoints

### Items
- `GET /api/items` - Lấy tất cả items
- `GET /api/items/{id}` - Lấy item theo ID
- `POST /api/items` - Tạo item mới
- `PUT /api/items/{id}` - Cập nhật item
- `DELETE /api/items/{id}` - Xóa item

## Swagger Documentation

Truy cập `https://localhost:5001/swagger` để xem API documentation
