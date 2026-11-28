# mmark for TerraMaster TOS

运行 mmark，把共享目录中的技术文档转换成 XML2RFC 或独立 HTML，便于标准草案和归档文档交换。上游开发者为 Miek Gieben，TOS 包由 Lu Yifei 维护。

## 安装与使用

适用于 TOS 7。下载与设备架构对应的 Deb 和 SHA256SUMS，核对摘要后在应用中心手动安装。 [TOS 包发布](https://github.com/LuYifei-TOS-CLI/tos-mmark/releases)

```sh
mmark ./draft.md > ./draft.xml
```

输入应当使用 Mmark 文档语法。使用 mmark -html 可导出 HTML。

## 来源

安装包使用经校验的官方 Linux 发行文件，并随包分发上游许可证。 [官方 Release](https://github.com/mmarkdown/mmark/releases/tag/v2.2.48) · [对应版本源码](https://github.com/mmarkdown/mmark/tree/v2.2.48)
