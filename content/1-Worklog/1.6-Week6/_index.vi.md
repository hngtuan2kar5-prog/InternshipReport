---
title: "Worklog Tuần 6"
date: 2026-10-19
weight: 6
chapter: false
pre: " <b> 1.6. </b> "
---

### MỤC TIÊU TRONG WEEK 6:

- Tham gia nghiên cứu kiến trúc CPAWS và thống nhất ranh giới các thành phần AWS.
- Rà soát quyền IAM cho Lambda, S3, DynamoDB và các thành phần phục vụ API.
- Tìm hiểu dịch vụ lưu trữ, cơ sở dữ liệu, caching và dự toán chi phí kiến trúc.

### CÁC ĐẦU VIỆC CỦA WEEK 6:

| **Thứ** | **Công việc** | **Ngày bắt đầu** | **Ngày hoàn thành** | **Tài liệu tham khảo** |
|:---:|---|:---:|:---:|---|
| **2** | Tham gia buổi nghiên cứu kiến trúc; rà soát các thành phần chính và thảo luận ranh giới danh tính, luồng dữ liệu và bảo mật.<br><br>**Nội dung học tập bổ trợ:** Tìm hiểu Amazon ElastiCache/Redis: use case caching, cluster và kết nối ứng dụng. | 19/10/2026 | 19/10/2026 | [Team meeting notes (19/10/2026); AWS Architecture Center](https://aws.amazon.com/architecture/) |
| **3** | Tìm hiểu IAM execution role và resource-based policy cho tác vụ thu thập theo lịch, xử lý dự báo và truy cập ứng dụng.<br><br>**Nội dung học tập bổ trợ:** Ôn networking nâng cao: VPC endpoint, PrivateLink, Peering và Transit Gateway. | 20/10/2026 | 20/10/2026 | [AWS Lambda permissions; IAM documentation](https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html) |
| **4** | Rà soát cách truy cập S3 và DynamoDB, gồm quyền tối thiểu để đọc dữ liệu nguồn và ghi bản ghi dự báo.<br><br>**Nội dung học tập bổ trợ:** Tìm hiểu CloudFormation và tư duy Infrastructure as Code; đọc cấu trúc template. | 21/10/2026 | 21/10/2026 | [Amazon S3 User Guide; DynamoDB Developer Guide](https://docs.aws.amazon.com/AmazonS3/latest/userguide/Welcome.html | https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Introduction.html) |
| **5** | Tham gia buổi làm việc nhóm hoàn thiện hướng kiến trúc và thảo luận giả định ngân sách ban đầu; rà soát vai trò dịch vụ lưu trữ và cơ sở dữ liệu.<br><br>**Nội dung học tập bổ trợ:** Ôn mô hình WordPress high availability với ALB, Auto Scaling, RDS và CloudFront ở mức kiến trúc. | 22/10/2026 | 22/10/2026 | [Team meeting notes (22/10/2026); AWS Pricing Calculator](https://calculator.aws/) |
| **6** | Tổng hợp ghi chú kiến trúc; liệt kê các vấn đề bảo mật, lưu trữ, khả năng chịu lỗi và chi phí cần làm rõ. Tìm hiểu thêm trường hợp sử dụng RDS và ElastiCache.<br><br>**Nội dung học tập bổ trợ:** Tổng hợp các nguyên tắc IaC, HA và networking có thể áp dụng khi đọc kiến trúc CPAWS. | 23/10/2026 | 23/10/2026 | [AWS Well-Architected; Amazon RDS documentation](https://docs.aws.amazon.com/wellarchitected/latest/framework/welcome.html | https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/Welcome.html) |

### THÀNH TỰU ĐẠT ĐƯỢC TRONG WEEK 6:

1. Tham gia hai mốc làm việc kiến trúc ngày 19/10 và 22/10; đóng góp rà soát ranh giới dịch vụ và các giả định vận hành.
2. Hệ thống hóa yêu cầu IAM, S3, DynamoDB và các yếu tố chi phí, bảo mật cần tiếp tục xử lý.

