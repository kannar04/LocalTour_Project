# BÁO CÁO LẦN CHẠY KIỂM THỬ NỘI BỘ NGÀY 15/11/2026

## 1. Thông tin lần chạy

| Thuộc tính | Thông tin |
|---|---|
| Ngày chạy | 15/11/2026 |
| Loại hoạt động | Chạy kiểm thử nội bộ đủ bộ checklist UAT trước khi giao trang demo cho nhóm PCG |
| Baseline chức năng | SRS v1.2; phạm vi mở rộng CR2 (lượt 12/11 và lượt 15/11); Product Backlog 39 User Story |
| Bộ ca | UAT-01–UAT-64 trong `docs/sprint6/04-uat-checklist.md`, gồm 61 Must và 3 Should. Test Case TC-01–TC-49 được thực hiện qua các ca ở cột `UAT Case` của [test_cases.md](../test_cases.md) |
| Phiên bản | Bản sao mã nguồn trên máy của nhóm ngày 15/11/2026, đã gồm các chức năng CR2 lượt 15/11, trước khi đẩy lên nhánh `dev` cùng ngày (commit `22c2fed`) |
| Người thực hiện | Nhóm phát triển LocalTour |
| Các lượt trước | 13/11/2026: 54 ca UAT-01–UAT-54 trên bản tích hợp, 54/54 Pass sau khi sửa DEF-14, DEF-15. 14/11/2026: 54/54 ca Pass trên mã nguồn nhánh `main` đưa lên trang demo (455 điểm kiểm tra) |

## 2. Môi trường kiểm thử

- Máy của nhóm: XAMPP (MariaDB), máy chủ PHP chạy cục bộ tại `127.0.0.1`.
- Database dựng mới từ các file SQL của bản sao mã nguồn: 40 bảng, 184 thủ tục, dữ liệu mẫu của dự án.
- Tài khoản thử: quản trị viên của bản cài; KH-A, KH-B đăng ký trong UAT-07; ĐV-A, ĐV-B tạo trong UAT-38. Mọi email thử có đuôi `@localtour.test`.
- Trình duyệt: Chrome không giao diện, khung rộng 1280 px; mỗi vai trò một phiên riêng (khách vãng lai, KH-A, KH-B, quản trị viên, ĐV-A).
- Cách chạy: script điều khiển trình duyệt thực hiện lần lượt các bước của checklist và so sánh nội dung màn hình với cột “Kết quả mong đợi”. Mỗi lần so sánh khớp được tính là một điểm kiểm tra.

## 3. Kết quả tổng hợp

| Phần | Số ca | Điểm kiểm tra khớp | Lệch | Lỗi trang | Kết quả |
|---|---:|---:|---:|---:|---|
| UAT-01–UAT-54 | 54 | 455 | 0 | 0 | 54/54 Pass |
| UAT-55–UAT-64 | 10 | 169 | 0 | 0 | 10/10 Pass |
| Tổng | 64 | 624 | 0 | 0 | 64/64 Pass (61/61 Must, 3/3 Should) |

11 ca có bước mô phỏng hoặc dời thời gian được ghi là `Pass*` (mục 5). Theo các ca ở cột `UAT Case`, 49/49 Test Case TC-01–TC-49 Pass trong lần chạy này.

## 4. Kết quả từng ca

