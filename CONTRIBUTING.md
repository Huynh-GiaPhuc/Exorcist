# Quy tắc làm việc nhóm – Exorcist

Áp dụng cho mọi thành viên và mọi thay đổi trong dự án Godot.

## 1. Branch

| Tên | Mục đích |
|---|---|
| main | Phiên bản ổn định |
| develop | Tích hợp chức năng |
| feature/ten-chuc-nang | Thêm chức năng |
| fix/ten-loi | Sửa lỗi |
| refactor/ten-module | Tái cấu trúc |
| hotfix/ten-loi | Sửa lỗi khẩn cấp từ main |
| docs/ten-tai-lieu | Tài liệu |

Tên branch bằng tiếng Anh, chữ thường, không dấu, phân cách bằng dấu gạch ngang. Ví dụ: feature/memory-sequence, feature/ritual-system, fix/symbol-order. Không đặt tên test, new, code-moi.

## 2. Commit

Cấu trúc: `type(scope): description`.

| Type | Ví dụ |
|---|---|
| feat | feat(ritual): add sequence validation |
| fix | fix(input): preserve symbol order |
| refactor | refactor(memory): simplify sequence generation |
| style | style(ritual): format script |
| perf | perf(symbols): optimize rendering |
| docs | docs(readme): add controls |
| test | test(ritual): add sequence validation tests |
| chore | chore(project): update gitignore |
| assets | assets(symbols): add ritual glyphs |

Một commit chỉ có một mục đích; mô tả rõ ràng bằng tiếng Anh. Không dùng update, done, fix bug, abc.

## 3. Đặt tên Godot

| Thành phần | Kiểu | Ví dụ |
|---|---|---|
| Script | snake_case | ritual_controller.gd |
| Scene | snake_case | ritual_screen.tscn |
| Thư mục | snake_case | symbol_system |
| Class / Node | PascalCase | RitualController, SymbolGrid |
| Biến / Hàm | snake_case | display_duration, validate_sequence() |
| Hằng số | UPPER_SNAKE_CASE | MAX_SEQUENCE_LENGTH |
| Enum | PascalCase | RitualState |
| Giá trị Enum | UPPER_SNAKE_CASE | MEMORIZING |
| Signal | snake_case | ritual_completed |
| Asset | snake_case | ritual_glyph_01.png |

## 4. Quy trình Push

1. Fetch và pull develop mới nhất.
2. Tạo branch riêng từ develop (hotfix từ main nếu cần).
3. Phát triển chức năng và chạy thử game.
4. Kiểm tra diff, commit đúng quy tắc.
5. Push branch riêng lên GitHub.
6. Tạo Pull Request vào develop.
7. Ít nhất một thành viên khác review; xử lý mọi conflict và lỗi trước khi merge.
8. Xóa branch chức năng sau khi merge.
9. Trưởng nhóm tích hợp develop vào main qua Pull Request khi ổn định.

## 5. Checklist trước khi Push

- [ ] Đã cập nhật develop mới nhất và đang ở branch riêng.
- [ ] Game chạy bình thường, chức năng đã được kiểm tra.
- [ ] Kiểm tra chuỗi ký tự đúng thứ tự, sai thứ tự, thiếu hoặc thừa ký tự nếu thay đổi hệ thống nghi thức.
- [ ] Đã xem toàn bộ file thay đổi, không sửa ngoài phạm vi công việc.
- [ ] Tên file, hàm, biến và commit đúng quy tắc.
- [ ] Không có mật khẩu, API key, file rác hoặc cache.

## 6. Pull Request và Merge

Tiêu đề PR theo quy tắc commit. Nội dung phải có Changes, Testing và Known Issues; đính kèm ảnh/video nếu thay đổi giao diện hoặc gameplay.

- Không push trực tiếp vào main hoặc develop, ngoại trừ khởi tạo repository.
- Không tự review PR của mình; cần ít nhất một người khác duyệt.
- Không merge nếu còn conflict, lỗi hoặc chưa kiểm thử.
- Trao đổi trước khi sửa scene/script người khác đang làm.
- Trưởng nhóm hoặc người được phân quyền merge develop; chỉ trưởng nhóm merge main.

## 7. File Godot và bảo mật

Không commit .godot/, thư mục export/build sinh tự động, .env, export_credentials.cfg, file tạm, log và secret. Dùng mẫu .gitignore Godot của repository. Giữ project.godot, .gd, .tscn, .tres, .uid và file cấu hình import cần thiết. Không lưu thông tin bí mật trong code kể cả repo private.

## 8. Nghiêm cấm

- Force push lên branch chung; tự ý xóa branch, file hoặc asset của người khác.
- Push code chưa chạy thử, merge PR chưa review.
- Commit nhiều chức năng không liên quan cùng lúc.
- Tự ý đổi cấu trúc project, phiên bản Godot hoặc cấu hình chung.

## 9. Phân quyền và phối hợp

Trưởng nhóm: Huynh-GiaPhuc. Thành viên: OganessonXenon, Wisee24. Tất cả được tạo branch, push branch riêng, tạo PR và review. Trưởng nhóm quản lý cấu hình repository và duyệt main. Thông báo công việc đang làm để tránh sửa trùng scene/script.

Các quy tắc này là quy ước của nhóm; khả năng cưỡng chế bằng branch protection phụ thuộc gói GitHub và cấu hình repository.
