# Nhà máy input–output: từ phễu đến chốt sale

> Tài liệu này ghép ba nguồn: cuốn E5 bạn gửi (Khảo sát → Thiết kế → Đo lường → Nâng cấp → Mở rộng), mô hình của Alex Hormozi, và mô hình tài chính của dự án. Phần Hormozi tôi viết theo các sách đã xuất bản của ông ($100M Offers, $100M Leads), không phải từ file bạn gửi. Các ngưỡng cho ngành IB là ước lượng của tôi; số liệu lấy từ kịch bản Cơ sở trong `mo-hinh-ib-lirunex.xlsx`, sheet `NhaMay`.

## 1. Nhà máy vận hành theo 5 quy tắc

1. **Mỗi trạm có một đầu vào, một đầu ra, một người chịu trách nhiệm và một ngưỡng tối thiểu.** Đầu ra của trạm trước là đầu vào của trạm sau.
2. **Dựng từ cuối dây chuyền lên.** E5 dựng theo thứ tự: offer → luận đề → ý tưởng lớn → phần mở đầu → lập luận. Quảng cáo làm sau cùng.
3. **Mỗi tuần chỉ sửa một điểm nghẽn.** Theo E5: nếu nhiều trạm dưới ngưỡng, sửa trạm nằm sớm nhất; nếu không trạm nào dưới ngưỡng, sửa trạm có tỷ lệ thấp nhất.
4. **Test thứ "gào thét", không test thứ "thì thầm".** Đổi offer, ý tưởng, kịch bản; đừng đổi màu nút. Mỗi lần một yếu tố.
5. **Khách hàng là tài sản đầu tư.** Mở tài khoản là miễn phí nên giao dịch đầu tiên không có doanh thu. Theo cách chia của E5, IB mặc định ở Mức 3 "nhà đầu tư khách hàng": phải biết giá trị trọn đời, thời gian hòa vốn và vốn dự trữ trước khi tăng chi.

## 2. Dây chuyền

```mermaid
flowchart LR
    A["Trạm 0-2<br/>Khảo sát, Offer, Thông điệp"] --> B["Trạm 3<br/>Quảng cáo + trang thu lead"]
    B -->|Lead| C["Trạm 4<br/>Setter"]
    C -->|Lead đạt chuẩn có lịch hẹn| D["Trạm 5<br/>Closer"]
    D -->|Khách nạp lần đầu| E["Trạm 6<br/>Onboarding 14 ngày"]
    E -->|Khách có giao dịch| F["Trạm 8<br/>Chăm sóc, nạp thêm"]
    C -.->|Chưa đạt| G["Trạm 7<br/>Chăm sóc người chưa nạp"]
    D -.->|Chưa nạp| G
    G -.-> C
    F -.->|Số liệu theo nguồn| H["Trạm 9<br/>Đo lường, mở rộng"]
    H -.-> B
```

## 3. Bảng input–output cho mục tiêu 20 khách nạp mới mỗi tháng

| Trạm | Người chịu trách nhiệm | Đầu vào mỗi tháng | Tỷ lệ | Đầu ra mỗi tháng | Mỗi ngày |
|---|---|---:|---:|---:|---:|
| Quảng cáo | Traffic | 4.000 $ | CPL 6 $ | 667 lead | 22 lead |
| Setter | Setter | 667 lead | 30% | 200 lead đạt chuẩn có lịch hẹn | 6–7 |
| Closer, tư vấn | Closer | 200 lead đạt chuẩn | 25% | 50 tài khoản mở | 1–2 |
| Closer, nạp tiền | Closer | 50 tài khoản | 40% | 20 khách nạp, 12.000 $ tiền nạp | 0,7 |
| Onboarding | Onboarding | 20 khách nạp | hệ số 0,6 | 86 lot trong tháng đầu | 3 lot |
| Chăm sóc sau nạp | Onboarding/CSKH | 20 khách nạp | giữ 75%/tháng | 518 lot trọn đời | – |

Giữ đều mức này khoảng 6–8 tháng thì nhà máy ra khoảng 518 lot/tháng: Traffic nhận 8.300 $, team nhận 2.600 $ theo lot, còn 3.600 $ cho lương cứng, công cụ và dự án. Đổi mục tiêu ở ô C4 sheet `NhaMay` thì mọi dòng tính lại.

## 4. Từng trạm

### Trạm 0 – Khảo sát (làm một lần, cập nhật mỗi quý)

