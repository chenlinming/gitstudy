# CAD 调研

> 调研日期：2026-12-02

## CAD 调研结论

CAD（Computer-Aided Design，计算机辅助设计）不是单一软件，而是一整套围绕**几何建模、工程约束、设计意图、工程图、装配、仿真与制造数据交换**的技术体系。

如果只看本质：

> **CAD 的核心不是“画出看起来像的 3D 模型”，而是维护可计算、可修改、可制造、可交换的精确几何与设计意图。**

这也是 CAD 与普通 Three.js 模型展示最大的区别。

---

## 一、CAD 的主要类型

### 1. 2D CAD

代表：AutoCAD、ZWCAD、GstarCAD、CAXA、BricsCAD。

主要能力：

- 点、线、圆弧、样条、文字、标注
- 图层、线型、块、图框
- 工程图、平面图、施工图、加工图

核心数据通常是：

```text
二维坐标 + 图层 + 线型 + 标注 + 图块
```

### 2. 3D 实体 / 曲面 CAD

代表：CATIA、NX、Creo、SolidWorks、Inventor、Fusion、中望 3D。

主要能力：

- 线框、曲面、实体建模
- 装配体
- 钣金、模具、管路
- 运动仿真
- 工程图自动生成

核心数据通常是：

```text
参数化特征树 + B-Rep 实体 + 装配约束
```

### 3. 参数化建模

参数化 CAD 的核心是把设计意图保存下来：

- 拉伸
- 旋转
- 倒角
- 圆角
- 阵列
- 镜像
- 草图约束
- 尺寸约束
- 装配配合

修改一个尺寸后，模型会按照特征树重新计算。

优点：

- 适合系列化产品
- 适合精确改尺寸
- 工程意图完整

缺点：

- 特征树复杂后维护困难
- 大装配重建成本高
- 外来模型经常变成“哑实体”

### 4. 直接建模

代表：NX 同步建模、SpaceClaim、Fusion 混合建模。

特点：

- 不依赖历史树
- 直接推拉面、移动边、删除圆角
- 适合修改 STEP、IGES 等无历史模型

可以理解为：

```text
参数化建模 = 按设计规则修改
直接建模 = 按几何形状修改
```

### 5. BIM

代表：Revit、ArchiCAD、Tekla、Bentley。

BIM 不是普通 3D CAD，它的对象不是单纯的几何，而是：

```text
墙、门、窗、梁、板、柱 + 属性 + 空间关系 + 施工信息
```

开放交换格式是 IFC。

---

## 二、CAD 的核心几何表示

### 1. 线框模型

只保存顶点和边。

优点：

- 简单
- 数据量小

缺点：

- 没有面
- 没有实体
- 无法正确判断内外关系

### 2. CSG：构造实体几何

用基本体素通过布尔运算构建复杂形体：

```text
立方体 ∪ 圆柱 - 孔 = 零件
```

基本运算：

- 并集
- 交集
- 差集

优点：

- 构造过程清晰
- 适合表达设计意图

缺点：

- 难以表达自由曲面
- 显示和分析时需要大量布尔计算

### 3. B-Rep：边界表示

B-Rep 是主流商业 CAD 的核心表示。

它把信息分成两部分：

| 信息 | 内容 |
|---|---|
| 几何信息 | 点、线、曲面、NURBS 方程 |
| 拓扑信息 | 顶点、边、面、环、体的邻接关系 |

B-Rep 可以明确表达：

- 实体内部和外部
- 面的边界
- 面的邻接关系
- 孔、腔、倒角等结构

它是目前最成熟、歧义最少的实体表示方式。

### 4. NURBS

NURBS 是非均匀有理 B 样条，用于精确表达：

- 直线
- 圆
- 椭圆
- 双曲线
- 自由曲面

CAD 中所谓“精确曲面”，很大一部分来自 NURBS。WebGL 本身不能直接渲染 NURBS，必须先细分成三角网格。

### 5. Mesh 网格

Mesh 是三角面片近似：

```text
精确曲面 → 离散三角形
```

优点：

- WebGL/WebGPU 可直接渲染
- 适合游戏、可视化、3D 打印、仿真前处理

缺点：

- 不再是精确几何
- 没有特征历史
- 没有拓扑语义
- 测量只能近似

---

## 三、几何内核与约束求解

### 1. 几何内核

几何内核负责：

- 曲线曲面计算
- 布尔运算
- B-Rep 拓扑维护
- 倒角、圆角、抽壳
- STEP/IGES 读写
- 实体有效性检查

主流内核：

| 内核 | 归属 | 使用生态 |
|---|---|---|
| Parasolid | Siemens | NX、SolidWorks、Solid Edge 等 |
| ACIS | Spatial | AutoCAD、Inventor 等 |
| CGM | Dassault | CATIA |
| OCCT | 开源 | FreeCAD、CadQuery、很多 Web CAD 项目 |

### 2. 约束求解器

参数化 CAD 的草图约束依赖约束求解。

例如：

- 水平
- 垂直
- 平行
- 相切
- 等长
- 共线
- 距离
- 角度

