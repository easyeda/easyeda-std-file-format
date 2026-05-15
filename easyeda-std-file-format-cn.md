# 嘉立创EDA标准版文件格式说明

## 概述

嘉立创EDA标准版（EasyEDA Std）使用基于JSON的开放文件格式。通过该格式，用户可以使用代码创建原理图或PCB设计，甚至可以用记事本编辑。当需要批量添加大量元器件时，可以通过代码生成EasyEDA文件后导入编辑器。

文件格式分为以下几种文档类型：

| docType | 文档类型 |
|---------|---------|
| 1 | 原理图 |
| 2 | 原理图符号（Symbol） |
| 3 | PCB |
| 4 | PCB封装（Footprint） |
| 5 | 原理图工程（多页原理图） |

## 通用格式

### 分隔符

EasyEDA使用特殊字符作为分隔符来压缩数据，使文件体积更小、传输更快：

| 分隔符 | 名称 | 用途 |
|--------|------|------|
| `~` | 波浪号 | 分隔图元属性字段 |
| `` ` `` | 反引号 | 分隔自定义属性键值对 |
| `^^` | 双尖号 | 连接复合图元的各段（Pin、Netflag、PAD） |
| `#@$` | 井号@美元 | 连接器件/封装内部的各个图元 |

### 文件头 `head`

文件头为JSON对象，包含文档基本信息。

```json
{
  "docType": "1",
  "editorVersion": "6.5.51",
  "newgId": true,
  "c_para": {},
  "x": "0",
  "y": "0",
  "hasIdFlag": true,
  "c_spiceCmd": null
}
```

| 字段 | 类型 | 说明 |
|------|------|------|
| docType | string | 文档类型 |
| editorVersion | string | 编辑器版本号 |
| newgId | boolean | 内部器件是否生成唯一id |
| c_para | object | 自定义属性 |
| x | string | 文档坐标原点X |
| y | string | 文档坐标原点Y |
| hasIdFlag | boolean | 库文件是否已绑定封装uuid |
| c_spiceCmd | string | 仿真指令（仅原理图） |

### 画布配置 `canvas`

字符串类型，使用`~`分隔。

**原理图画布格式：**

```
CA~viewWidth~viewHeight~backGround~gridVisible~gridColor~gridSize~canvasWidth~canvasHeight~gridStyle~snapSize~unit~altSnapSize~originX~originY
```

| 序号 | 字段 | 说明 |
|------|------|------|
| 1 | CA | 固定标识 |
| 2 | viewWidth | 视图宽度 |
| 3 | viewHeight | 视图高度 |
| 4 | backGround | 背景色 |
| 5 | gridVisible | 网格是否可见（yes/none） |
| 6 | gridColor | 网格颜色 |
| 7 | gridSize | 网格尺寸 |
| 8 | canvasWidth | 画布宽度 |
| 9 | canvasHeight | 画布高度 |
| 10 | gridStyle | 网格样式（line/dot） |
| 11 | snapSize | 吸附栅格尺寸 |
| 12 | unit | 单位（pixel） |
| 13 | altSnapSize | Alt键吸附尺寸 |
| 14 | originX | 画布原点X |
| 15 | originY | 画布原点Y |

**PCB画布格式**（比原理图多以下字段）：

| 序号 | 字段 | 说明 |
|------|------|------|
| 13 | routingWidth | 布线宽度 |
| 14 | routingAngle | 布线拐角角度（45/90/free） |
| 15 | copperAreaDisplay | 铺铜区是否可见 |
| 16 | altSnapSize | Alt键吸附尺寸 |
| 17 | originX | 画布原点X |
| 18 | originY | 画布原点Y |
| 19 | routeConflict | 布线冲突模式 |
| 20 | removeLoop | 是否移除回路 |

### 图元数据 `shape`

字符串数组类型，每条数据对应一个图元的压缩数据。

```json
"shape": [
  "R~440~300~~~50~110~#000000~1~0~none~gge5~0~",
  "T~L~360~300~0~#0000FF~~9pt~~~~comment~Text~1~start~gge8~0~pinpart",
  "E~410~355~10~25~#000000~1~0~none~gge12~0"
]
```

### 边界框 `BBox`

JSON对象，表示文档内容的边界范围。

