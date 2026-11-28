---
title: "Worklog Tuần 10"
date: 2026-11-16
weight: 10
chapter: false
pre: " <b> 1.10. </b> "
---

### MỤC TIÊU TRONG WEEK 10:

- Tham gia hoàn thiện kết quả đánh giá và chuẩn bị tài khoản grader ngày 16/11.
- Lập dự toán AWS Pricing Calculator cho hai kịch bản 30 và 500 người dùng tại Singapore.
- Thực hiện thay đổi Cognito self-sign-up theo ADR-0014 và kiểm thử; tiếp tục rà soát PR/IAM.

### CÁC ĐẦU VIỆC CỦA WEEK 10:

| **Thứ** | **Công việc** | **Ngày bắt đầu** | **Ngày hoàn thành** | **Tài liệu tham khảo** |
|:---:|---|:---:|:---:|---|
| **2** | Tham gia buổi làm việc hoàn thiện kết quả đánh giá và chuẩn bị tài khoản grader; rà soát yêu cầu danh tính và truy cập phục vụ đánh giá, demo.<br><br>**Nội dung học tập bổ trợ:** Tìm hiểu AWS SAM và cấu trúc template cho ứng dụng serverless. | 16/11/2026 | 16/11/2026 | [Team meeting notes (16/11/2026); CPAWS evaluation materials](https://github.com/CPAWS-AWS-FCAJ/CPAWS-commodity-forecasting) |
| **3** | Tạo dự toán AWS Pricing Calculator Scenario A cho 30 người dùng tại ap-southeast-1; rà soát giả định dịch vụ và thông số sử dụng.<br><br>**Nội dung học tập bổ trợ:** Ôn quy trình phát triển API serverless: Lambda handler, API Gateway, IAM role và biến môi trường. | 17/11/2026 | 17/11/2026 | [AWS Pricing Calculator](https://calculator.aws/) |
| **4** | Tạo/rà soát Scenario B cho 500 người dùng, so sánh giả định với Scenario A và chuẩn bị link estimate public cùng ảnh chụp console theo yêu cầu Workshop.<br><br>**Nội dung học tập bổ trợ:** Tìm hiểu SageMaker ở mức tổng quan: training job, model artifact, endpoint và chi phí. | 18/11/2026 | 18/11/2026 | [AWS Pricing Calculator; team cost-estimation notes](https://calculator.aws/) |
| **5** | Thực hiện thay đổi Cognito self-sign-up theo ADR-0014 trên nhánh development; chạy kiểm thử tập trung cho hạ tầng xác thực và rà soát kết quả trước khi đề xuất triển khai.<br><br>**Nội dung học tập bổ trợ:** Ôn quản lý danh tính với Cognito: User Pool, app client, hosted UI và xác minh email. | 19/11/2026 | 19/11/2026 | [CPAWS repository; ADR-0014; pytest auth test](https://github.com/CPAWS-AWS-FCAJ/CPAWS-commodity-forecasting) |
| **6** | Rà soát trạng thái thay đổi Cognito, yêu cầu review pull request và điều kiện triển khai; ghi nhận việc đưa lên production phụ thuộc phê duyệt và quy trình release đã thống nhất.<br><br>**Nội dung học tập bổ trợ:** Tổng hợp nội dung serverless/ML/identity; ưu tiên các kiến thức liên quan đến nhiệm vụ CPAWS. | 20/11/2026 | 20/11/2026 | [CPAWS repository; ADR-0014; IAM governance notes](https://github.com/CPAWS-AWS-FCAJ/CPAWS-commodity-forecasting) |

### THÀNH TỰU ĐẠT ĐƯỢC TRONG WEEK 10:

1. Tham gia hoàn thiện kết quả đánh giá và chuẩn bị tài khoản grader ngày 16/11.
2. Chuẩn bị hai kịch bản dự toán AWS Pricing Calculator: 30 người dùng và 500 người dùng tại Singapore.
3. Thực hiện thay đổi Cognito self-sign-up theo ADR-0014 và chạy kiểm thử hạ tầng xác thực; không đồng nhất kiểm thử nhánh với triển khai production.

