---
title: "Worklog Tuần 8"
date: 2026-11-02
weight: 8
chapter: false
pre: " <b> 1.8. </b> "
---

### MỤC TIÊU TRONG WEEK 8:

- Tham gia buổi trình bày thiết kế dữ liệu và rà soát yêu cầu lưu trữ, truy cập.
- Phối hợp theo dõi pipeline thu thập giá theo thiết kế dữ liệu ngày 05/11.
- Tìm hiểu EventBridge, Lambda, S3, DynamoDB và CDK như các nội dung học tập bổ trợ.

### CÁC ĐẦU VIỆC CỦA WEEK 8:

| **Thứ** | **Công việc** | **Ngày bắt đầu** | **Ngày hoàn thành** | **Tài liệu tham khảo** |
|:---:|---|:---:|:---:|---|
| **2** | Tham gia buổi trình bày và thảo luận thiết kế dữ liệu; rà soát quyền sở hữu, vị trí lưu trữ và yêu cầu truy cập dưới góc độ bảo mật.<br><br>**Nội dung học tập bổ trợ:** Tìm hiểu AWS CDK: app, stack, construct và quy trình synth/deploy. | 02/11/2026 | 02/11/2026 | [Team meeting notes (02/11/2026); CPAWS data design](https://github.com/CPAWS-AWS-FCAJ/CPAWS-commodity-forecasting) |
| **3** | Rà soát cấu trúc dữ liệu S3, phân biệt các vùng raw, cleaned và serving; ghi nhận ranh giới truy cập cần thiết cho từng thành phần xử lý.<br><br>**Nội dung học tập bổ trợ:** Ôn các mô hình triển khai ECS, ALB và API Gateway trong kiến trúc serverless/container. | 03/11/2026 | 03/11/2026 | [Amazon S3 User Guide](https://docs.aws.amazon.com/AmazonS3/latest/userguide/Welcome.html) |
| **4** | Tìm hiểu EventBridge Scheduler và quyền thực thi Lambda; rà soát cách tác vụ theo lịch gọi hàm ingestion và truy cập tài nguyên cần thiết.<br><br>**Nội dung học tập bổ trợ:** Tìm hiểu Nested Stacks và cách chia nhỏ hạ tầng thành các thành phần có thể quản lý. | 04/11/2026 | 04/11/2026 | [Amazon EventBridge documentation; Lambda permissions](https://docs.aws.amazon.com/eventbridge/latest/userguide/eb-what-is.html | https://docs.aws.amazon.com/lambda/latest/dg/welcome.html) |
| **5** | Tham gia buổi làm việc nhóm xây dựng pipeline thu thập giá theo thiết kế dữ liệu; theo dõi luồng ingestion đến lưu trữ và yêu cầu truy cập liên quan.<br><br>**Nội dung học tập bổ trợ:** Ôn kiến trúc three-tier: presentation, application và data layer; xem xét ranh giới mạng/quyền. | 05/11/2026 | 05/11/2026 | [Team meeting notes (05/11/2026); CPAWS repository](https://github.com/CPAWS-AWS-FCAJ/CPAWS-commodity-forecasting) |
| **6** | Rà soát ghi chú pipeline; liệt kê các kiểm tra vận hành về ingestion, quyền lưu trữ và khả năng quan sát lỗi. Tìm hiểu CDK cơ bản như nội dung IaC bổ trợ.<br><br>**Nội dung học tập bổ trợ:** Tổng hợp ghi chú CDK/IaC và liên hệ cách quản lý hạ tầng CPAWS bằng code. | 06/11/2026 | 06/11/2026 | [AWS Lambda; AWS CDK documentation](https://docs.aws.amazon.com/lambda/latest/dg/welcome.html | https://docs.aws.amazon.com/cdk/v2/guide/home.html) |

### THÀNH TỰU ĐẠT ĐƯỢC TRONG WEEK 8:

1. Theo sát mốc thiết kế dữ liệu ngày 02/11 và hoạt động xây dựng pipeline thu thập giá ngày 05/11.
2. Rà soát cấu trúc S3, lịch chạy EventBridge, quyền Lambda và các điểm kiểm tra bảo mật/vận hành của pipeline.