```json
{
  "x": 4033.1,
  "y": 3282.1,
  "width": 113.3,
  "height": 147.8
}
```

### 层配置 `layers`（PCB专用）

字符串数组，记录层的显示与激活信息。

```json
"layers": [
  "1~TopLayer~#FF0000~true~true~true~",
  "2~BottomLayer~#0000FF~true~false~true~",
  "3~TopSilkLayer~#FFCC00~true~false~true~"
]
```

| 序号 | 字段 | 说明 |
|------|------|------|
| 1 | layerid | 层ID |
| 2 | name | 层名称 |
| 3 | color | 层颜色 |
| 4 | visible | 是否可见 |
| 5 | active | 是否为激活层 |
| 6 | config | 是否配置当前层 |
| 7 | transparency | 层透明度（可选） |
| 8 | type | 层类型（内层专有，可选） |

### DRC规则 `DRCRULE`（PCB专用）

```json
{
  "Default": {
    "trackWidth": 1,
    "clearance": 0.6,
    "viaHoleDiameter": 2.4,
    "viaHoleD": 1.2
  },
  "isRealtime": false,
  "checkObjectToCopperarea": true,
  "showDRCRangeLine": true
}
```

### 偏好设置 `preference`（PCB专用）

```json
{
  "hideFootprints": "",
  "hideNets": ""
}
```

---

## 原理图图元格式

### 尺寸单位

原理图中所有坐标和尺寸单位为 **pixel**。

### strokeStyle 线条样式

| 值 | 样式 |
|----|------|
| 0 | 实线 solid |
| 1 | 虚线 dashed |
| 2 | 点线 dotted |

### 折线 Polyline

```
PL~points~strokeColor~strokeWidth~strokeStyle~fillColor~gId~locked
```

示例：`PL~230 290 430 180 550 340~#000000~1~0~none~gge5~0`

| 序号 | 字段 | 说明 |
|------|------|------|
| 1 | PL | 图元标识符 |
| 2 | points | 坐标点字符串 |
| 3 | strokeColor | 线条颜色 |
| 4 | strokeWidth | 线条宽度 |
| 5 | strokeStyle | 线条样式 |
| 6 | fillColor | 填充颜色 |
| 7 | gId | 元素ID |
| 8 | locked | 是否锁定 |

### 导线 Wire

```
W~points~strokeColor~strokeWidth~strokeStyle~fillColor~gId~locked
```

格式同折线，标识符为`W`。用于电气连接。

### 总线 Bus

```
B~points~strokeColor~strokeWidth~strokeStyle~fillColor~gId~locked
```

格式同折线，标识符为`B`。

### 矩形 Rectangle

```
R~x~y~rx~ry~width~height~strokeColor~strokeWidth~strokeStyle~fillColor~gId~locked~c_etype
```

示例：`R~360~250~~~70~80~#000000~1~0~none~gge6~0~`

| 序号 | 字段 | 说明 |
|------|------|------|
| 1 | R | 图元标识符 |
| 2 | x | X坐标 |
| 3 | y | Y坐标 |
| 4 | rx | 水平圆角半径 |
| 5 | ry | 垂直圆角半径 |
| 6 | width | 宽度 |
| 7 | height | 高度 |
| 8 | strokeColor | 线条颜色 |
| 9 | strokeWidth | 线条宽度 |
| 10 | strokeStyle | 线条样式 |
| 11 | fillColor | 填充颜色 |
| 12 | gId | 元素ID |
| 13 | locked | 是否锁定 |
| 14 | c_etype | 图元子类型（可选） |

### 圆 Circle

```
C~cx~cy~r~strokeColor~strokeWidth~strokeStyle~fillColor~gId~locked
```

示例：`C~685~315~35~#000000~1~0~none~gge21~0`

### 椭圆 Ellipse

```
E~cx~cy~rx~ry~strokeColor~strokeWidth~strokeStyle~fillColor~gId~locked
```

示例：`E~420~295~40~25~#000000~1~0~none~gge22~0`

### 直线 Line

```
L~x1~y1~x2~y2~strokeColor~strokeWidth~strokeStyle~fillColor~gId~locked
```

### 多边形 Polygon