- **Đầu vào:** 20–30 cuộc trò chuyện với người đang giao dịch vàng; quảng cáo và phễu của 5–7 đối thủ.
- **Việc làm theo E5:**
  - Phân tích W.E.B.: khách muốn gì, đang cảm thấy gì, tin gì về sàn, về môi giới, về chính họ.
  - Phân tích đối thủ 11 điểm: móc thu hút, lời hứa, cơ chế, bằng chứng, giá và điều khoản, bonus, đảo ngược rủi ro.
  - Xác định vị trí thị trường trên Phổ mức độ tiếp xúc với lời hứa và tầng nhận thức sẽ nhắm.
- **Đầu ra:** một trang chân dung khách, bảng so sánh đối thủ, một tầng nhận thức được chọn.
- **Nhận định của tôi:** thị trường vàng Việt Nam đã nghe quá nhiều lời hứa lợi nhuận, tức đang ở giai đoạn cuối của phổ. Ở giai đoạn này lời hứa to hơn không còn tác dụng; thứ còn hiệu quả là cơ chế khác biệt và thông điệp xoay quanh chính khách hàng.

### Trạm 1 – Offer

- **Đầu vào:** kết quả Trạm 0.
- **Việc làm theo E5:** offer mới là thứ bạn bán, không phải tài khoản. Liệt kê từng hạng mục bàn giao kèm tính năng, lý do và ba tầng lợi ích (chức năng, cụ thể hóa, cảm xúc); thêm bonus lấp chỗ trống; thêm đảo ngược rủi ro.
- **Bổ sung từ Hormozi:** chấm offer bằng phương trình giá trị.

  | Yếu tố | Hướng | Áp vào offer IB |
  |---|---|---|
  | Kết quả mơ ước | tăng | Giao dịch vàng có kỷ luật, giữ được tài khoản qua 30 ngày đầu |
  | Khả năng đạt được (cảm nhận) | tăng | Nhật ký lệnh thật, video hướng dẫn, người hỗ trợ có tên có mặt |
  | Thời gian chờ | giảm | Mở tài khoản và đặt lệnh đầu tiên trong 24 giờ |
  | Công sức bỏ ra | giảm | Cài đặt 1–1, checklist khối lượng lệnh, mẫu kế hoạch có sẵn |

- **Offer mẫu để test:** "Lộ trình 14 ngày giao dịch vàng có kỷ luật" gồm cài đặt 1–1, bảng tính khối lượng lệnh theo vốn, quy tắc rủi ro tối đa 1% mỗi lệnh, nhận định vàng hằng ngày, nhóm hỗ trợ. Đảo ngược rủi ro: tập trên tài khoản demo trước khi nạp.
- **Đầu ra:** phiếu offer một trang.
- **Ngưỡng:** khách nói lại được offer trong một câu sau khi nghe một lần.

### Trạm 2 – Thông điệp

- **Đầu vào:** offer.
- **Việc làm theo E5:**
  - Viết luận đề: điều duy nhất khách phải tin trước khi nghe offer. Ví dụ để test: "Người mới cháy tài khoản vàng vì thiếu quy tắc khối lượng lệnh chứ không phải vì thiếu tín hiệu."
  - Ý tưởng lớn = lời hứa chính chạm cảm xúc + cơ chế độc đáo + yếu tố gây tò mò. Cơ chế ở đây là quy tắc 1% và lộ trình 14 ngày.
  - 75% thông điệp dành cho giáo dục để khách chấp nhận luận đề, 25% cuối mới trình bày offer.
  - Mỗi niềm tin cần có = 1 khẳng định + 2 bằng chứng + 3 tầng lợi ích.
- **Đầu ra:** 1 luận đề, 3–5 ý tưởng lớn, chuỗi 4 video ngắn hoặc 1 bài dài.
- **Ngưỡng:** tiêu đề đạt ít nhất 3 trên 4 tiêu chí 4U (hữu ích, độc đáo, cực kỳ cụ thể, cấp bách).

### Trạm 3 – Quảng cáo và trang thu lead

- **Đầu vào:** ngân sách, 4–6 mẫu quảng cáo từ các ý tưởng lớn.
- **Việc làm theo E5:** marketing hai bước thực thụ: không tặng quà để đổi thông tin, mà đưa mẩu đầu tiên của thông điệp và mời người quan tâm để lại liên hệ để xem tiếp. Trang chỉ có một mục đích.
- **Bổ sung từ Hormozi:** quảng cáo trả phí chỉ là một trong bốn cách kiếm lead; ba cách còn lại là liên hệ người quen, liên hệ người lạ và đăng nội dung miễn phí. Chạy nội dung miễn phí song song để lead không về 0 khi tài khoản quảng cáo bị khóa.
- **Đầu ra:** lead trong CRM, có nguồn và mẫu quảng cáo.
- **Ngưỡng:**

  | Chỉ số | Ngưỡng | Nguồn |
  |---|---:|---|
  | Tỷ lệ để lại thông tin trên trang | từ 20% | E5 |
  | CPL để Traffic hòa vốn trọn đời | tối đa 12,4 $ | mô hình |
  | CPL mục tiêu | 4–6 $ | mô hình |