本质上转换为方程组：

\[
F(p)=0
\]

其中 \(p\) 是几何参数，例如点坐标、线段端点、圆心等。

常见求解器：

- D-Cubed DCM：商业 CAD 常用
- PlaneGCS：开源 2D 草图约束
- SolveSpace / libslvs：开源 2D/3D 约束
- CGAL：计算几何算法库

Web 端可以运行 2D 草图约束 WASM 版本，但大型 3D 装配约束求解仍然更适合服务端或桌面端。

---

## 四、CAD 文件格式

| 格式 | 类型 | 特点 |
|---|---|---|
| DWG | AutoCAD 原生 | 2D 图纸事实标准，兼容性依赖版本 |
| DXF | 交换格式 | 文本/二进制，适合 2D 几何交换和 CNC |
| STEP | 中性 3D 标准 | ISO 10303，推荐 AP242 |
| IGES | 旧中性格式 | 曲面交换为主，实体和装配支持较弱 |
| Parasolid `.x_t/.x_b` | 内核格式 | 精确实体，拓扑质量高 |
| ACIS `.sat/.sab` | 内核格式 | 精确实体 |
| JT | 轻量化格式 | 适合大装配查看和评审 |
| STL | 网格格式 | 3D 打印常用，无单位、无特征 |
| 3MF | 网格格式 | 比 STL 多单位、颜色、材料信息 |
| IFC | BIM 标准 | 构件、属性、空间关系 |
| RVT / SLDPRT / PRT | 原生格式 | 保留完整参数化模型，通常需原软件打开 |

一个重要结论：

> **STEP 传的是几何，不是完整设计意图。**

STEP 可以传递：

- B-Rep 几何
- 装配结构
- 颜色
- 部分 PMI

但通常不会传递：

- 草图约束
- 特征历史
- 装配配合关系
- 参数化修改逻辑

所以供应商给你 STEP，你能看、测、加工，但想改一个尺寸，往往还是要重建特征。

---

## 五、主流软件生态

### 2D CAD

- AutoCAD
- ZWCAD
- GstarCAD
- CAXA
- BricsCAD

### 高端 MCAD

- CATIA
- Siemens NX
- Creo

### 中端 MCAD

- SolidWorks
- Inventor
- Solid Edge
- 中望 3D

### 云原生 CAD

- Onshape
- Fusion 360
- 3DEXPERIENCE

### 开源 CAD

- FreeCAD
- SolveSpace
- CadQuery
- OpenSCAD
- QCAD / LibreCAD

### BIM

- Revit
- ArchiCAD
- Tekla
- Bentley

### Web 查看与转换 SDK

- Autodesk Platform Services
- HOOPS Communicator
- CAD Exchanger
- Datakit
- Open CASCADE
- IfcOpenShell
- web-ifc
- xeokit

---

## 六、CAD 的技术趋势

### 1. 云化

从“本地安装软件 + 文件传递”变成：

```text
浏览器建模 + 自动保存 + 版本管理 + 多人协同 + PLM 集成
```

代表是 Onshape、Fusion、3DEXPERIENCE。

### 2. AI 辅助设计

主要方向：

- 生成式设计
- 拓扑优化
- 文本生成 3D
- 图片生成 3D
- 特征识别
- 从 STEP 反推特征树
- AI 助手自动建模
- CAD Agent / MCP 工具链

当前最现实的价值不是“AI 替代工程师”，而是：

- 自动做重复操作
- 快速生成候选方案
- 从哑实体识别孔、槽、圆角、阵列
- 辅助检查设计错误

### 3. MBD / PMI

MBD（Model-Based Definition）希望把工程图和公差信息直接放到 3D 模型中。

STEP AP242 支持语义 PMI，适合：

- 3D 标注
- GD&T
- 坐标测量
- 无纸化制造

### 4. 自主内核

国产 CAD 正在从“应用层替代”推进到“内核层替代”，例如中望 overdrive、华天 CRUX、数码大方 MEGA Kernel、九韶 AMCAX。

---

## 七、CAD 与 WebGL / Three.js 的结合

这是与当前项目最相关的部分。

### 核心矛盾

CAD 内部是：

```text
精确 B-Rep + NURBS + 特征树 + 装配约束
```

而 WebGL / Three.js 能直接渲染的是：

```text
顶点 + 三角形 + 材质
```

所以 Web 端 CAD 查看器本质上要做：

```text
精确实体 → 细分 Tessellation → 三角网格 → GPU 渲染
```

浏览器不可能以 60fps 直接渲染完整 NURBS/B-Rep。

---

### 路线 A：服务端转换 → glTF/GLB → Three.js

这是最推荐的 Web 查看方案。

```text
STEP/IGES/原生CAD
        ↓
OCCT / CAD Exchanger / 商业转换器
        ↓
自适应细分 + LOD + 材质处理
        ↓
glTF / GLB
        ↓
Three.js GLTFLoader
```

适合：

- 在线查看
- 大装配评审
- 产品展示
- 数字孪生
- 网页端测量和批注

关键优化：

