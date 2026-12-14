# Nhật ký giữ – sửa – loại bỏ (Phần C, Mức AI: AI-2)

Họ tên: Đoàn Thị Minh Anh  
Mã sinh viên: N25DTCN117

| Hàm | Trường hợp em thử | Test hoặc số đo | Kết quả với bản AI | Quyết định | Dòng gây lỗi và cách sửa | Kết quả sau khi sửa |
|---|---|---|---|---|---|---|
| `note` | Ghi liên tiếp hai dòng nhật ký A và B | `test_em_note_order` | Nhật ký bị đảo thứ tự: B đứng trước A | SỬA | `appendleft(text)` → `append(text)` | Nhật ký đúng thứ tự A, B |
| `peek_next` | Kiểm tra khi hàng chờ rỗng | `test_em_peek_empty` | Phát sinh `IndexError` | SỬA | Bổ sung kiểm tra `if not room.waiting: return None` | Trả về `None`, không phát sinh lỗi |
| `move_all_to_backup` | Chuyển 25.000, 50.000, 100.000 thí sinh và kiểm tra thứ tự | Bảng đo thời gian và `test_em_move_all_preserve_order` | Đúng kết quả nhưng sử dụng `list.pop(0)`, có độ phức tạp O(n²) | SỬA | Thay cách dùng `list.pop(0)` bằng `deque.popleft()` | Giữ nguyên thứ tự, hàng chờ rỗng, độ phức tạp O(n) |
| `waiting_position` | Tìm thí sinh đầu, cuối, không tồn tại và hàng chờ rỗng | `test_waiting_position`, `test_em_waiting_position_empty` | Kết quả đúng theo yêu cầu | GIỮ | Không có lỗi cần sửa | Hàm hoạt động đúng, giữ nguyên code |

## Bảng số đo move_all_to_backup

| n | Bản AI (ms) | Tỉ lệ | Bản đã sửa (ms) | Tỉ lệ |
|---|---|---|---|---|
| 25.000 | Điền số đo | - | Điền số đo | - |
| 50.000 | Điền số đo | Tính từ số đo | Điền số đo | Tính từ số đo |
| 100.000 | Điền số đo | Tính từ số đo | Điền số đo | Tính từ số đo |

## Kết quả cuối cùng

Lệnh: `python -m pytest -q test_ai_phong_thi.py`

Kết quả: Điền số test thực tế đạt được.

## Vì sao 4 test AI viết sẵn đều xanh mà module vẫn sai?

Vì các test AI viết sẵn chỉ kiểm tra một số trường hợp cơ bản, chưa kiểm tra thứ tự nhật ký và trường hợp hàng chờ rỗng. Ngoài ra, test chức năng không đánh giá được hiệu năng của thuật toán `pop(0)`, nên code vẫn có vấn đề dù tất cả test ban đầu đều đạt.

## Câu lệnh đã gửi cho AI

- Câu lệnh: Yêu cầu AI phân tích từng hàm, kiểm tra trường hợp biên, tìm lỗi, đề xuất cách sửa tối thiểu và viết test pytest.
- Chỗ không đồng ý và bằng chứng: Không đồng ý với cách dùng `appendleft()` vì trái với quy định nhật ký trong `phong_thi.py`; không đồng ý với việc truy cập `waiting[0]` khi hàng chờ rỗng; không đồng ý với cách dùng `list.pop(0)` vì có độ phức tạp O(n²). Các vấn đề được chứng minh bằng test tự viết và phân tích thuật toán.