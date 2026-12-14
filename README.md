# 车架几何台 · Frame GEO

一个单文件的自行车车架几何设计与装车模拟工具。**双击 `Frame Geo XXX.html` 就能用**，不需要安装任何东西，也不联网。

## 两个模式

### 自由模式

- 从**两个轮子**开始：后轴在原点，前轴由轴距确定
- 输入**后下叉长度 CS** 和 **BB drop**，五通位置自动解出来（`BB = (√(CS²−drop²), −drop)`）
- 然后自己画每一根线：点击落点、双击/右键/Enter 结束折线
- 坐标框支持三种写法：`120,540`（绝对）、`@50,0`（相对上一点）、`@490<105.2`（长度<角度）
- 标注：对齐 / 水平 / 垂直 / 角度 / 半径
- 线型：实线 / 虚线 / 点划线 / 点线 / 中心线
- 数据成线：给起点、长度、角度，直接生成一根管件（↖ 向上向后用于立管/头管，↗ 向上向前用于下管/前叉）
- 导出 **DXF**（1:1，mm，可直接进 LibreCAD / SolidWorks）

### 装车模式

选车架尺码 + 车把 + 垫圈 + 把立，实时画出车架和座舱，输出：

- **BRP（坐垫生物力学点）** XY —— 由坐高推出
- **HBB（把位 / 把立夹持中心）** XY
- 弯把前端、下把末端 XY
- 坐垫高差、跨高、Trail

坐标一律**以五通为原点，X 向前、Y 向上，单位 mm**。

导出 **PNG**（图里会带上数据框）。

## 内置数据

**8 个车型 / 54 个尺码**

| 车型 | 码数 |
|---|---|
| Specialized Tarmac SL8 / SL9（SL7 同几何） | 7 |
| Colnago V5Rs | 7 |
| Colnago V4Rs | 7 |
| Colnago Y1Rs | 5 |
| Merida Reacto Gen4 / Gen V | 7 |
| Merida Scultura 五代 | 7 |
| Giant TCR 十代 / Propel | 6 |
| Cannondale SuperSix EVO Gen5 | 8 |

**8 款车把**：Roval Rapide Cockpit、EXS Aerover、CANWIN ZEPHYR-SSL、GANNA ANGLE°、THE ONE Ultra、Giant Contact SLR Aero、Colnago CC.Y1（reach/drop 待补）、自定义。

### 数据说明

- 优先采用**厂方公布的几何表**；厂方未公布的字段一律显示「—」，不做填充
- 少数推算值（如 V5Rs 部分尺码的 Trail、Reacto 的前轴距、Propel 的跨高）在界面与代码注释中已标注
- Merida 宣称 Scultura 与 Reacto 同几何，但后下叉（408 vs 410）、座管长度、XS 码 reach 实际存在差异，因此分别收录

## 数据不会跟着文件走

你的线条和装车设置存在**浏览器本地**（localStorage）。要交接：

- 「工程」→ 导出 `.json`
- 对方「打开」→ 载入（连模式一起还原）

## 部署

这是一个纯静态页面，没有任何构建步骤。

```bash
git clone <this-repo>
# 直接用浏览器打开 index.html 即可
```

GitHub Pages：Settings → Pages → Deploy from a branch → `main` / `(root)`。

## 已知限制

- 一体把的「等效把立长度」多数厂方不公布，只能按几何反推
- Y1Rs 的 DEFY 接头使座管与立管不同轴，BRP 按座管轴线计算，存在偏差
- 手变（hoods）位置未建模

## 许可

未声明许可前保留所有权利。
