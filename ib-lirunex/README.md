# Dự án IB Lirunex – XAUUSD Việt Nam

Bộ tài liệu thiết kế bộ máy và mô hình tài chính cho dự án IB, với mức sàn trả tối đa 28 $/lot.

> Toàn bộ là mô phỏng trên giả định, không phải cam kết thu nhập. Mức chia 28 $ (Traffic 16 $, team 5 $, còn lại 7 $) là đề xuất. Deposit trung bình và số lot mỗi khách mỗi tháng là giả định, chưa có số thật.

| # | Sản phẩm | File |
|---|---|---|
| 1 | Mô hình nguồn thu IB (bảng tính, 24 tháng, 3 kịch bản) | [`mo-hinh-ib-lirunex.xlsx`](mo-hinh-ib-lirunex.xlsx) |
| 2 | Thu nhập đối tác Traffic theo 3 kịch bản, kèm biểu đồ | [`02-thu-nhap-traffic-3-kich-ban.md`](02-thu-nhap-traffic-3-kich-ban.md) |
| 3 | Sơ đồ bộ máy và luồng công việc (Mermaid) | [`03-so-do-bo-may.md`](03-so-do-bo-may.md) |
| 4 | Tài liệu dự án cho người Lead, gồm phản biện và rủi ro | [`04-tai-lieu-du-an-cho-lead.md`](04-tai-lieu-du-an-cho-lead.md) |
| 5 | Đề xuất xin sàn 1.000 $ ngân sách quảng cáo | [`05-de-xuat-ngan-sach-1000usd.md`](05-de-xuat-ngan-sach-1000usd.md) |
| 6 | Nhà máy input–output từ phễu đến chốt sale (E5 + Hormozi) | [`06-nha-may-input-output.md`](06-nha-may-input-output.md), bản Word [`nha-may-input-output.docx`](nha-may-input-output.docx) |

## Cách dùng bảng tính

- Sheet `GiaDinh`: nơi duy nhất cần sửa. Ô chữ xanh là đầu vào; ô nền vàng là giả định quan trọng nhất.
- Sheet `KB_ThanTrong`, `KB_CoSo`, `KB_ThamVong`: phễu, ba dòng tiền, thu nhập Traffic và nhân sự theo từng tháng.
- Sheet `NhaMay`: nhập mục tiêu khách nạp mỗi tháng, tính ngược đầu vào và đầu ra của từng trạm.
- Sheet `TongHop`: so sánh 3 kịch bản, tính ngược phễu, độ nhạy theo mức chia cho Traffic và hai biểu đồ.
