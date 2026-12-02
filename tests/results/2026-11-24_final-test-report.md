# BÁO CÁO KIỂM THỬ SAU UAT VÀ TRẠNG THÁI CUỐI (19–24/11/2026)

Báo cáo tiếp nối [lần chạy nội bộ ngày 15/11/2026](2026-11-15_internal-test-report.md): kết quả UAT của nhóm PCG, các lỗi được sửa sau đó, các lượt chạy lại và kiểm tra lại, lượt đo hiệu năng và trạng thái cuối của TC-01–TC-49.

## 1. Các lượt kiểm thử

| Ngày | Lượt | Phạm vi | Phiên bản / môi trường | Kết quả |
|---|---|---|---|---|
| 19/11/2026 | UAT của nhóm PCG | UAT-01–UAT-64 | Trang demo `https://localtour.alwaysdata.net`; khách vãng lai, hai khách hàng, quản trị viên và hai đơn vị tổ chức | 28 Đạt, 2 Không đạt (UAT-63, UAT-64), 32 Một phần, 2 Bị chặn (UAT-21, UAT-22) |
| 20/11/2026 | Chạy lại checklist bằng script sau các bản sửa | UAT-01–UAT-56 | Bản sao mã nguồn ngày 20/11 đã có bản sửa DEF-17; database dựng mới (40 bảng, 184 thủ tục); Chrome không giao diện, mỗi vai trò một phiên | 56/56 ca khớp, 483 điểm kiểm tra; khác biệt duy nhất ở UAT-26 là thay đổi có chủ đích (mục 2) |
| 20/11/2026 | Kiểm tra bản cài đặt trên trang demo | `src/scripts/check_install.php` | Trang demo | 17 mục đạt, 1 cảnh báo về `APP_URL`, 0 lỗi |
| 21/11/2026 | Nhóm kiểm tra lại trên trang demo | Kiểm tra lại 8 ca UAT-17, UAT-18, UAT-21, UAT-22, UAT-24, UAT-28, UAT-63, UAT-64; kiểm tra bằng tay UAT-57–UAT-64 | Trang demo sau các bản sửa, bản cuối `7f68906`; tài khoản thử theo từng vai trò | 8/8 ca kiểm tra lại Pass; UAT-57–UAT-64 kiểm tra bằng tay Pass; DEF-20, DEF-21 phát hiện và sửa trong ngày |
| 24/11/2026 | Đo hiệu năng (NFR-03, TC-42) | Trang `/tours` và trang chi tiết tour | Trang demo bản sau đợt sửa 21/11; 31 tour công khai; Chrome 157 không giao diện, khung 1366×900 | `/tours`: thẻ tour đầu hiện sau 2.507, 1.110, 1.409, 1.353, 1.374 ms (trung vị 1.374 ms). Chi tiết tour: tiêu đề hiện sau 801, 316, 238, 239, 242 ms. Đạt mục tiêu ≤ 3 giây |

Lượt chạy ngày 20/11 dừng giữa UAT-57 do máy chạy hết bộ nhớ, nên UAT-57–UAT-64 được kiểm tra bằng tay trên trang demo ngày 21/11.

## 2. Lỗi phát hiện sau ngày 15/11 và kết quả kiểm tra lại

| Defect ID | Ca liên quan | Mô tả | Mức độ | Bản sửa | Kiểm tra lại |
|---|---|---|---|---|---|
| DEF-17 | UAT-18 (liên quan UAT-19, UAT-20, UAT-26) | Sau lần bấm “Tôi đã chuyển khoản” đầu tiên, đơn vẫn hiện “Chờ thanh toán” | Trung bình (PCG ghi “Ưu tiên cao”) | `cbb0f80`, `14d2641` (20/11); checklist UAT-26 cập nhật ở `e1b811f` | 20/11: UAT-18–UAT-20 và UAT-26 khớp; đơn hiện “Chờ LocalTour đối chiếu”. 21/11: UAT-18 Pass trên trang demo |
| DEF-18 | UAT-63 | Dán 300 ký tự vào ô địa chỉ vẫn nhận đủ, chỉ báo lỗi khi lưu | Thấp | `bc72100` (20/11) | 21/11: ô dừng ở 255 ký tự và hiện “Còn 0 ký tự.”; Pass |
| DEF-19 | UAT-64 | Menu không đóng khi bấm ra ngoài ở màn hình hẹp hơn 992 px | Thấp | `1bfc62f` (20/11) | 21/11: Menu đóng ở mọi độ rộng màn hình; Pass |
| DEF-20 | UAT-30 | Quản trị viên đang ở trang khách không có lối quay về trang quản trị | Thấp | `74e26a7` (21/11) | 21/11: có nút “Trang quản trị” trên header; Pass |
| DEF-21 | UAT-05 | Danh sách so sánh vẫn còn sau khi đăng xuất hoặc đổi tài khoản trên cùng trình duyệt | Trung bình | `7f68906` (21/11) | 21/11: 7/7 tình huống chạy riêng Pass trên bản `7f68906` |

