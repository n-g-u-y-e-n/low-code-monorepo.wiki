Welcome to the YALC wiki!

### Timeline

```mermaid
gantt
    dateFormat  YYYY-MM-DD
    title       Planning
    %% (`excludes` accepts specific dates in YYYY-MM-DD format, days of the week ("sunday") or "weekends", but not the word "weekdays".)

    section Sửa lỗi & cải thiện hệ thống
    Cải thiện các thiết kế hệ thống  :done,    des1, 2023-12-01,7d
    Cải thiện giao diện         :done,    des2, after des1, 14d
    Lựa chọn công nghệ          : done        des3, after des2, 5d

    section Xây dựng Front-end
    Thiết kế giao diện      :crit, done, des4, 2024-01-01,5d
    Xậy dựng cổng đăng nhập          :crit, done, des5, after des4,2d
    Xây dựng thành phần UI Builder   :crit, done, after des5, 7d
    Xây dựng thành phần DBMS        :crit, active, after des5, 90d
    Xây dựng thành phần BPMN           :crit, active, 2024-01-30, 2024-04-15
    Liên kết UI Builder với DBMS: crit, active, 2024-03-30, 2024-04-15
    Liên kết UI Builder với BPMN: crit, active, 2024-03-30, 2024-04-15
    Liên kết Front-end với Back-end: crit, active, 2024-04-15, 2024-04-25


    section Xây dựng Back-end
    Xây dựng dịch vụ quản lý người dùng: crit, done, 2023-12-30, 7d
    Xây dựng dịch vụ DBMS: crit, active, 2024-02-15, 2024-04-30
    Xây dựng dịch vụ Workflow BPMN: crit, active, 2024-02-28, 2024-04-30
    Triển khai hệ thống: crit, active, deploy, 2024-01-30, 2024-04-30

    section Kiểm thử & tối ưu
    Xây dựng kiểm thử unit test               :active, after deploy, 5d
    Xây dựng kiểm thử integration test      :after deploy, 5d
    Triển khai công cụ Monitoring, Logging: after deploy, 5d 

    section Tổng hợp báo cáo
    Tổng hợp nội dung báo cáo:  active, 2024-01-01, 2024-05-01
    Làm slide: active: 2024-04-30, 2024-05-15

```