---
title: "Worklog Tuần 5"
date: 2026-10-12
weight: 5
chapter: false
pre: " <b> 1.5. </b> "
---

### MỤC TIÊU TRONG WEEK 5:

- Tham gia hoàn thiện Proposal, problem statement và các luồng chính của website.
- Rà soát yêu cầu xác thực, phân quyền và truy cập dữ liệu cho các API dự báo.
- Ôn tập Lambda, S3, DynamoDB, AWS CLI và kiến trúc serverless để chuẩn bị cho giai đoạn triển khai.

### CÁC ĐẦU VIỆC CỦA WEEK 5:

| **Thứ** | **Công việc** | **Ngày bắt đầu** | **Ngày hoàn thành** | **Tài liệu tham khảo** |
|:---:|---|:---:|:---:|---|
| **2** | Rà soát các phần Proposal; làm rõ nội dung bảo mật, quản trị dữ liệu và vận hành thuộc phạm vi được giao.<br><br>**Nội dung học tập bổ trợ:** Tìm hiểu kiến trúc serverless và vòng đời thực thi AWS Lambda. | 12/10/2026 | 12/10/2026 | [CPAWS repository](https://github.com/CPAWS-AWS-FCAJ/CPAWS-commodity-forecasting) |
| **3** | Tìm hiểu luồng dữ liệu dự kiến; xác định ranh giới kiểm soát truy cập, nhu cầu lưu trữ thông tin xác thực và quyền giữa các dịch vụ AWS.<br><br>**Nội dung học tập bổ trợ:** Ôn tích hợp Lambda với S3: event notification, quyền truy cập và xử lý sự kiện. | 13/10/2026 | 13/10/2026 | [AWS IAM; Systems Manager Parameter Store](https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html | https://docs.aws.amazon.com/systems-manager/latest/userguide/what-is-systems-manager.html) |
| **4** | Tham gia buổi làm việc nhóm về Proposal, problem statement và luồng chính website; đóng góp ý kiến về xác thực, truy cập và bảo vệ dữ liệu.<br><br>**Nội dung học tập bổ trợ:** Tìm hiểu DynamoDB: table, partition key, sort key, read/write capacity và access pattern. | 14/10/2026 | 14/10/2026 | [Team meeting notes (14/10/2026); Proposal draft](https://github.com/CPAWS-AWS-FCAJ/CPAWS-commodity-forecasting) |
| **5** | Rà soát cách truy cập API dự báo dự kiến; tìm hiểu cách Cognito authorizer bảo vệ các endpoint của ứng dụng.<br><br>**Nội dung học tập bổ trợ:** Làm quen AWS CLI: profile, region, lệnh mô tả tài nguyên và nguyên tắc tránh thao tác nhầm môi trường. | 15/10/2026 | 15/10/2026 | [Amazon Cognito; API Gateway documentation](https://docs.aws.amazon.com/cognito/latest/developerguide/what-is-amazon-cognito.html | https://docs.aws.amazon.com/apigateway/latest/developerguide/welcome.html) |
| **6** | Tổng hợp góp ý được giao; kiểm tra tính nhất quán của các giả định bảo mật, lưu trữ và vận hành trong Proposal.<br><br>**Nội dung học tập bổ trợ:** Tổng hợp kiến thức Lambda/S3/DynamoDB và liên hệ với pipeline CPAWS. | 16/10/2026 | 16/10/2026 | [CPAWS repository; AWS Well-Architected](https://github.com/CPAWS-AWS-FCAJ/CPAWS-commodity-forecasting | https://docs.aws.amazon.com/wellarchitected/latest/framework/welcome.html) |

### THÀNH TỰU ĐẠT ĐƯỢC TRONG WEEK 5:

1. Tham gia buổi làm việc ngày 14/10 và đóng góp cho Proposal, problem statement, luồng website.
2. Làm rõ các yêu cầu xác thực, phân quyền API và bảo vệ thông tin xác thực trước khi bước vào giai đoạn kiến trúc.

