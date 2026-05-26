# 🛒 淘宝/拼多多 自动化操作工具

> 自动打开淘宝或拼多多App，搜索指定商品，并按条件排序

[![License](https://img.shields.io/badge/license-MIT-green)](LICENSE)
[![Python](https://img.shields.io/badge/python-3.8+-blue)](https://www.python.org/)

## ✨ 功能特性

- ✅ 支持 **淘宝** 和 **拼多多** 两个平台
- ✅ 自动搜索指定关键词
- ✅ 自动按价格/好评排序
- ✅ 可选的**后台清理**功能
- ✅ 运行中可随时 **暂停(F)** / **继续(R)** / **退出(Q)**
- ✅ 自动重试机制（失败重试3次）
- ✅ 支持 Windows / macOS / Linux

## 📱 环境要求

- Android 手机一台（已开启USB调试）
- Python 3.8 或更高版本
- ADB 已安装并配置环境变量

## 🚀 快速开始

### 1. 安装依赖

```bash
pip install -r requirements.txt
```

### 2. 连接手机
```bash
adb devices
```

### 3.运行程序
```bash
python main.py
```