DEF-20 và DEF-21 do nhóm tự phát hiện trong lượt kiểm tra lại ngày 21/11. Các lỗi DEF-14–DEF-21 của Sprint 6 đều đã sửa và kiểm tra lại.

## 3. Các ca nhóm PCG ghi Một phần, Không đạt hoặc Bị chặn

- UAT-63, UAT-64 (Không đạt): ứng với DEF-18, DEF-19, đã sửa và Pass ngày 21/11.
- UAT-21, UAT-22 (Bị chặn): trình duyệt thử của nhóm PCG không mở được trang VNPay sandbox; không cấp mã lỗi vì nguyên nhân nằm ở môi trường. Ngày 21/11, thanh toán thành công và hủy giao dịch trên cổng VNPay sandbox đều đúng trên trang demo.
- 32 ca Một phần: phần lớn là yêu cầu bổ sung bằng chứng hoặc chạy thêm nhánh. Các ca từ UAT-01 đến UAT-56 khớp trong lượt chạy lại ngày 20/11; UAT-17, UAT-18, UAT-24, UAT-28 được kiểm tra lại riêng ngày 21/11; UAT-57–UAT-64 được kiểm tra bằng tay ngày 21/11.

## 4. Kết quả theo ca UAT

`Pass*`: ca có bước mô phỏng hoặc dời thời gian trong lần chạy 15/11 (mục 5 của [báo cáo 15/11](2026-11-15_internal-test-report.md)). Cột PCG 19/11 giữ nguyên kết quả của nhóm PCG.