| UAT Case | User Story | Kịch bản | Ưu tiên | Điểm kiểm tra khớp | Kết quả | Ghi chú |
|---|---|---|---|---:|---|---|
| UAT-01 | US-01 | Xem danh sách tour | Must | 4 | Pass | — |
| UAT-02 | US-02 | Xem chi tiết tour | Must | 11 | Pass | — |
| UAT-03 | US-03 | Tìm kiếm và lọc | Must | 7 | Pass | — |
| UAT-04 | US-03 | Sắp xếp theo giá | Must | 3 | Pass | — |
| UAT-05 | US-04 | So sánh 2-3 tour | Must | 10 | Pass | — |
| UAT-06 | US-15 | Xem đánh giá | Must | 6 | Pass | — |
| UAT-07 | US-16 | Đăng ký tài khoản | Must | 9 | Pass | — |
| UAT-08 | US-16 | Đăng nhập, quay lại tour đang chọn, đăng xuất | Must | 9 | Pass | — |
| UAT-09 | US-05 | Giá minh bạch, tách phụ thu | Must | 9 | Pass | — |
| UAT-10 | US-06 | Đặt tour, giữ chỗ ngay (tour không chia gói) | Must | 12 | Pass | — |
| UAT-11 | US-06 | Đặt tour có gói | Must | 6 | Pass | — |
| UAT-12 | US-22 | Xem danh sách và chi tiết đơn | Must | 7 | Pass | — |
| UAT-13 | US-23, US-09 | Không còn bước xác nhận chỗ; chưa thanh toán thì chưa xác nhận được | Must | 5 | Pass | — |
| UAT-14 | US-09 | Đơn giữ giá lúc đặt | Must | 8 | Pass | — |
| UAT-15 | US-24, US-09 | Hủy đơn chờ thanh toán | Must | 8 | Pass | — |
| UAT-16 | US-24 | Hủy đơn đã thanh toán | Must | 7 | Pass | — |
| UAT-17 | US-08 | Không đặt vượt sức chứa | Must | 7 | Pass | — |
| UAT-18 | US-11 | Chuyển khoản VietQR | Must | 7 | Pass* | ảnh QR không được tải, chỉ kiểm tra phần tử ảnh, số tiền và nội dung chuyển khoản |
| UAT-19 | US-12, US-23 | Đối chiếu VietQR: đã nhận tiền | Must | 6 | Pass | — |
| UAT-20 | US-12 | Đối chiếu VietQR: không khớp | Must | 5 | Pass | — |
| UAT-21 | US-10 | Thanh toán VNPay sandbox | Must | 7 | Pass* | kết quả VNPay trả về được tạo bằng một trang thay thế và ký bằng khóa thử theo đúng cách ứng dụng kiểm tra chữ ký |
| UAT-22 | US-10 | Hủy giao dịch ở cổng VNPay | Must | 5 | Pass* | kết quả VNPay trả về được tạo bằng một trang thay thế và ký bằng khóa thử theo đúng cách ứng dụng kiểm tra chữ ký |
| UAT-23 | US-12 | Giao dịch VNPay chưa rõ kết quả | Must | 4 | Pass* | kết quả VNPay trả về được tạo bằng một trang thay thế và ký bằng khóa thử theo đúng cách ứng dụng kiểm tra chữ ký; thời điểm tạo đơn hoặc giờ khởi hành được dời trên cơ sở dữ liệu thử thay cho việc chờ thật |
| UAT-24 | US-10, US-12 | Voucher | Must | 7 | Pass* | hộp thoại in được thay bằng bộ đếm số lần gọi |
| UAT-25 | US-13 | Tự hủy đơn quá hạn giữ chỗ | Must | 9 | Pass* | thời điểm tạo đơn hoặc giờ khởi hành được dời trên cơ sở dữ liệu thử thay cho việc chờ thật |
| UAT-26 | US-13 | Đơn chờ đối chiếu không bị tự hủy | Must | 4 | Pass* | thời điểm tạo đơn hoặc giờ khởi hành được dời trên cơ sở dữ liệu thử thay cho việc chờ thật |
| UAT-27 | US-14 | Đổi ngày, được đồng ý | Should | 12 | Pass | — |
| UAT-28 | US-14 | Hủy tour, được đồng ý | Should | 11 | Pass | — |
| UAT-29 | US-14 | Từ chối yêu cầu | Should | 6 | Pass | — |
| UAT-30 | US-16, US-22 | Phân quyền | Must | 6 | Pass | — |
| UAT-31 | US-07 | Quản lý đơn vị tổ chức | Must | 10 | Pass | — |
| UAT-32 | US-07, US-21 | Thêm tour tới khi khách thấy | Must | 7 | Pass | — |
| UAT-33 | US-21 | Từ chối tour chờ duyệt | Must | 6 | Pass | — |
| UAT-34 | US-07 | Xóa tour, ngừng hiển thị, hiển thị lại | Must | 10 | Pass | — |
| UAT-35 | US-17, US-18 | Thống kê tài khoản và tour | Must | 3 | Pass | — |
| UAT-36 | US-19 | Thống kê đơn theo trạng thái và thời gian | Must | 4 | Pass | — |
| UAT-37 | US-20 | Doanh thu theo ngày / tháng / năm | Must | 11 | Pass | — |
| UAT-38 | US-25 | Cấp tài khoản cho đơn vị tổ chức | Must | 11 | Pass | — |
| UAT-39 | US-25 | Đơn vị không tự đăng ký; tách với tài khoản khác | Must | 10 | Pass | — |
| UAT-40 | US-26 | Tạo tour “Nháp” và gửi duyệt | Must | 7 | Pass | — |
| UAT-41 | US-26, US-21 | Từ chối, sửa, gửi lại, phê duyệt | Must | 10 | Pass | — |
| UAT-42 | US-26, US-21 | Bản sửa của tour đã duyệt | Must | 11 | Pass | — |
| UAT-43 | US-26 | Từ chối bản sửa, hủy bản sửa | Must | 7 | Pass | — |
| UAT-44 | US-26 | Lịch khởi hành và giá vé không cần duyệt | Must | 7 | Pass | — |
| UAT-45 | US-26 | Ngừng hiển thị tour | Must | 13 | Pass | — |
| UAT-46 | US-27 | Xem đơn đặt tour, chỉ xem | Must | 12 | Pass | — |
| UAT-47 | US-27, US-26 | Chỉ thấy tour và đơn của đơn vị mình | Must | 5 | Pass | — |
| UAT-48 | US-13, US-29 | Hết hạn giữ chỗ theo thông số | Must | 12 | Pass* | thời điểm tạo đơn hoặc giờ khởi hành được dời trên cơ sở dữ liệu thử thay cho việc chờ thật |
| UAT-49 | US-06 | Ngừng nhận đặt 60 phút trước giờ khởi hành | Must | 5 | Pass* | thời điểm tạo đơn hoặc giờ khởi hành được dời trên cơ sở dữ liệu thử thay cho việc chờ thật |
| UAT-50 | US-11 | Không nhận VietQR khi còn dưới 24 giờ | Must | 4 | Pass | — |
| UAT-51 | US-29, US-28 | Thông số có hiệu lực ngay; chuẩn bị lịch kết thúc sớm | Must | 21 | Pass | — |
| UAT-52 | US-29 | Thông số vận hành: kiểm tra giá trị, lưu, phân quyền | Must | 12 | Pass | — |
| UAT-53 | US-28 | Đơn tự hoàn thành; ghi “Đã hoàn tiền”; lập khoản chi trả | Must | 21 | Pass* | thời điểm tạo đơn hoặc giờ khởi hành được dời trên cơ sở dữ liệu thử thay cho việc chờ thật |
| UAT-54 | US-28 | Xác minh tài khoản nhận tiền rồi mới ghi nhận đã chi trả | Must | 19 | Pass | — |
| UAT-55 | US-30 | Lọc theo ngày đi và bộ lọc nâng cao | Must | 18 | Pass | — |
| UAT-56 | US-31 | Thích tour | Must | 11 | Pass | — |
| UAT-57 | US-32 | Lưu tour và trang “Tour đã lưu” | Must | 15 | Pass | — |
| UAT-58 | US-33 | Chia sẻ tour | Must | 4 | Pass* | bảng chia sẻ của trình duyệt được mô phỏng |
| UAT-59 | US-34 | Bình luận | Must | 19 | Pass | — |
| UAT-60 | US-35 | Quản trị viên ẩn, hiện lại bình luận | Must | 18 | Pass | — |
| UAT-61 | US-36 | Khách đánh giá đơn đã hoàn thành | Must | 14 | Pass | — |
| UAT-62 | US-37 | Duyệt, từ chối và gỡ đánh giá | Must | 24 | Pass | — |
| UAT-63 | US-38 | Trang “Tài khoản” của khách hàng | Must | 33 | Pass | — |
| UAT-64 | US-39 | Trợ giúp, Điều khoản sử dụng, nút Menu | Must | 13 | Pass | Khớp sau khi sửa câu chữ checklist (mục 6) |

