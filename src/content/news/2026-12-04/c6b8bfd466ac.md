---
title: "Building a Self-Hosted School Management System with Python, Flask, and MySQL"
originalUrl: "https://dev.to/toqeer_ahmed01/building-a-self-hosted-school-management-system-with-python-flask-and-mysql-3093"
date: "2026-12-03T20:58:41.000Z"
excerpt: false
---

Title: Building a Self-Hosted School Management System with Python, Flask, and MySQL

学校和培训机构常常在昂贵的月度 SaaS 订阅和混乱的手动电子表格之间挣扎。为了解决这个问题，我使用 Python (Flask) 和 MySQL/MariaDB 构建并开源了一个完整、轻量级的学校管理系统 (ERP)。它旨在在本地学校网络（通过 XAMPP 的局域网）和使用 Docker 的云端都能流畅运行。🔗 GitHub 仓库：://github.com 📸 仪表板预览

✨ Key Architecture & Features
Five Isolated Role-Based Portals: Strict permission checks ensure Admins, Teachers, Students, Parents, and Staff only see records scoped to their own classes, children, or assigned duties.

✨ 核心架构与功能
五个独立的基于角色的门户：严格的权限检查确保管理员、教师、学生、家长和员工只能看到与其班级、子女或分配职责相关的记录。

Smart Attendance with Timed 6-Digit Codes: Teachers can launch a live attendance session generating a time-limited 6-digit code with live polling, or perform a direct manual roll call. Attendance reports export cleanly to CSV and PDF.

带有定时 6 位代码的智能考勤：教师可以发起实时考勤会话，生成带有实时轮询功能的限时 6 位代码，或者进行直接的手动点名。考勤报告可清晰地导出为 CSV 和 PDF 格式。

Fee Invoicing & Audit-Safe Finance: Supports recurring monthly tuition, one-time exam fees, partial cash payments, payment reference verification, and printable sequential receipts. Voided receipts preserve full audit history rather than deleting financial records.

费用开票与审计安全的财务管理：支持循环月度学费、一次性考试费、部分现金支付、支付参考验证以及可打印的连续收据。作废的收据会保留完整的审计历史，而不是删除财务记录。

Conflict-Free Timetables & Assignments: Prevents overlapping class or teacher schedules automatically and allows teachers to upload class-scoped learning materials (PDF, DOCX, PPTX, XLSX, images) stored securely outside the public static directory.

无冲突的时间表与作业：自动防止班级或教师日程安排重叠，并允许教师上传存储在公共静态目录之外的安全班级学习资料（PDF、DOCX、PPTX、XLSX、图像）。

Custom Academy Branding & Offline-First Assets: Administrators can upload an academy logo, auto-sample theme colors, toggle dark mode, and download/restore database backups—all without relying on external runtime CDNs.

自定义学院品牌与离线优先资源：管理员可以上传学院徽标、自动采样主题颜色、切换深色模式以及下载/恢复数据库备份——所有这些都无需依赖外部运行时 CDN。

🚀 Quick Start (Docker or Local)
You can spin up the entire stack with Docker Compose in seconds:
git clone https://://github.com.git
cd school-management-system
cp .env.example .env
docker compose up --build -d
docker compose exec app python seed.py

🚀 快速启动（Docker 或本地）
你可以通过 Docker Compose 在几秒钟内启动整个堆栈：
git clone https://://github.com.git
cd school-management-system
cp .env.example .env
docker compose up --build -d
docker compose exec app python seed.py

🤝 Feedback & Contributions
The project is licensed under the MIT License and includes a full pytest suite running via GitHub Actions. If you find this project helpful or plan to use it for an academy, please consider giving it a ⭐ Star on GitHub: 👉 https://://github.com I would love to hear your thoughts or feature suggestions in the comments!

🤝 反馈与贡献
该项目采用 MIT 许可证，并包含通过 GitHub Actions 运行的完整 pytest 测试套件。如果你觉得这个项目有帮助，或者计划将其用于学院，请考虑在 GitHub 上给它一个 ⭐ Star：👉 https://://github.com。我很乐意在评论区听到你的想法或功能建议！