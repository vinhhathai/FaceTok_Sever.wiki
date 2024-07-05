## API Tạo mới example

### Bảng sử dụng

| Tên bảng    | Create | Read | Update | Delete | Ghi chú |
|--------------|--------|------|--------|--------|---------|
| table_name   | 〇     | 〇   |        |        |         |
| table_name2  |        | 〇   |        |        |         |

### Dịch vụ sử dụng

| Tên      | Kiểu         | URL/ENV                        | Ghi chú          |
|----------|--------------|--------------------------------|------------------|
| AWS S3    | Cloud Storage| Bucket: <br>- LOCAL: dev-book-manager | File hình ảnh   |

### Request

** URL
- LOCAL: [[/example:http://localhost:3100/example]]

** Header
| Content-Type    | application/json   |
| Authorization   | Bearer <User Token>|

** URL Parameters

| Parameters | Kiểu   | Bắt buộc | Ghi chú         |
|------------|--------|----------|-----------------|
| page       | number |          | default: 1      |
| limit      | number |          | default: 10     |
| keyword    | string |          | default: null   |

** Body

| Parameters | Kiểu   | Bắt buộc | Ghi chú         |
|------------|--------|----------|-----------------|
| code       | string | 〇        | 3 ký tự, chữ và số  |
| email      | string | 〇        |                 |
| name       | string | 〇        |                 |

** Example
```json
{
    "code": "EX001",
    "email": "test@example.com",
    "name": "Example 001"
}
```

### Response thành công
** Header
| HTTP status code| Ghi chú   | 
|------------|--------|
| 200       | string | 

** Body

| JSON Key| Kiểu   | Bảng lấy dữ liệu | Ghi chú         |
|------------|--------|----------|-----------------|
| result       | boolean |        |   |


** Example
```json
{
    "result": true
}
```

## Response lỗi

### Header
| HTTP Status Code | Error Code               | Ghi chú |
|------------------|--------------------------|---------|
| 400              |                          | Giá trị đầu vào không hợp lệ (default theo library Nestjs) |
| 400              | ERR_EXAMPLE_CODE_HAS_EXISTS  | Mã example đã tồn tại |
| 400              | ERR_EXAMPLE_EMAIL_HAS_EXISTS | Email example đã tồn tại |
| 500              | ERR_STORE_EXAMPLE_FAILED     | Thêm mới example thất bại (Lỗi không xác định)|

### Body
| JSON Key | Kiểu | Bảng lấy dữ liệu | Ghi chú |
|----------|------|------------------|---------|
| status   | number |                  |         |
| timestamp | timestamp |             |         |
| method   | string  |                  |         |
| message  | string hoặc object |      |         |

### Example

#### Trường hợp lỗi giá trị đầu vào không hợp lệ
```json
{
    "status": 400,
    "timestamp": "12/4/2023, 4:41:43 AM",
    "path": "/example",
    "method": "POST",
    "message": "Validation failed: code should not be empty, code must contain only letters and numbers"
}
```
#### Trường hợp lỗi trong quá trình xử lý của API
```json
{
    "status": 400,
    "timestamp": "12/4/2023, 4:38:40 AM",
    "path": "/example",
    "method": "POST",
    "message": {
        "code": "ERR_EXAMPLE_CODE_HAS_EXISTS",
        "message": "Example code has exists"
    }
}

```
### Sơ đồ xử lý
![flow-api-example](https://github.com/vinhhathai/FaceTok_Sever/assets/119508403/3990e6bb-8264-4305-80a5-1147d4df7199)


### Xử lý chi tiết API
| No. | Xử lý | Chi tiết |
|-----|-------|----------|
| 1   | Kiểm tra dữ liệu đầu vào | Thực hiện kiểm tra cơ bản dữ liệu đầu vào từ DTO. <br> - Nếu không hợp lệ trả về http status code 400. <br> - Nếu hợp lệ tiếp tục No.2 |
| 2   | Kiểm tra trùng body.code | Thực hiện truy vấn bảng table_name: <br> + Join bảng table_name2 theo điều kiện table_name.table_name2_id = table_name2.id; <br> + table_name.code = body.code; <br> + table_name.is_delete = false; <br> + table_name2.is_deleted = false; <br> - Nếu tồn tại thì trả về 400 (ERR_EXAMPLE_CODE_HAS_EXISTS) <br> - Nếu chưa tồn tại thì tiếp tục No.3 . |
| 3   | Kiểm tra trùng body.email | - Thực hiện truy vấn bảng table_name theo điều kiện table_name.email = body.email; <br> + Nếu tồn tại thì trả về 400 (ERR_EXAMPLE_EMAIL_HAS_EXISTS) <br> + Nếu chưa tồn tại thì tiếp tục No.4 . |
|     | Mở transaction | Tạo transaction |
| 4   | Tạo mới dữ liệu example | Thực hiện insert dữ liệu example: <br> + code = body.code; <br> + name = body.name; <br> + email = body.email; <br> + inserted_date = thời gian hệ thống. <br> + inserted_user_id = userId lấy trong payload của accessToken; <br> - Tiếp tục No.5. |
|     | Đóng transaction | Nếu có lỗi thì rollback transaction trả về http status code 500 (ERR_STORE_EXAMPLE_FAILED). Nếu không có lỗi thì commit transaction, kết thúc transaction. |
| 5   | Trả dữ liệu | - Trả về mã 200 và {"result": true} |