## 5. Bước mô phỏng và dời thời gian

- UAT-21, UAT-22, UAT-23: kết quả VNPay trả về được tạo bằng một trang thay thế và ký bằng khóa thử theo đúng cách ứng dụng kiểm tra chữ ký. Cổng VNPay sandbox thật được kiểm tra trên trang demo ngày 21/11 ([báo cáo 24/11](2026-11-24_final-test-report.md)).
- UAT-23, UAT-25, UAT-26, UAT-48, UAT-49, UAT-53: thời điểm tạo đơn hoặc giờ khởi hành được dời trên database thử thay cho việc chờ thật (hết hạn giữ chỗ, hết hạn thanh toán, lịch hết nhận đặt, tự hoàn thành và lập chi trả).
- UAT-18: ảnh mã QR không được tải; script kiểm tra phần tử ảnh, số tiền và nội dung chuyển khoản.
- UAT-24: hộp thoại in của trình duyệt được thay bằng bộ đếm số lần gọi.
- UAT-58: Chrome không giao diện không có bảng chia sẻ, nên bảng chia sẻ và bộ nhớ tạm được mô phỏng để đọc nội dung gửi đi.

## 6. Điểm đã điều chỉnh

- UAT-64, bước 2: lần chạy đầu của UAT-55–UAT-64 lệch 1 điểm vì checklist viết thiếu số thứ tự của mục điều khoản; checklist được sửa thành “6. Nội dung người dùng: bình luận và đánh giá”, sau đó khớp. Đây là sửa checklist, không phải lỗi phần mềm.
- DEF-16 (giờ database lệch giờ PHP trên máy chủ demo, sửa ngày 14/11 ở `b2547cd`): UAT-25 và UAT-48 Pass trong lần chạy này.
- DEF-14, DEF-15 (phát hiện và sửa ngày 13/11): các ca UAT-34, UAT-47 Pass trong lần chạy này.