| UAT Case | Ưu tiên | Nội bộ 15/11 | PCG 19/11 | Chạy lại 20/11 | Kiểm tra lại 21/11 | Defect ID | Trạng thái |
|---|---|---|---|---|---|---|---|
| UAT-01 | Must | Pass | Đạt | Khớp | — | — | Pass |
| UAT-02 | Must | Pass | Một phần | Khớp | — | — | Pass |
| UAT-03 | Must | Pass | Đạt | Khớp | — | — | Pass |
| UAT-04 | Must | Pass | Đạt | Khớp | — | — | Pass |
| UAT-05 | Must | Pass | Đạt | Khớp | — | DEF-21 | Pass |
| UAT-06 | Must | Pass | Đạt | Khớp | — | — | Pass |
| UAT-07 | Must | Pass | Đạt | Khớp | — | — | Pass |
| UAT-08 | Must | Pass | Một phần | Khớp | — | — | Pass |
| UAT-09 | Must | Pass | Một phần | Khớp | — | — | Pass |
| UAT-10 | Must | Pass | Đạt | Khớp | — | — | Pass |
| UAT-11 | Must | Pass | Một phần | Khớp | — | — | Pass |
| UAT-12 | Must | Pass | Một phần | Khớp | — | — | Pass |
| UAT-13 | Must | Pass | Đạt | Khớp | — | — | Pass |
| UAT-14 | Must | Pass | Đạt | Khớp | — | — | Pass |
| UAT-15 | Must | Pass | Một phần | Khớp | — | — | Pass |
| UAT-16 | Must | Pass | Một phần | Khớp | — | — | Pass |
| UAT-17 | Must | Pass | Một phần | Khớp | Pass | — | Pass |
| UAT-18 | Must | Pass* | Một phần | Khớp | Pass | DEF-17 | Pass |
| UAT-19 | Must | Pass | Một phần | Khớp | — | — | Pass |
| UAT-20 | Must | Pass | Một phần | Khớp | — | — | Pass |
| UAT-21 | Must | Pass* | Bị chặn | Khớp | Pass | — | Pass |
| UAT-22 | Must | Pass* | Bị chặn | Khớp | Pass | — | Pass |
| UAT-23 | Must | Pass* | Một phần | Khớp | — | — | Pass |
| UAT-24 | Must | Pass* | Một phần | Khớp | Pass | — | Pass |
| UAT-25 | Must | Pass* | Đạt | Khớp | — | DEF-16 | Pass |
| UAT-26 | Must | Pass* | Một phần | Khớp checklist cập nhật | — | — | Pass |
| UAT-27 | Should | Pass | Một phần | Khớp | — | — | Pass |
| UAT-28 | Should | Pass | Một phần | Khớp | Pass | — | Pass |
| UAT-29 | Should | Pass | Một phần | Khớp | — | — | Pass |
| UAT-30 | Must | Pass | Đạt | Khớp | — | DEF-20 | Pass |
| UAT-31 | Must | Pass | Một phần | Khớp | — | — | Pass |
| UAT-32 | Must | Pass | Đạt | Khớp | — | — | Pass |
| UAT-33 | Must | Pass | Đạt | Khớp | — | — | Pass |
| UAT-34 | Must | Pass | Một phần | Khớp | — | DEF-14 | Pass |
| UAT-35 | Must | Pass | Một phần | Khớp | — | — | Pass |
| UAT-36 | Must | Pass | Một phần | Khớp | — | — | Pass |
| UAT-37 | Must | Pass | Một phần | Khớp | — | — | Pass |
| UAT-38 | Must | Pass | Một phần | Khớp | — | — | Pass |
| UAT-39 | Must | Pass | Một phần | Khớp | — | — | Pass |
| UAT-40 | Must | Pass | Đạt | Khớp | — | — | Pass |
| UAT-41 | Must | Pass | Đạt | Khớp | — | — | Pass |
| UAT-42 | Must | Pass | Đạt | Khớp | — | — | Pass |
| UAT-43 | Must | Pass | Đạt | Khớp | — | — | Pass |
| UAT-44 | Must | Pass | Đạt | Khớp | — | — | Pass |
| UAT-45 | Must | Pass | Đạt | Khớp | — | — | Pass |
| UAT-46 | Must | Pass | Đạt | Khớp | — | — | Pass |
| UAT-47 | Must | Pass | Đạt | Khớp | — | DEF-15 | Pass |
| UAT-48 | Must | Pass* | Đạt | Khớp | — | DEF-16 | Pass |
| UAT-49 | Must | Pass* | Một phần | Khớp | — | — | Pass |
| UAT-50 | Must | Pass | Một phần | Khớp | — | — | Pass |
| UAT-51 | Must | Pass | Đạt | Khớp | — | — | Pass |
| UAT-52 | Must | Pass | Đạt | Khớp | — | — | Pass |
| UAT-53 | Must | Pass* | Đạt | Khớp | — | — | Pass |
| UAT-54 | Must | Pass | Đạt | Khớp | — | — | Pass |
| UAT-55 | Must | Pass | Đạt | Khớp | — | — | Pass |
| UAT-56 | Must | Pass | Một phần | Khớp | — | — | Pass |
| UAT-57 | Must | Pass | Một phần | — | Pass | — | Pass |
| UAT-58 | Must | Pass* | Đạt | — | Pass | — | Pass |
| UAT-59 | Must | Pass | Một phần | — | Pass | — | Pass |
| UAT-60 | Must | Pass | Một phần | — | Pass | — | Pass |
| UAT-61 | Must | Pass | Một phần | — | Pass | — | Pass |
| UAT-62 | Must | Pass | Một phần | — | Pass | — | Pass |
| UAT-63 | Must | Pass | Không đạt | — | Pass | DEF-18 | Pass |
| UAT-64 | Must | Pass | Không đạt | — | Pass | DEF-19 | Pass |

## 5. Trạng thái cuối của Test Case TC-01–TC-49

Mỗi Test Case được thực hiện qua các ca ở cột `UAT Case` của [test_cases.md](../test_cases.md). Trạng thái là kết quả kiểm thử hệ thống của nhóm phát triển trên bản sau các bản sửa; kết quả UAT của nhóm PCG ở mục 1, 3 và 4.

