# Angelica-PHR · 个人健康档案（PHR）文件格式规范

[![MIT License](https://img.shields.io/badge/License-MIT-green.svg)](./LICENSE)
[![Status](https://img.shields.io/badge/status-active-brightgreen)](https://github.com/ChinaOMAHA/Angelica-PHR)
[![GitHub stars](https://img.shields.io/github/stars/ChinaOMAHA/Angelica-PHR)](https://github.com/ChinaOMAHA/Angelica-PHR/stargazers)

**Angelica-PHR** 定义了**个人健康档案（Personal Health Record, PHR）文件格式规范（.phr）**。  
它将来自不同医疗机构、设备及应用的各类健康数据（PDF、XML、图片等）统一打包成一份**可携带、可验证、可长期保存**的电子健康档案。

> **当前为最新规范 v1.0（试行版），旧版已移至分支 [`/tree/legacy-2018`](https://github.com/ChinaOMAHA/Angelica-PHR/tree/legacy-2018)。**  

---

## 📌 核心特性

- 📦 **容器化封装** – 基于 ZIP 6.2.0 容器，支持双目录结构（`record/` 与 `attachment/`）存放健康记录业务文件和附件。
- 📄 **标准化清单** – 使用 `manifest.xml` 记录每个文件的路径、哈希值、大小等完整性信息。
- ✍️ **数字签名** – 遵循 W3C XML‑DSig 标准，支持包签名和文件签名，支持 CA 证书。
- 🧩 **可扩展性** – 允许自定义字段，支持 CDA、FHIR、自定义 XML/JSON 等多种数据格式共存。
- 🔐 **可选包级加密** – 采用对称加密，支持使用口令保护整个健康档案。
- 🌐 **跨平台交换** – 单个 `.phr` 文件即可通过邮件、U盘等离线方式传输数据。

---

## 🗂️ PHR 文件结构

```text
my_health.phr (ZIP)
├── mimetype # 固定内容：application/phr+zip（不压缩，首文件）
├── META-INF/
│   ├── manifest.xml # 文件清单（路径、哈希、大小）
│   ├── signatures.xml # XML‑DSig 签名（可选）
│   └── encryption.xml # 加密信息（可选）
├── meta.xml # 档案元数据（标题、创建者、时间等）
├── content.xml # 健康记录索引（记录列表）
├── record/ # 健康记录内容文件夹
│   └── {record_id}/
│       └── *.xml / *.json
└── attachment/ # 健康记录的附件文件夹
    └── {record_id}/
        └── *.pdf / *.jpg / ...
```

---

## 📖 规范正文及 XSD 文件

- [规范全文（PDF）](./个人健康档案的文件格式规范%20v1.0_20260512.pdf)
- [XML Schema 定义文件](./schema)

---

## 🤝 贡献指南

本规范仍在持续完善中，欢迎提出建议或反馈。

- 报告规范中的错误、歧义或遗漏。
- 提交改进性建议（如补充示例、完善规范正文）。
- 提供兼容本规范的实现工具或库。

**联系方式：**

- 项目官网： [OMAHA 官网](https://www.omaha.org.cn/)
- 问题反馈： phr@omaha.org.cn

---

**让每个人拥有一份自己的健康档案 —— 当归 PHR**