## 7. Evidence

- Kết quả từng ca ở mục 4 lấy từ log của lần chạy: mỗi bước ghi nội dung màn hình và kết quả so sánh với cột “Kết quả mong đợi”.
- Ảnh chụp từng bước và log chi tiết theo ca được nhóm lưu ngoài repository vì có tài khoản thử và dữ liệu phiên.

## 8. Các mức kết quả

| Mức | Kết quả |
|---|---|
| Chạy kiểm thử nội bộ 15/11 | 64/64 ca UAT Pass, 624 điểm kiểm tra khớp |
| Test Case hệ thống TC-01–TC-49 | 49/49 Pass qua các ca UAT liên kết; trạng thái cuối sau các bản sửa ở [báo cáo 24/11](2026-11-24_final-test-report.md) |
| UAT của nhóm PCG | Thực hiện ngày 19/11/2026 trên trang demo; kết quả ghi riêng ở [báo cáo 24/11](2026-11-24_final-test-report.md) |

## 9. Kết luận

Lần chạy ngày 15/11/2026 thực hiện đủ 64 ca của checklist UAT với 624 điểm kiểm tra khớp kết quả mong đợi, không có lệch và không có lỗi trang. Bộ ca phủ 39/39 User Story, FR-01–FR-36 và NFR-01–NFR-10 qua 49 Test Case. Nhóm giao trang demo cho nhóm PCG theo kế hoạch UAT ngày 16/11/2026.
