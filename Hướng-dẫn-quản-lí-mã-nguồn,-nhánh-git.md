# Danh sách các nhánh:
* Nhánh main: Lưu trữ mã nguồn sau khi release lên môi trường Production.
* Nhánh develop: Tách từ nhánh main, có thể sẽ chứa thêm code common. Là nơi để tách nhánh khi phát triển chức năng mới, hiệu chỉnh chức năng hiện tại.
* Nhánh feature/*: Nhánh chứa code của chức năng mới.
* Nhánh fix/*: Nhánh chứa code fix lỗi các chức năng đã có.
* Nhánh hotfix/*: Nhánh fix nhanh các lỗi quan trọng trên môi trường Production, tách từ nhánh main.
# Thêm chức năng mới:
1. Tạo nhánh từ nhánh: develop
2. Cách đặt tên:
- Tiền tố tên nhánh: feature
- Hậu tố: Mã issue ghi nhận đặc tả chức năng
- Tên: Mô tả ngắn gọn yêu cầu của issue, hoặc đối tượng mà issue hướng đến
- Ví dụ: feature/FACETOK-1
3. Sau khi hoàn thành: Tạo PR vào nhánh develop
# Fix lỗi chức năng hiện có:
1. Tạo nhánh từ nhánh: develop
2. Cách đặt tên:
- Tiền tố tên nhánh: fix
- Hậu tố: Mã issue ghi nhận lỗi.
- Tên: Mô tả ngắn gọn lỗi
- Ví dụ: fix/FACETOK-1
3. Sau khi hoàn thành: Tạo PR vào nhánh develop
# Qui tắc commit code:
* Mã task + khai quát nội dung chỉnh sửa
* Ex: FACETOK-add new login page