- **Dưới ngưỡng thì sửa theo thứ tự:** tiêu đề → ý tưởng lớn → bố cục → thêm bằng chứng.

### Trạm 4 – Setter

- **Đầu vào:** lead mới, khoảng 22 mỗi ngày.
- **Việc làm:** liên hệ, hỏi 4 câu lọc, đặt lịch, gửi trước 1 video của chuỗi thông điệp để khách đến buổi tư vấn đã chấp nhận luận đề.
- **Bổ sung từ Hormozi:** tốc độ phản hồi là đòn bẩy lớn nhất của trạm này; chốt giờ hẹn ngay trong cuộc trò chuyện và nhắc lịch trước giờ hẹn.
- **Đầu ra:** lead đạt chuẩn có lịch hẹn đã xác nhận, 6–7 mỗi ngày.
- **Ngưỡng (ước lượng):** phản hồi trong 15 phút; liên hệ được từ 60%; đạt chuẩn từ 30% số lead; đến hẹn từ 60%.

### Trạm 5 – Closer

- **Đầu vào:** lead đạt chuẩn đúng hẹn.
- **Việc làm:** dùng khung CLOSER của Hormozi, đặt trên nền thông điệp E5.

  | Bước | Việc của Closer |
  |---|---|
  | C – Làm rõ | Hỏi vì sao hôm nay họ nhận cuộc gọi này |
  | L – Gọi tên vấn đề | Nhắc lại vấn đề bằng lời của họ, gắn với luận đề |
  | O – Điểm lại trải nghiệm cũ | Họ đã thử gì, mất gì, vì sao chưa được |
  | S – Trình bày đích đến | Nói về kết quả họ muốn, gọn trong ba ý; chưa nói tính năng |
  | E – Giải tỏa băn khoăn | Tiền, thời gian, người quyết định, độ tin cậy của sàn |
  | R – Củng cố quyết định | Chốt bước tiếp theo ngay: mở tài khoản, hẹn giờ onboarding |

- **Đầu ra:** tài khoản mở dưới mã IB, rồi khách nạp lần đầu.
- **Ngưỡng (ước lượng):** mở tài khoản từ 25% số lead đạt chuẩn; nạp từ 40% số tài khoản; deposit trung bình từ 600 $.
- **Dưới ngưỡng thì sửa theo thứ tự:** offer → phần mở đầu cuộc gọi → cách trình bày → bằng chứng.

### Trạm 6 – Onboarding 14 ngày

- **Đầu vào:** khách nạp mới.
- **Việc làm theo E5:** đây là "sản phẩm front-end": phải giao đúng lời hứa, vượt kỳ vọng và gieo mầm cho bước sau. Trong IB không có upsell để bán; thứ tương đương là kích hoạt giao dịch và nạp thêm khi khách đã giữ được kỷ luật.
- **Đầu ra:** khách tự đặt 5 lệnh có cắt lỗ.
- **Ngưỡng (ước lượng):** từ 80% khách có lệnh trong 7 ngày; từ 75% còn hoạt động sau 30 ngày.

### Trạm 7 – Chăm sóc người chưa nạp

Bốn giai đoạn của E5, đổi cho hợp ngành:

| Giai đoạn | Thời lượng | Mục tiêu | Nội dung |
|---|---|---|---|
| 1. Xem thông điệp | đến khi xem hết | Khách xem đủ chuỗi video | Mỗi tin nhắn một móc thu hút khác; gửi theo việc họ đã xem tới đâu |
| 2. Phản hồi offer | 2–3 ngày | Đặt lịch tư vấn | Lợi ích lớn nhất, lợi ích thứ hai, rồi cái giá của việc tiếp tục giao dịch không có quy tắc |
| 3. Tăng sức hút offer | 2–3 ngày | Nâng giá trị | Thêm một bonus mỗi ngày: bảng tính khối lượng, buổi hỏi đáp |
| 4. Xếp chuỗi offer | trên 14 ngày | Giữ liên lạc | Hạ bậc cam kết: tài khoản demo có hướng dẫn, nhóm đọc nhận định |

