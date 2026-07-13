# Playwright ERP Demo

Playwright 数据管道通用框架。从领星 ERP 下载原始数据的自动化方案，包含下载路径识别子模块和通用通知抽象层。

> 这是通用框架，领星相关的示例代码已脱敏，不包含真实账号信息。

## 核心特性

- **浏览器自动化**：基于 Playwright 的 Headless 浏览器管理
- **路径识别**：自动定位下载文件的路径（子模块设计）
- **通用下载器**：可复用的下载流程封装
- **通知抽象**：钉钉/飞书通知统一接口

## 技术栈

- Playwright（浏览器自动化）
- Python（业务逻辑）

## 项目结构

```
playwright-erp-demo/
├── src/
│   ├── browser.py            # 浏览器管理
│   ├── path_finder.py        # 下载路径识别
│   ├── downloader.py         # 通用下载器
│   └── notifier.py           # 通知抽象
├── examples/
│   └── lingxing_demo.py      # 领星下载示例（脱敏）
└── tests/
```

## 快速开始

```bash
pip install -r requirements.txt
playwright install chromium
python examples/lingxing_demo.py
```

## License

MIT
