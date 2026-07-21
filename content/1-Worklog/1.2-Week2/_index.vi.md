---
title: "Worklog Tuần 2"
date: 2026-04-30
weight: 2
chapter: false
pre: " <b> 1.2. </b> "
---

### Mục tiêu tuần 2:

* Tìm hiểu cách hoạt động cơ bản của hạ tầng mạng trên AWS.
* Triển khai môi trường máy chủ với Amazon EC2 và thực hành kết nối thông qua AWS Systems Manager (SSM).

### Các công việc cần triển khai trong tuần này:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 6 | - Tìm hiểu lý thuyết về cách hoạt động cơ bản của hạ tầng mạng trên AWS.<br>- Tìm hiểu các thành phần mạng gồm VPC, Subnet, Internet Gateway, Route Table và Security Group. | 24/04/2026 | 24/04/2026 | https://docs.aws.amazon.com/vpc/ |
| 2 | - Thực hiện bài lab triển khai môi trường máy chủ với Amazon EC2.<br>- Khởi tạo EC2 Instance và cấu hình các thông số theo yêu cầu của bài lab. | 27/04/2026 | 27/04/2026 | <https://docs.aws.amazon.com/ec2/><br> <https://000004.awsstudygroup.com/>|
| 3 | - Tìm hiểu lý thuyết về AWS Systems Manager (SSM).<br>- Tạo IAM Role với policy **AmazonSSMManagedInstanceCore** và gán cho EC2 Instance. | 28/04/2026 | 28/04/2026 | https://docs.aws.amazon.com/systems-manager/ |
| 4 | - Thực hành kết nối đến EC2 thông qua AWS Systems Manager Session Manager.<br>- Thực hành truy cập EC2 mà không sử dụng Key Pair và không mở cổng SSH (22). | 29/04/2026 | 29/04/2026 | https://docs.aws.amazon.com/systems-manager/latest/userguide/session-manager.html |
| 5 | - Kiểm tra khả năng kết nối Internet của các máy chủ theo yêu cầu bài lab.<br>- Kiểm tra lại toàn bộ cấu hình của môi trường EC2 và hoàn thiện bài lab. | 30/04/2026 | 30/04/2026 | https://docs.aws.amazon.com/ec2/ |

### Kết quả đạt được tuần 2:

* Hiểu cách hoạt động cơ bản của hạ tầng mạng trên AWS và vai trò của các thành phần VPC, Subnet, Route Table, Internet Gateway và Security Group.

* Triển khai thành công môi trường máy chủ với Amazon EC2 theo yêu cầu của bài lab.

* Tạo và gán IAM Role sử dụng policy **AmazonSSMManagedInstanceCore** cho EC2 Instance.

* Thực hiện kết nối đến EC2 thông qua AWS Systems Manager Session Manager mà không cần sử dụng Key Pair và không cần mở cổng SSH (22).

* Kiểm tra thành công khả năng kết nối Internet của các máy chủ và hoàn thành các yêu cầu của bài lab.
