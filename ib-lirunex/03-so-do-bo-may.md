# Sơ đồ bộ máy và luồng công việc

## Luồng khách hàng

```mermaid
flowchart LR
    T["TRAFFIC<br/>Chạy quảng cáo, tạo lead mỗi ngày"]
    S["SETTER<br/>Liên hệ, lọc, đặt lịch tư vấn"]
    C["CLOSER<br/>Tư vấn, mở tài khoản, nạp lần đầu"]
    O["ONBOARDING<br/>Hướng dẫn 14 ngày đầu"]
    R["CHĂM SÓC SAU NẠP<br/>Giữ khách giao dịch, nạp thêm"]
    N["NUÔI DƯỠNG<br/>Nhóm Zalo/Telegram, nội dung"]

    T -->|"Lead có SĐT/Zalo + nguồn quảng cáo, vào CRM"| S
    S -->|"Lead đạt chuẩn + lịch hẹn đã xác nhận"| C
    S -.->|"Chưa đủ điều kiện"| N
    N -.->|"Quan tâm lại"| S
    C -->|"Tài khoản dưới mã IB + nạp lần đầu đã ghi nhận"| O
    C -.->|"Chưa chốt sau 3 lần hẹn"| N
    O -->|"Khách có 5 lệnh đầu tiên, biết quản lý rủi ro"| R
    R -.->|"Phản hồi chất lượng khách theo nguồn"| T
```

## Sơ đồ tổ chức

```mermaid
flowchart TD
    L["LEAD DỰ ÁN (bạn)<br/>Số liệu, chia hoa hồng, làm việc với sàn"]
    P["ĐỐI TÁC TRAFFIC<br/>28$/lot trên khách của mình"]
    S["SETTER<br/>khởi điểm 1 người"]
    C["CLOSER<br/>khởi điểm 1 người"]
    O["ONBOARDING / CSKH<br/>khởi điểm 1 người, có thể kiêm Closer"]
    B["SÀN LIRUNEX<br/>Mã IB, báo cáo lot, ngân sách thử"]

    L --- P
    L --> S
    L --> C
    L --> O
    L --- B
```

## Trách nhiệm từng vai

| Vai | Làm gì | Bàn giao cho | Điều kiện tính là xong | Chỉ số chịu trách nhiệm |
|---|---|---|---|---|
| **Traffic** | Lên nội dung và chạy quảng cáo; quản lý tài khoản quảng cáo dự phòng; gắn mã nguồn cho từng lead | Setter | Lead nằm trong CRM, có số điện thoại hoặc Zalo liên hệ được, có ghi nguồn và mẫu quảng cáo | Số lead/ngày, chi phí mỗi lead, tỷ lệ lead đạt chuẩn theo từng mẫu quảng cáo |
| **Setter** | Liên hệ lead trong 5–15 phút; hỏi 4 câu lọc (đã giao dịch chưa, vốn dự kiến, mục tiêu, thời gian); đặt lịch tư vấn; theo đuổi tối đa 5 lần trong 7 ngày | Closer | Lead trả lời đủ 4 câu lọc, vốn dự kiến từ mức sàn dự án đặt ra, lịch hẹn đã được khách xác nhận | Tốc độ phản hồi, tỷ lệ liên hệ được, tỷ lệ lead đạt chuẩn, tỷ lệ khách đến đúng hẹn |
| **Closer** | Tư vấn 1–1; giải thích sản phẩm và rủi ro; hỗ trợ mở tài khoản, xác minh danh tính, nạp lần đầu | Onboarding | Tài khoản nằm dưới đúng mã IB, đã xác minh, tiền nạp lần đầu đã ghi nhận trên cổng IB | Tỷ lệ lead đạt chuẩn → mở tài khoản, tỷ lệ mở tài khoản → nạp, deposit trung bình |
| **Onboarding** | Trong 14 ngày đầu: cài nền tảng, hướng dẫn đặt lệnh, khối lượng phù hợp vốn, cắt lỗ; thêm khách vào nhóm chăm sóc | Chăm sóc sau nạp | Khách tự đặt được 5 lệnh, có cắt lỗ, đã vào nhóm, đã có lịch chăm sóc định kỳ | Tỷ lệ khách nạp có giao dịch trong 7 ngày, tỷ lệ còn hoạt động sau 30 ngày |
| **Chăm sóc sau nạp** (Onboarding kiêm lúc đầu) | Liên hệ định kỳ hằng tuần; xử lý nạp rút; nhận diện khách sắp rời bỏ; gợi ý nạp thêm khi phù hợp | Phản hồi về Traffic và Lead | Không có điểm kết thúc; khách ngừng giao dịch 30 ngày thì chuyển sang danh sách kích hoạt lại | Tỷ lệ rời bỏ mỗi tháng, lot mỗi khách hoạt động, tỷ lệ nạp thêm |
| **Lead dự án** | Đối soát lot và hoa hồng với sàn; trả hoa hồng; họp số liệu hằng tuần; quyết định tăng, giữ hay dừng ngân sách | Sàn, đối tác Traffic | Báo cáo tuần và đối soát tháng được các bên xác nhận | Lot/tháng, dự án giữ lại, số tháng hoàn vốn mỗi khách |

## Quy tắc bàn giao

- Mọi lần bàn giao đều ghi trên CRM với thời điểm và người nhận. Việc chưa ghi coi như chưa bàn giao.
- Lead quá 15 phút chưa ai liên hệ thì tự động báo cho Lead dự án.
- Lead bị Closer trả lại phải kèm lý do, để Setter và Traffic sửa tiêu chí lọc và mẫu quảng cáo.
- Team không cầm tiền của khách, không giao dịch hộ, không cam kết lợi nhuận. Vi phạm là dừng hợp tác.