```
PG~points~strokeColor~strokeWidth~strokeStyle~fillColor~gId~locked
```

格式同折线，标识符为`PG`，形成闭合区域。

### 路径 Path

```
PT~pathString~strokeColor~strokeWidth~strokeStyle~fillColor~gId~locked
```

示例：`PT~M370 280 C410 380 490 300 440 240~#000000~1~0~none~gge23~0~`

### 圆弧 Arc

```
A~pathString~helperDots~strokeColor~strokeWidth~strokeStyle~fillColor~gId~locked
```

示例：`A~M 459.9983 319.997 A 70 170 0 1 1 461.2807 267.9875~~#000000~1~0~none~gge26~0`

### 图片 Image

```
I~x~y~width~height~rotation~href~gId~locked
```

### 文本 Annotation

```
T~mark~x~y~rotation~fillColor~fontFamily~fontSize~fontWeight~fontStyle~dominantBaseline~type~value~visible~textAnchor~gId~locked~c_etype
```

| 序号 | 字段 | 说明 |
|------|------|------|
| 1 | T | 图元标识符 |
| 2 | mark | 文本标记：L(普通) / N(名称) / P(编号) / PK(封装名) |
| 3 | x | X坐标 |
| 4 | y | Y坐标 |
| 5 | rotation | 旋转角度 |
| 6 | fillColor | 填充颜色 |
| 7 | fontFamily | 字体 |
| 8 | fontSize | 字号 |
| 9 | fontWeight | 字重 |
| 10 | fontStyle | 字体样式 |
| 11 | dominantBaseline | 基线属性 |
| 12 | type | 文本类型（comment/spice） |
| 13 | value | 文本值 |
| 14 | visible | 是否可见（1/0） |
| 15 | textAnchor | 锚点（start/middle/end） |
| 16 | gId | 元素ID |
| 17 | locked | 是否锁定 |
| 18 | c_etype | 图元子类型（可选） |

### 引脚 Pin

引脚使用`^^`分隔各段数据：

```
configure^^pinDot^^pinPath^^name^^number^^dot^^clock
```

示例：
```
P~show~0~1~420~300~~gge31~0^^420~300^^M 420 300 h -20~#880000^^1~398~303~0~1~end~~~#0000FF^^1~405~299~0~1~start~~~#0000FF^^0~403~300^^0~M 400 297 L 397 300 L 400 303
```

**各段格式：**

1. **配置段** `P~display~electric~spicePin~x~y~rotation~gId~locked`
2. **吸附点** `x~y`
3. **路径** `pathString~pinColor`
4. **名称** `visible~x~y~rotation~text~textAnchor~fontFamily~fontSize~fillColor`
5. **编号** 格式同名称
6. **终点圆** `visible~x~y`
7. **时钟** `visible~pathString`

### 网络标签 Netlabel

```
N~x~y~rotation~fillColor~name~gId~textAnchor~textX~textY~fontFamily~fontSize~locked
```

### 标识符 Netflag

使用`^^`分隔各段：

```
configure^^pinDot^^markString^^shapes...
```

1. **配置段** `F~partId~x~y~rotation~gId~transform~locked`
2. **吸附点** `x~y`
3. **标记文本** `text~color~x~y~rotation~textAnchor~visible~fontFamily~fontSize~gId`
4. **图形** 后续为普通图元

### 连接点 Junction

```
J~x~y~radius~fillColor~gId~locked
```

### 无连接标志 No Connect Flag

```
O~x~y~gId~pathString~strokeColor~locked
```

### 总线分支 Bus Entry

```
BE~rotation~x1~y1~x2~y2~gId~locked
```

### 箭头 Arrowhead

```
AR~partType~x~y~gId~rotation~pathString~fillColor~locked~arrowType~arrowSize
```

### 器件 Symbol (schlib)

器件由头部数据和内部图元组成，使用`#@$`分隔各图元：

```
LIB~x~y~c_para~rotation~importFlag~gId~puuid~uuid~locked~bindPcbId~convertToPcb~addIntoBom#@$shape1#@$shape2...
```

**头部字段：**

