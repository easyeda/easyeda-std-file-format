# 嘉立创EDA标准版文件格式

## 简介

嘉立创EDA标准版（EasyEDA Std）使用基于JSON的开放文件格式，支持原理图、PCB、符号库和封装库等多种文档类型。本仓库提供完整的文件格式说明文档和示例文件。

## 文档

- [完整格式说明文档](easyeda-std-file-format-cn.md)

## 文档类型

| docType | 文档类型 |
|---------|---------|
| 1 | 原理图 |
| 2 | 原理图符号（Symbol） |
| 3 | PCB |
| 4 | PCB封装（Footprint） |
| 5 | 原理图工程（多页原理图） |

## 示例文件

`example/` 目录包含各文档类型的完整示例：

| 文件 | 类型 |
|------|------|
| [easyeda-std-schematic-file-format-example.json](example/easyeda-std-schematic-file-format-example.json) | 原理图工程 (docType: 5) |
| [easyeda-std-symbol-file-format-example.json](example/easyeda-std-symbol-file-format-example.json) | 原理图符号 (docType: 2) |
| [easyeda-std-pcb-file-format-example.json](example/easyeda-std-pcb-file-format-example.json) | PCB (docType: 3) |
| [easyeda-std-footprint-file-format-example.json](example/easyeda-std-footprint-file-format-example.json) | PCB封装 (docType: 4) |

## 格式概要

EasyEDA文件本质上是JSON文件，但使用特殊分隔符压缩图元属性以减小文件体积：

- `~` 分隔属性字段
- `` ` `` 分隔自定义属性键值对
- `^^` 连接复合图元段（Pin、Netflag、PAD）
- `#@$` 连接器件/封装内部图元

## 相关链接

- [嘉立创EDA](https://lceda.cn)
- [EasyEDA](https://easyeda.com)
