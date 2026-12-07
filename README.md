<div align="center">

# SangSenimanWartefak-Joomla

**Multi-CVE Joomla Upload Shell Framework**

[![Python](https://img.shields.io/badge/Python-3.8%2B-blue?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![License](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)](LICENSE)
[![CVEs](https://img.shields.io/badge/CVEs-3-red?style=for-the-badge)](#-supported-cves)
[![Status](https://img.shields.io/badge/Status-Active-brightgreen?style=for-the-badge)]()

*Unauthenticated file upload → RCE in Joomla components.*

</div>

---

## 📌 Overview

**SangSenimanWartefak-Joomla** is a Python framework for exploiting unauthenticated file upload vulnerabilities in Joomla components. It supports multiple CVEs, multi-target scanning, and real-time shell verification.

> ⚠️ **For authorized security testing and educational purposes only.** Do not use against systems you do not own or have explicit written permission to test.

---

## 🎯 Supported CVEs

| CVE | Component | Type | CVSS | Status |
|-----|-----------|------|------|--------|
| **CVE-2026-102427** | OrdaSoft OS CCK (`com_os_cck`) | Unauth File Upload → RCE | 10.0 | ✅ Exploit |
| **CVE-2026-57827** | RSFiles! (`com_rsfiles`) | Unauth File Upload → RCE | 9.8 | ✅ Exploit |
| **CVE-2026-61424** | DJ-Classifieds (`com_djclassifieds`) | Unauth File Upload → RCE | 9.8 | ✅ Exploit |

---

## 🔥 Features

- ✅ **Multi-CVE** — 3 unauthenticated upload exploits
- ✅ **Multi-target** — scan from file, thread pool, progress bar
- ✅ **Real verification** — shell confirmed via `?c=id` + marker
- ✅ **Version check** — manifest parser, skip patched targets
- ✅ **Polyglot payload** — `GIF89a` + PHP, bypass magic-byte check
- ✅ **Output** — `success_shell.txt` with target, shell URL, CVE
- ✅ **Terminal UI** — banner, panels, progress bar, summary

---

## 📦 Installation

```bash
git clone https://github.com/SangSenimanWartefak/SangSenimanWartefak-Joomla.git
cd SangSenimanWartefak-Joomla
pip install -r requirements.txt
