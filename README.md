# EbookDataGetter · 图书信息与书签检索工具

基于 Python 和 Tkinter（ttkbootstrap）的桌面工具，通过 ISBN 获取图书元信息，并可检索书签、整合进 PDF 使用。项目参考并改编自 [NLCISBNPlugin](https://github.com/DoiiarX/NLCISBNPlugin)，书签检索功能由 [书葵网](https://www.shukui.net/) 提供数据。

## 功能特点

- **图书信息检索**：输入 ISBN，快速获取书名、作者、出版社等图书信息。
- **书签检索**：检索并整理图书书签，可保存为文本以便后续整合进 PDF。
- **信息展示与复制**：界面清晰展示检索结果，支持一键复制到剪贴板。
- **简洁的图形界面**：使用 ttkbootstrap 美化界面，基于 Tkinter。

## 环境要求

- Python 3.8 及以上
- 依赖见 `requirements.txt`（requests、beautifulsoup4、ttkbootstrap、pyperclip 等）

## 安装与运行

### 方式一：下载发布包（推荐）

前往 [Releases](https://github.com/Opivern/EbookDataGetter/releases) 下载 Windows 压缩包，解压后双击可执行文件运行。

### 方式二：源码运行

```bash
pip install -r requirements.txt
python main.py
```

### 方式三：自行打包

```bash
pip install cx_Freeze
python setup.py build
```

打包结果位于 `build/` 目录下。

## 项目结构

| 路径 | 说明 |
|---|---|
| `main.py` | 图形界面入口 |
| `nlc_isbn.py` | ISBN 图书信息查询 |
| `bookmarkget.py` | 书签检索 |
| `formatting.py` / `headers.py` | 数据格式化与请求头 |
| `.github/workflows/release.yml` | Windows 构建与发布工作流 |

> 第三方图书数据与书签站点接口可能变化，若检索失效请提交 Issue。

## 更新历史

- 1.2：优化 ISBN 输入框，集成书签检索功能。

## 许可证

[Apache-2.0](LICENSE)

## 相关链接

- 本仓库：<https://github.com/Opivern/EbookDataGetter>
- [Opivern 项目索引](https://github.com/Opivern/Index)
