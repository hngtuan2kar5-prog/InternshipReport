---
title: "Cloud Mastery"
date: 2026-11-14
weight: 4
chapter: false
pre: " <b> 4.4. </b> "
---

## Tổng Quan Sự Kiện

- **Tên sự kiện:** Cloud Mastery
- **Ngày:** 14/11/2026
- **Vai trò:** Người tham dự
- **Hình thức:** Chia sẻ kỹ thuật về Cloud và AI
- **Địa điểm:** Tầng 26, Bitexco Financial Tower, Quận 1, TP. Hồ Chí Minh
- **Chủ đề:** Đưa AI từ prototype lên production và Amazon Bedrock AgentCore

Chương trình tập trung vào những yêu cầu cần có để chuyển một ứng dụng AI từ thử nghiệm sang môi trường vận hành thực tế.

## Nội Dung Nổi Bật

### Từ prototype đến production

Một ứng dụng AI production cần nhiều hơn một model hoạt động tốt. Hệ thống còn phải đáp ứng yêu cầu về bảo mật, dữ liệu, khả năng mở rộng, độ tin cậy, giám sát và chi phí.

### Bốn khía cạnh vận hành trên AWS

- **Bảo mật:** IAM, KMS và cơ chế kiểm soát đầu vào/đầu ra giúp bảo vệ dữ liệu và giới hạn quyền.
- **Khả năng mở rộng:** Lambda và các dịch vụ cân bằng tải hỗ trợ đáp ứng nhu cầu sử dụng thay đổi.
- **Độ tin cậy:** Health check, retry, failover và cảnh báo giúp phát hiện, xử lý lỗi.
- **Chi phí:** Chọn cấu hình phù hợp, kiểm soát mức sử dụng model và cân nhắc cache cho yêu cầu lặp lại.

### Amazon Bedrock AgentCore

Chương trình giới thiệu các thành phần hỗ trợ xây dựng và vận hành Agent:

- **Runtime:** Môi trường thực thi Agent được quản lý.
- **Identity:** Quản lý danh tính và phạm vi quyền truy cập.
- **Gateway:** Kết nối Agent với công cụ, API và MCP server.
- **Memory:** Duy trì ngữ cảnh và thông tin cần thiết giữa các tương tác.
- **Observability:** Theo dõi lời gọi model, công cụ và hiệu năng của Agent.

Phần minh họa Agent tra cứu đơn hàng giúp tôi hình dung cách kết hợp model, công cụ và quy tắc nghiệp vụ trong một luồng xử lý.

## Bài Học Rút Ra

- Một model chạy được chưa đồng nghĩa ứng dụng đã sẵn sàng production.
- Agent cần được giới hạn quyền và kiểm soát các công cụ có thể sử dụng.
- Log và giám sát giúp đánh giá hoạt động cũng như phát hiện lỗi.
- Chi phí cần được xem xét cùng bảo mật, độ tin cậy và khả năng mở rộng.

## Liên Hệ Với CPAWS

Những nội dung này phù hợp với các công việc của tôi trong CPAWS: rà soát quyền IAM và Cognito, kiểm soát truy cập API, theo dõi hoạt động chatbot và quan tâm đến chi phí Bedrock, Lambda cùng các dịch vụ AWS. Buổi chia sẻ giúp tôi có thêm góc nhìn khi đánh giá mức độ sẵn sàng vận hành của một ứng dụng AI.

## Nhìn Lại Trải Nghiệm

Cloud Mastery giúp tôi kết nối kiến thức AWS với yêu cầu vận hành một sản phẩm AI hoàn chỉnh. Tôi hiểu rõ hơn rằng chất lượng sản phẩm không chỉ nằm ở khả năng trả lời của model mà còn ở cách hệ thống quản lý danh tính, công cụ, dữ liệu, giám sát và tài nguyên.

## Ảnh Sự Kiện

![Cloud Mastery](/images/4-Event/cloud-mastery-01.jpg)
