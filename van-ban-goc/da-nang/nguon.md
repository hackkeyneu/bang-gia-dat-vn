# Nguồn bảng giá đất 2026 - Đà Nẵng (da-nang)

Ngày tải: 2026-12-14. Chỉ lấy từ nguồn Nhà nước. Tệp không đưa vào Git.

## Danh sách tệp (đã kiểm byte đầu, số trang, lớp chữ)

| Tệp | Định dạng thật (byte đầu) | Số trang | Lớp chữ | Dung lượng |
|---|---|---|---|---|
| congbao-NQ28-2026_PL-IIIB.pdf | PDF (%PDF-1.5) | 497 | có lớp chữ, đủ dấu tiếng Việt | 1848 KB |
| congbao-NQ28-2026_PL1A-1B-2A-2B.pdf | PDF (%PDF-1.5) | 16 | có lớp chữ, đủ dấu tiếng Việt | 221 KB |
| congbao-NQ28-2026_PL3A-IV.pdf | PDF (%PDF-1.5) | 10 | có lớp chữ, đủ dấu tiếng Việt | 228 KB |
| congbao-so143-151_2026-06-16_toan-so.pdf | PDF (%PDF-1.5) | 270 | có lớp chữ, đủ dấu tiếng Việt | 13437 KB |

## Nguồn
- Công báo Đà Nẵng, số 143-151 (16/06/2026) và 152-165 (16/06/2026), NQ 28/2026/NQ-HĐND (29/5/2026), thay NQ 32/2025:
  - congbao-so143-151_2026-06-16_toan-so.pdf (270 tr): TOÀN SỐ công báo 143-151, chứa thân NQ 28/2026 + Phụ lục IA/IB (từ tr.19), IIA (tr.21), IIB (tr.121). https://congbao.danang.gov.vn/data/congbao/cuoncongbao/2026/6/542/143_144_145_146_147_148_149_150_151_2026-6-16.pdf (trang số: https://congbao.danang.gov.vn/web/guest/cong-bao?congBaoId=930)
  - congbao-NQ28-2026_PL1A-1B-2A-2B.pdf (16 tr): chỉ là thân nghị quyết (bản cắt trong Công báo), KHÔNG chứa bảng phụ lục dù tên mục ghi vậy. https://congbao.danang.gov.vn/data/congbao/cuoncongbao/2026/6/542/c/c_YG5PZVIKKOSKYT.pdf
  - congbao-NQ28-2026_PL-IIIB.pdf (497 tr): PL IIIB đất phi nông nghiệp nông thôn. https://congbao.danang.gov.vn/data/congbao/cuoncongbao/2026/6/543/c/c_XMNFNS9XFE5SDL.pdf (congBaoId=931)
  - congbao-NQ28-2026_PL3A-IV.pdf (10 tr): PL IV (đường trong khu dân cư, khu đô thị). https://congbao.danang.gov.vn/data/congbao/cuoncongbao/2026/6/543/c/c_UTNYEUBIBRYSRQ.pdf ; PL 3A (IIIA) chưa xác nhận nằm trong tệp nào.
## Còn thiếu / bất thường
- NQ 112/2026/NQ-HĐND (06/10/2026) sửa đổi, bổ sung NQ 28 (bổ sung 30 tuyến, 21 vị trí ở Đà Nẵng cũ): CHƯA TÌM ĐƯỢC. Quét Công báo Đà Nẵng congBaoId 950-960 (đến 03/12/2026) không thấy; có thể chưa đăng. Nguồn tin: https://baodanang.vn/trien-khai-thuc-hien-nghi-quyet-ve-sua-doi-bo-sung-bang-gia-dat-3357996.html
- Chưa xác nhận PL IIIA (nghị quyết nhắc IA, IB, IIA, IIB, IIIA, IIIB, IV) có trong tệp nào; cần mở số công báo 152-165 (congBaoId=931) để đối chiếu.

## Cập nhật 2026-12-14 (khi trích số liệu)
| Tệp | Định dạng | Số trang | Lớp chữ | Dung lượng |
|---|---|---|---|---|
| congbao-so152-165_2026-06-16_toan-so.pdf | PDF | 564 | có lớp chữ | 13 MB |

- Toàn số công báo 152-165: https://congbao.danang.gov.vn/data/congbao/cuoncongbao/2026/6/543/152_153_154_155_156_157_158_159_160_161_162_163_164_165_2026-6-16.pdf (congBaoId=931).
- Đã tìm thấy PL IIIA: trang 555-564 của số này. Số này còn có IIIB (tr.2-531), IV (tr.532-542), VA (tr.542-543), VB (tr.544-553), VI (tr.554).
- Đủ IA, IB, IIA, IIB, IIIA, IIIB, IV. scripts/bang_gia/trich_da_nang.py chỉ dùng hai tệp toàn số; NQ 112/2026 vẫn chưa có.
- Số bất thường do văn bản in (giữ nguyên, PL IIA, đơn vị 1.000 đồng/m2):
  - STT 1964 Nguyễn Văn Xuân, đoạn Đỗ Tự - Huỳnh Xuân Nhị: đất ở 10.510 thấp hơn TMDV 10.950.
  - STT 1964, đoạn Huỳnh Xuân Nhị - Phạm Hùng: đất ở 18.250 nhưng TMDV 6.310, SXKD 5.260.
  - STT 1075 Hòa Phú 14: SXKD vị trí 2-5 cùng bằng 4.500.
