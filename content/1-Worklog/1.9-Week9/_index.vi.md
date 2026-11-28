---
title: "Worklog Tuần 9"
date: 2026-11-09
weight: 9
chapter: false
pre: " <b> 1.9. </b> "
---

### MỤC TIÊU TRONG WEEK 9:

- Tham gia so sánh, đánh giá mô hình và theo dõi quyết định chọn mô hình production.
- Thực hiện đầu việc Cost Anomaly Detection ngày 11/11 và rà soát quản trị chi phí.
- Phối hợp theo dõi Predict Lambda ngày 12/11; ôn tập CloudWatch, monitoring và CI/CD.

### CÁC ĐẦU VIỆC CỦA WEEK 9:

| **Thứ** | **Công việc** | **Ngày bắt đầu** | **Ngày hoàn thành** | **Tài liệu tham khảo** |
|:---:|---|:---:|:---:|---|
| **2** | Tham gia buổi họp so sánh, đánh giá mô hình; rà soát ảnh hưởng của quyết định mô hình đến luồng dữ liệu production và trách nhiệm vận hành nền tảng.<br><br>**Nội dung học tập bổ trợ:** Tìm hiểu tích hợp frontend với API Gateway, Lambda và DynamoDB; xem xét request/response và quyền truy cập. | 09/11/2026 | 09/11/2026 | [Team meeting notes (09/11/2026); model evaluation materials](https://github.com/CPAWS-AWS-FCAJ/CPAWS-commodity-forecasting) |
| **3** | Tìm hiểu AWS Cost Anomaly Detection và rà soát phương án giám sát chi phí môi trường development, gồm phạm vi monitor và ngưỡng cảnh báo.<br><br>**Nội dung học tập bổ trợ:** Ôn CI/CD cho ứng dụng serverless: source, build, deploy và kiểm soát thay đổi. | 10/11/2026 | 10/11/2026 | [AWS Cost Anomaly Detection documentation](https://docs.aws.amazon.com/cost-management/latest/userguide/manage-ad.html) |
| **4** | Thực hiện đầu việc quản trị Cost Anomaly Detection; rà soát cấu hình monitor hằng ngày và ngưỡng cảnh báo được ghi nhận trong thay đổi dự án (PR #114, commit 25ae332).<br><br>**Nội dung học tập bổ trợ:** Tìm hiểu CloudWatch metrics, logs, alarms và X-Ray tracing; phân biệt monitoring và tracing. | 11/11/2026 | 11/11/2026 | [CPAWS PR #114; commit 25ae332; AWS Cost Anomaly Detection](https://docs.aws.amazon.com/cost-management/latest/userguide/manage-ad.html) |
| **5** | Tham gia buổi làm việc chọn mô hình và xây dựng Predict Lambda; rà soát quyền và tương tác dịch vụ liên quan đến luồng thực thi dự báo.<br><br>**Nội dung học tập bổ trợ:** Ôn quy trình kiểm thử API, xác thực request và xử lý lỗi dịch vụ. | 12/11/2026 | 12/11/2026 | [Team meeting notes (12/11/2026); AWS Lambda and IAM documentation](https://docs.aws.amazon.com/lambda/latest/dg/welcome.html | https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html) |
| **6** | Tổng hợp ghi chú quản trị chi phí; ôn tập monitoring gồm CloudWatch metrics, logs, alarms và khả năng quan sát vận hành.<br><br>**Nội dung học tập bổ trợ:** Tổng hợp các điểm monitoring, logging và access control cần lưu ý cho hệ thống CPAWS. | 13/11/2026 | 13/11/2026 | [Amazon CloudWatch documentation](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/WhatIsCloudWatch.html) |

### THÀNH TỰU ĐẠT ĐƯỢC TRONG WEEK 9:

1. Tham gia mốc đánh giá mô hình ngày 09/11 và theo dõi công việc chọn mô hình/Predict Lambda ngày 12/11.
2. Thực hiện đầu việc Cost Anomaly Detection được ghi nhận tại PR #114, commit 25ae332; củng cố nội dung giám sát chi phí và vận hành.