- 弦高偏差自适应细分
- 多级 LOD
- Draco / Meshopt 压缩
- `InstancedMesh` 处理重复零件
- 合并静态几何
- 按零件组织模型树
- 使用裁剪平面实现剖切
- HTML/React/Vue 负责 UI，Three.js 只负责 3D 视口

---

### 路线 B：浏览器内 WASM 解析

适合小模型和在线 CAD 原型。

可用方案：

- `occt-import-js`：浏览器内解析 STEP / IGES，输出网格
- `opencascade.js`：浏览器内运行 OCCT，可做布尔、STEP 读写等
- `web-ifc`：浏览器内解析 IFC
- PlaneGCS WASM：浏览器内 2D 约束求解

优点：

- 不需要服务端转换
- 适合教育工具、轻量建模器
- 可做在线布尔和简单参数化

缺点：

- 内存受限
- 大文件容易卡死
- WASM 包体积较大

---

### 路线 C：使用成熟查看器 SDK

适合工程业务优先的场景。

| SDK | 适合场景 |
|---|---|
| Autodesk Platform Services | Autodesk 生态、工程审阅 |
| HOOPS Communicator | 大装配、工业 CAD |
| CAD Exchanger | 多格式转换与查看 |
| xeokit | BIM/IFC、构件树、属性查询 |
| IfcOpenShell / web-ifc | IFC 解析 |

Three.js 更适合做高度定制的 3D 视口；xeokit、HOOPS 这类方案更接近“开箱即用的工程查看器”。

---

## 八、Web CAD 查看器的能力边界

### Web + Three.js 擅长

- 在线查看
- 旋转、缩放、平移
- 爆炸图
- 模型树
- 剖切
- 简单测量
- 批注
- 自定义材质和高亮
- 与 Web 业务系统集成

### Web + Three.js 不擅长

- 精确 B-Rep 编辑
- 特征树重建
- 稳健布尔运算
- 装配约束求解
- 公差分析
- GD&T 语义校验
- 大型装配全量加载
- 从网格反推出原始 CAD 参数

因此，如果需求是“在线改设计”，需要非常谨慎；如果需求是“在线看、量、剖、批注、展示”，Three.js 是合适的。

---

## 九、结合当前项目的建议

当前项目是 Vite + Three.js + 多 Effect 架构，适合逐步扩展成 CAD 可视化实验平台。

建议优先级：

### 第一阶段：CAD 查看器 MVP

新增一个 `cad.html` 页面：

```text
上传 STEP
  ↓
OCCT / occt-import-js 转换
  ↓
生成 Mesh
  ↓
Three.js 显示
  ↓
包围盒居中 + OrbitControls
```

基础功能：

- 加载 STEP/IGES
- 显示模型树
- 显示三角面数
- 包围盒居中
- 线框切换
- 剖切平面
- 简单距离测量

### 第二阶段：工程化优化

- GLB 预转换
- LOD
- 压缩纹理
- 重复零件实例化
- 大装配分块加载
- 面数统计
- draw call 统计

### 第三阶段：CAD 语义

- 零件属性
- 材质属性
- 零件隐藏 / 隔离
- 爆炸视图
- PMI 标注展示
- 简单测量结果导出

### 第四阶段：轻量建模

再考虑：

- CSG 建模
- 2D 草图约束
- occt-import-js 布尔
- 参数化体素建模

不建议一开始自研 B-Rep 内核。

---

## 十、关键风险

1. **单位问题**：CAD 常用毫米，Three.js 常用米。
2. **坐标轴问题**：CAD 多为 Z-Up，Three.js 是 Y-Up。
3. **精度问题**：大坐标模型容易出现浮点精度不足。
4. **破面问题**：STEP/IGES 导入后可能需要缝合和修复。
5. **面数爆炸**：未做 LOD 的大装配很容易卡死。
6. **测量误差**：Mesh 上的测量是近似，不等于 CAD 精确测量。
7. **知识产权**：CAD 文件包含敏感设计数据，Web 交付应做权限控制和临时访问。

---

## 参考资料

- CAD 历史与演进：https://www.tup.tsinghua.edu.cn/upload/books/yz/022000-02.pdf
- CAD/CAM/CAE 技术发展：https://www.kepuchina.cn/article/articleinfo?ar_id=367455&business_type=100
- CAD 格式与互操作：https://gstarcademy.com/kb/concepts/cad-file-formats-interoperability
- STEP / IGES / DWG / DXF 对比：https://simutecra.com/blog/cad-file-formats-dwg-dxf-step-iges/
- 约束求解器原理：https://znlgis.github.io/cad/solvespace/%E7%AC%AC10%E7%AB%A0-%E7%BA%A6%E6%9D%9F%E6%B1%82%E8%A7%A3%E5%99%A8%E5%8E%9F%E7%90%86
- IFC / buildingSMART：https://www.buildingsmart.org/

一句话总结：

> **CAD 的核心资产是精确几何与设计意图；Web 端的核心任务是把这些精确数据高效地转换成可交互的网格，同时清楚地区分“展示能力”和“设计能力”。**