### Trạm 8 – Chăm sóc sau nạp

- **Việc làm theo E5:** lợi nhuận nằm ở back-end. Chấm điểm RFM mỗi tháng và tìm cách tăng.

  | Chỉ số | Định nghĩa cho IB |
  |---|---|
  | R – Gần đây | % khách có giao dịch trong 30 ngày qua |
  | F – Tần suất | % khách giao dịch từ 3 tuần trong 4 tuần gần nhất |
  | M – Giá trị | % khách có tổng nạp từ 1.000 $ |

- **Đầu ra:** tỷ lệ rời bỏ dưới 25%/tháng. Đây là con số ảnh hưởng mạnh nhất tới mô hình.

### Trạm 9 – Đo lường và mở rộng

- **Kinh tế của nhà máy (kịch bản Cơ sở):**

  | Chỉ số | Giá trị | Ý nghĩa |
  |---|---:|---|
  | Chi phí mỗi khách nạp | 200 $ | |
  | Hoa hồng trọn đời mỗi khách, cả dự án | 726 $ | 3,6 lần chi phí; qua ngưỡng 3 lần của Hormozi |
  | Traffic thu trọn đời mỗi khách (16 $/lot) | 415 $ | 2,1 lần; chưa qua ngưỡng |
  | Hoa hồng 30 ngày đầu mỗi khách, cả dự án | 121 $ | 0,6 lần chi phí; Hormozi cần 2 lần để khách tự trả tiền giành khách kế tiếp |
  | Thời gian Traffic thu hồi chi phí | 2,7 tháng | |
  | Vốn quảng cáo cần dự trữ cho 20 khách/tháng | 12.000 $ | 3 tháng ngân sách; sàn gánh 3.000 $, Traffic 9.000 $ |

- **Kết luận từ bảng trên:** nhà máy có lãi trên từng khách nhưng thu tiền chậm, nên tăng trưởng bị chặn bởi vốn chứ không phải bởi nhu cầu. 1.000 $ mỗi tháng của sàn nuôi được khoảng 5 khách nạp mỗi tháng; mức 20 khách cần thêm 3.000 $ mỗi tháng từ Traffic.
- **Mở rộng theo B.A.C.O. của E5:** tăng Ngân sách trước; chạm trần hoặc vượt chi phí tối đa cho phép thì thêm Tệp khách; rồi thêm Kênh; cuối cùng mới thêm Offer. E5 khuyên nhân đôi ngân sách mỗi 3 ngày; với IB tôi khuyên mỗi 1–2 tuần, vì từ lead đến nạp tiền mất nhiều ngày.
- **Điều kiện tăng ngân sách:** CPL trong ngưỡng, Setter vẫn phản hồi trong 15 phút, tỷ lệ lead đạt chuẩn không tụt.

## 5. Những thứ trong E5 và Hormozi không đưa vào

- **Lời hứa lớn về kết quả tài chính.** E5 yêu cầu lời hứa không lớn hơn bằng chứng; với giao dịch đòn bẩy, không có bằng chứng nào đỡ được lời hứa lợi nhuận. Lời hứa của dự án dừng ở quy trình và kỷ luật.
- **Cam kết kết quả và hoàn tiền.** Không cam kết lợi nhuận, không bù lỗ. Phần đảo ngược rủi ro chỉ áp cho dịch vụ: tập demo trước, hỗ trợ đến khi đặt được lệnh.
- **Khan hiếm và hạn chót giả.** Chỉ dùng giới hạn thật, ví dụ số suất onboarding 1–1 mỗi tuần.
- **Câu từ chối mang tính hạ thấp và gói tự động gia hạn.** Không hợp với sản phẩm có rủi ro mất vốn.
- **Ngưỡng ROI 60% và công thức biên an toàn chi phí mỗi click của E5.** Hai công thức này dựa trên giá bán sản phẩm; mở tài khoản không có giá, nên tôi thay bằng CPL tối đa và thời gian thu hồi chi phí.

## 6. Nhịp vận hành

| Nhịp | Việc | Người |
|---|---|---|
| Hằng ngày | Ghi đầu vào và đầu ra của từng trạm vào CRM | Từng vai |
| Hằng tuần | So từng trạm với ngưỡng, chọn một điểm nghẽn, chọn một phép thử | Lead |
| Hằng tháng | Chấm RFM, cập nhật số thật vào sheet `GiaDinh`, quyết định ngân sách | Lead + Traffic |
| Hằng quý | Làm lại Trạm 0 | Lead |