| 序号 | 字段 | 说明 |
|------|------|------|
| 1 | LIB | 图元标识符 |
| 2 | x | X坐标 |
| 3 | y | Y坐标 |
| 4 | c_para | 自定义属性（反引号分隔键值对） |
| 5 | rotation | 旋转角度 |
| 6 | importFlag | 导入标记 |
| 7 | gId | 元素ID |
| 8 | puuid | 绑定的PCB封装UUID |
| 9 | uuid | 器件UUID |
| 10 | locked | 是否锁定 |

---

## PCB图元格式

### 尺寸单位

PCB中所有坐标和尺寸以 **10mil** 为基本单位。例如线宽为1表示10mil，为2表示20mil。支持mil、inch、mm显示，但存储时统一使用10mil因子。

### 导线 TRACK

```
TRACK~strokeWidth~layerid~net~points~gId~locked
```

示例：`TRACK~1~1~~4055.5 3348 4055.5 3346 4131.5 3270 4096 3270~gge5~0`

| 序号 | 字段 | 说明 |
|------|------|------|
| 1 | TRACK | 图元标识符 |
| 2 | strokeWidth | 线宽 |
| 3 | layerid | 所属层 |
| 4 | net | 网络名 |
| 5 | points | 坐标点数据 |
| 6 | gId | 元素ID |
| 7 | locked | 是否锁定 |

### 矩形 RECT

```
RECT~x~y~width~height~layerid~gId~locked~strokeWidth~fill~transform~net~c_etype
```

### 圆 CIRCLE

```
CIRCLE~cx~cy~r~strokeWidth~layerid~gId~locked~net~transformarc
```

### 圆弧 ARC

```
ARC~strokeWidth~layerid~net~pathString~helperDots~gId~locked
```

### 文本 TEXT

```
TEXT~type~x~y~strokeWidth~rotation~mirror~layerid~net~fontSize~text~pathStr~display~gId~fontFamily~locked~c_etype
```

| 序号 | 字段 | 说明 |
|------|------|------|
| 1 | TEXT | 图元标识符 |
| 2 | type | 文本标记（L=普通, P=编号） |
| 3 | x | X坐标 |
| 4 | y | Y坐标 |
| 5 | strokeWidth | 线宽 |
| 6 | rotation | 旋转角度 |
| 7 | mirror | 是否镜像 |
| 8 | layerid | 所属层 |
| 9 | net | 网络 |
| 10 | fontSize | 字号 |
| 11 | text | 文本值 |
| 12 | pathStr | 路径数据 |
| 13 | display | 是否显示 |
| 14 | gId | 元素ID |
| 15 | fontFamily | 字体 |
| 16 | locked | 是否锁定 |
| 17 | c_etype | 图元子类型（可选） |

### 焊盘 PAD

```
PAD~shape~x~y~width~height~layerid~net~number~holeR~pointArr~rotation~gId~holeLength~slotPointArr~plated~locked~pasteExpansion~solderExpansion~holeCenter
```

| 序号 | 字段 | 说明 |
|------|------|------|
| 1 | PAD | 图元标识符 |
| 2 | shape | 形状（ELLIPSE/RECT/OVAL/POLYGON） |
| 3 | x | 中心X坐标 |
| 4 | y | 中心Y坐标 |
| 5 | width | 宽度 |
| 6 | height | 高度 |
| 7 | layerid | 所属层 |
| 8 | net | 网络 |
| 9 | number | 编号 |
| 10 | holeR | 孔直径 |
| 11 | pointArr | 坐标点数据 |
| 12 | rotation | 旋转角度 |
| 13 | gId | 元素ID |
| 14 | holeLength | 孔长度 |
| 15 | slotPointArr | 槽孔坐标点 |
| 16 | plated | 是否金属化（Y/N） |
| 17 | locked | 是否锁定 |
| 18 | pasteExpansion | 助焊扩展 |
| 19 | solderExpansion | 阻焊扩展 |
| 20 | holeCenter | 孔中心坐标 |

### 过孔 VIA

```
VIA~x~y~diameter~net~holeR~gId~locked
```

### 通孔 HOLE

```
HOLE~x~y~holeR~gId~locked
```

### 铺铜 COPPERAREA

```
COPPERAREA~strokeWidth~layerid~net~pathStr~clearanceWidth~fillStyle~gId~thermal~keepIsland~compressData~locked~name~order~gridTrackWidth~gridClearance~toBoardOutline~fabricationImprove~spokeWidth
```

