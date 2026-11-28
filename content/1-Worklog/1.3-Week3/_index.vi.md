---
title: "Worklog Tuần 3"
date: 2026-09-28
weight: 3
chapter: false
pre: " <b> 1.3. </b> "
---

### MỤC TIÊU TRONG WEEK 3:

- Tham gia hoàn thiện ý tưởng CPAWS và xác định các tính năng chính của hệ thống dự báo giá hàng hóa.
- Tìm hiểu nguồn dữ liệu giá, quy trình thu thập, làm sạch, lưu trữ và cung cấp dữ liệu.
- Ôn tập EC2, S3, Shared Responsibility Model và các khái niệm bảo mật liên quan.

### CÁC ĐẦU VIỆC CỦA WEEK 3:

| **Thứ** | **Công việc** | **Ngày bắt đầu** | **Ngày hoàn thành** | **Tài liệu tham khảo** |
|:---:|---|:---:|:---:|---|
| **2** | Rà soát bài toán dự báo giá hàng hóa được đề xuất; liệt kê yêu cầu ban đầu về dữ liệu, kiểm soát truy cập và vận hành.<br><br>**Nội dung học tập bổ trợ:** Tìm hiểu vòng đời EC2 instance, trạng thái, AMI và các thao tác quản trị cơ bản. | 28/09/2026 | 28/09/2026 | [Team project notes; AWS Well-Architected](https://docs.aws.amazon.com/wellarchitected/latest/framework/welcome.html) |
| **3** | Tham gia buổi họp nhóm chốt ý tưởng và thảo luận các tính năng bổ sung. Ghi lại phạm vi bài toán đã thống nhất và các nội dung cần nghiên cứu tiếp.<br><br>**Nội dung học tập bổ trợ:** Ôn các nội dung triển khai ứng dụng trên EC2: Linux, Windows, LAMP và Node.js. | 29/09/2026 | 29/09/2026 | [Team meeting notes (29/09/2026)](https://github.com/CPAWS-AWS-FCAJ/CPAWS-commodity-forecasting) |
| **4** | Tìm hiểu các nguồn dữ liệu giá hàng hóa công khai, gồm EIA và các mã công cụ trên Yahoo Finance; ghi nhận tần suất cập nhật, mã dữ liệu và giới hạn nguồn.<br><br>**Nội dung học tập bổ trợ:** Học S3, Storage Gateway và các lớp lưu trữ; liên hệ yêu cầu bảo vệ dữ liệu. | 30/09/2026 | 30/09/2026 | [EIA Open Data API](https://www.eia.gov/opendata/documentation.php) |
| **5** | Tìm hiểu vòng đời dữ liệu từ thu thập, kiểm tra hợp lệ đến lưu trữ dữ liệu đã làm sạch và cung cấp cho ứng dụng. Ôn tập bucket/object và quyền truy cập S3.<br><br>**Nội dung học tập bổ trợ:** Ôn Shared Responsibility Model, IAM và các khái niệm bảo mật nền tảng. | 01/10/2026 | 01/10/2026 | [Amazon S3 User Guide](https://docs.aws.amazon.com/AmazonS3/latest/userguide/Welcome.html) |
| **6** | Tổng hợp phạm vi dự án ban đầu; xác định trách nhiệm bảo mật liên quan thông tin xác thực nguồn dữ liệu, lưu trữ và truy cập giữa các dịch vụ.<br><br>**Nội dung học tập bổ trợ:** Tổng hợp nội dung EC2/S3 và ghi chú các bước troubleshooting thường gặp. | 02/10/2026 | 02/10/2026 | [AWS Well-Architected Security Pillar; project notes](https://docs.aws.amazon.com/wellarchitected/latest/framework/welcome.html) |

### THÀNH TỰU ĐẠT ĐƯỢC TRONG WEEK 3:

1. Góp phần chốt ý tưởng CPAWS và làm rõ phạm vi chức năng ban đầu.
2. Nghiên cứu nguồn dữ liệu EIA/Yahoo Finance và hệ thống hóa các điểm cần kiểm soát về dữ liệu, thông tin xác thực và quyền truy cập.