| Test Case | UAT Case | Nội bộ 15/11 | Sau các bản sửa (20–21/11) | Defect ID (Sprint 6) | Trạng thái |
|---|---|---|---|---|---|
| TC-01 | UAT-01 | 1/1 Pass | 20/11: 1/1 khớp | — | Pass |
| TC-02 | UAT-02, UAT-06 | 2/2 Pass | 20/11: 2/2 khớp | — | Pass |
| TC-03 | UAT-03, UAT-04 | 2/2 Pass | 20/11: 2/2 khớp | — | Pass |
| TC-04 | UAT-05 | 1/1 Pass | 20/11: 1/1 khớp | DEF-21 | Pass |
| TC-05 | UAT-09 | 1/1 Pass | 20/11: 1/1 khớp | — | Pass |
| TC-06 | UAT-10, UAT-11, UAT-49 | 3/3 Pass (1 Pass*) | 20/11: 3/3 khớp | — | Pass |
| TC-07 | UAT-31, UAT-32, UAT-34 | 3/3 Pass | 20/11: 3/3 khớp | DEF-14 | Pass |
| TC-08 | UAT-17 | 1/1 Pass | 20/11: 1/1 khớp; 21/11: 1 ca Pass | — | Pass |
| TC-09 | UAT-13, UAT-14, UAT-15 | 3/3 Pass | 20/11: 3/3 khớp | — | Pass |
| TC-10 | UAT-21, UAT-22, UAT-24 | 3/3 Pass (3 Pass*) | 20/11: 3/3 khớp; 21/11: 3 ca Pass | — | Pass |
| TC-11 | UAT-18, UAT-50 | 2/2 Pass (1 Pass*) | 20/11: 2/2 khớp; 21/11: 1 ca Pass | DEF-17 | Pass |
| TC-12 | UAT-19, UAT-20, UAT-23, UAT-24 | 4/4 Pass (2 Pass*) | 20/11: 4/4 khớp; 21/11: 1 ca Pass | — | Pass |
| TC-13 | UAT-25, UAT-26, UAT-48 | 3/3 Pass (3 Pass*) | 20/11: 3/3 khớp | DEF-16 | Pass |
| TC-14 | UAT-27, UAT-28, UAT-29 | 3/3 Pass | 20/11: 3/3 khớp; 21/11: 1 ca Pass | — | Pass |
| TC-15 | UAT-06 | 1/1 Pass | 20/11: 1/1 khớp | — | Pass |
| TC-16 | UAT-07, UAT-08, UAT-30 | 3/3 Pass | 20/11: 3/3 khớp | DEF-20 | Pass |
| TC-17 | UAT-35 | 1/1 Pass | 20/11: 1/1 khớp | — | Pass |
| TC-18 | UAT-35 | 1/1 Pass | 20/11: 1/1 khớp | — | Pass |
| TC-19 | UAT-36 | 1/1 Pass | 20/11: 1/1 khớp | — | Pass |
| TC-20 | UAT-37 | 1/1 Pass | 20/11: 1/1 khớp | — | Pass |
| TC-21 | UAT-32, UAT-33, UAT-41, UAT-42 | 4/4 Pass | 20/11: 4/4 khớp | — | Pass |
| TC-22 | UAT-12, UAT-30 | 2/2 Pass | 20/11: 2/2 khớp | DEF-20 | Pass |
| TC-23 | UAT-13, UAT-19 | 2/2 Pass | 20/11: 2/2 khớp | — | Pass |
| TC-24 | UAT-15, UAT-16 | 2/2 Pass | 20/11: 2/2 khớp | — | Pass |
| TC-25 | UAT-38, UAT-39 | 2/2 Pass | 20/11: 2/2 khớp | — | Pass |
| TC-26 | UAT-40–UAT-45, UAT-47 | 7/7 Pass | 20/11: 7/7 khớp | DEF-15 | Pass |
| TC-27 | UAT-46, UAT-47 | 2/2 Pass | 20/11: 2/2 khớp | DEF-15 | Pass |
| TC-28 | UAT-51, UAT-53, UAT-54 | 3/3 Pass (1 Pass*) | 20/11: 3/3 khớp | — | Pass |
| TC-29 | UAT-48, UAT-51, UAT-52 | 3/3 Pass (1 Pass*) | 20/11: 3/3 khớp | DEF-16 | Pass |
| TC-30 | UAT-55 | 1/1 Pass | 20/11: 1/1 khớp | — | Pass |
| TC-31 | UAT-56 | 1/1 Pass | 20/11: 1/1 khớp | — | Pass |
| TC-32 | UAT-57 | 1/1 Pass | 21/11: 1 ca Pass | — | Pass |
| TC-33 | UAT-58 | 1/1 Pass (1 Pass*) | 21/11: 1 ca Pass | — | Pass |
| TC-34 | UAT-59 | 1/1 Pass | 21/11: 1 ca Pass | — | Pass |
| TC-35 | UAT-60 | 1/1 Pass | 21/11: 1 ca Pass | — | Pass |
| TC-36 | UAT-61 | 1/1 Pass | 21/11: 1 ca Pass | — | Pass |
| TC-37 | UAT-62 | 1/1 Pass | 21/11: 1 ca Pass | — | Pass |
| TC-38 | UAT-63 | 1/1 Pass | 21/11: 1 ca Pass | DEF-18 | Pass |
| TC-39 | UAT-64 | 1/1 Pass | 21/11: 1 ca Pass | DEF-19 | Pass |
| TC-40 | UAT-01–UAT-11 | 11/11 Pass | 20/11: 11/11 khớp | DEF-21 | Pass |
| TC-41 | UAT-01–UAT-64 | 64/64 Pass (11 Pass*) | 20/11: 56/56 khớp; 21/11: 14 ca Pass | DEF-14, DEF-15, DEF-16, DEF-17, DEF-18, DEF-19, DEF-20, DEF-21 | Pass |
| TC-42 | UAT-01–UAT-06 | 6/6 Pass | 20/11: 6/6 khớp; 24/11: đo tải trang đạt ≤ 3 giây | DEF-21 | Pass |
| TC-43 | UAT-07, UAT-30, UAT-38–UAT-64 | 29/29 Pass (4 Pass*) | 20/11: 21/21 khớp; 21/11: 8 ca Pass | DEF-15, DEF-16, DEF-18, DEF-19, DEF-20 | Pass |
| TC-44 | UAT-30, UAT-46, UAT-63 | 3/3 Pass | 20/11: 2/2 khớp; 21/11: 1 ca Pass | DEF-18, DEF-20 | Pass |
| TC-45 | UAT-10–UAT-29, UAT-40–UAT-54 | 35/35 Pass (10 Pass*) | 20/11: 35/35 khớp; 21/11: 6 ca Pass | DEF-15, DEF-16, DEF-17 | Pass |
| TC-46 | UAT-31–UAT-34, UAT-40–UAT-45 | 10/10 Pass | 20/11: 10/10 khớp | DEF-14 | Pass |
| TC-47 | UAT-32–UAT-34, UAT-40–UAT-45 | 9/9 Pass | 20/11: 9/9 khớp | DEF-14 | Pass |
| TC-48 | UAT-10–UAT-26 | 17/17 Pass (7 Pass*) | 20/11: 17/17 khớp; 21/11: 5 ca Pass | DEF-16, DEF-17 | Pass |
| TC-49 | UAT-01–UAT-64 | 64/64 Pass (11 Pass*) | 20/11: 56/56 khớp; 21/11: 14 ca Pass | DEF-14, DEF-15, DEF-16, DEF-17, DEF-18, DEF-19, DEF-20, DEF-21 | Pass |

## 6. Kết luận

- 49/49 Test Case TC-01–TC-49 Pass; 64/64 ca UAT Pass trong các lượt của nhóm phát triển sau các bản sửa.
- Các lỗi DEF-14–DEF-21 phát hiện trong Sprint 6 đều đã sửa và kiểm tra lại.
- Kết quả UAT ngày 19/11/2026 của nhóm PCG được giữ nguyên ở mục 1 và mục 4, ghi tách biệt với trạng thái Test Case.
- Evidence: log và ảnh chụp của lượt 20/11, ghi chép kiểm tra lại ngày 21/11 và số đo ngày 24/11 được nhóm lưu ngoài repository vì có tài khoản thử và dữ liệu phiên.