### 实心填充 SOLIDREGION

```
SOLIDREGION~layerid~net~pathStr~type~gId~teardrop~targetPad~targetWire~locked
```

| 序号 | 字段 | 说明 |
|------|------|------|
| 1 | SOLIDREGION | 图元标识符 |
| 2 | layerid | 所属层 |
| 3 | net | 网络 |
| 4 | pathStr | 路径数据 |
| 5 | type | 类型（solid/cutout/npth） |
| 6 | gId | 元素ID |
| 7 | teardrop | 泪滴 |
| 8 | targetPad | 目标焊盘 |
| 9 | targetWire | 目标导线 |
| 10 | locked | 是否锁定 |

### 尺寸标注 DIMENSION

```
DIMENSION~layerid~pathString~gId~fontSize~locked~measuringType~fontWidth
```

### 封装 FOOTPRINT

封装由头部数据和内部图元组成，使用`#@$`分隔：

```
LIB~x~y~c_para~rotation~importFlag~gId~layerid~uuid~utime~locked#@$shape1#@$shape2...
```

**头部字段：**

| 序号 | 字段 | 说明 |
|------|------|------|
| 1 | LIB | 图元标识符 |
| 2 | x | X坐标 |
| 3 | y | Y坐标 |
| 4 | c_para | 自定义属性 |
| 5 | rotation | 旋转角度 |
| 6 | importFlag | 导入标记 |
| 7 | gId | 元素ID |
| 8 | layerid | 所属层 |
| 9 | uuid | 封装UUID |
| 10 | utime | 更新时间 |
| 11 | locked | 是否锁定 |

### SVGNODE 形状

自由格式的图形组合，数据格式为JSON字符串，用于PCB中的导入图形、3D模型等。

```
SVGNODE~{JSON数据}
```

---

## 原理图工程文件格式（docType: 5）

原理图工程可包含多个图页，使用`schematics`数组存储：

```json
{
  "editorVersion": "6.5.51",
  "docType": "5",
  "title": "Project Name",
  "description": "",
  "colors": {},
  "schematics": [
    {
      "docType": "1",
      "title": "Sheet_1",
      "description": "",
      "dataStr": {
        "head": {...},
        "canvas": "CA~...",
        "shape": [...],
        "BBox": {...}
      }
    }
  ]
}
```

## PCB文件格式（docType: 3）

PCB文件不包含多页，结构如下：

```json
{
  "head": {
    "docType": "3",
    "editorVersion": "6.5.51",
    "newgId": true,
    "c_para": {},
    "hasIdFlag": true
  },
  "canvas": "CA~...",
  "shape": [...],
  "layers": [...],
  "objects": [...],
  "BBox": {...},
  "preference": {...},
  "DRCRULE": {...},
  "netColors": {}
}
```

## 原理图符号文件格式（docType: 2）

```json
{
  "head": {
    "docType": "2",
    "editorVersion": "6.5.51",
    "newgId": true,
    "c_para": {
      "pre": "U?",
      "name": "PartName",
      "package": "FootprintName"
    },
    "x": 440,
    "y": 315,
    "hasIdFlag": true
  },
  "canvas": "CA~...",
  "shape": [...],
  "BBox": {...}
}
```

## PCB封装文件格式（docType: 4）

```json
{
  "head": {
    "docType": "4",
    "editorVersion": "6.5.51",
    "newgId": true,
    "c_para": {
      "package": "PackageName",
      "pre": "U?"
    },
    "hasIdFlag": true,
    "x": 4000,
    "y": 3000
  },
  "canvas": "CA~...",
  "shape": [...],
  "layers": [...],
  "objects": [...],
  "BBox": {...}
}
```

---

## 示例文件

本仓库 `example/` 目录下提供了各类型文件的完整示例：

- [原理图工程示例](example/easyeda-std-schematic-file-format-example.json) - docType: 5(图页 docType：1)
- [原理图符号示例](example/easyeda-std-symbol-file-format-example.json) - docType: 2
- [PCB示例](example/easyeda-std-pcb-file-format-example.json) - docType: 3
- [PCB封装示例](example/easyeda-std-footprint-file-format-example.json) - docType: 4
