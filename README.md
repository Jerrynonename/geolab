# 几何画板 GeoLab · 动点与轨迹探究实验室

单文件、零依赖、全中文交互的动态几何画板。打开 `index.html` 即用，也可通过 GitHub Pages 在线游玩。

**在线演示**：https://jerrynonename.github.io/geolab/

![screenshot](docs/screenshot.png)

## 亮点

- **动点问题专攻**：圆上动点、线上动点、曲线动点全部**自己构造**（构造工具一键在圆/线/曲线上生成动点），开局空白画布、默认暂停，不做自动演示；选中动点可用「动点速度」滑杆调速（含反向）。实时拖拽 + 自主播放，轨迹发光残影，中点/交点/垂足/对称点全部联动求值。
- **公式区块输入**：每块一条公式、独立编译、独立颜色/显隐/删除，互不干扰；示例芯片一键成块。支持
  - `y=f(x)`、`x=f(y)`
  - 极坐标 `r=f(t)`（t 即 θ）
  - 参数式 `x=..;y=..`
  - 隐式 `F(x,y)=0`（marching squares 渲染，如心形 `(x^2+y^2-1)^3=x^2*y^3`）
  - 函数库 sin/cos/tan/asin/acos/atan/sqrt/abs/ln/log/exp/floor/min/max/pow/mod，常量 pi/e，`^` 乘方，隐式乘法 `2x`、`3sin(x)`。表达式编译为闭包，**无 eval**。
- **六大探究示例（可选加载、默认暂停）**：
  1. 弦上动点·中点轨迹（圆）——中点轨迹是缩小的圆
  2. 将军饮马·对称最短路径——实时度量 AP+PB
  3. 直角轨迹·泰勒斯圆——实时度量 ∠APB≈90°
  4. 椭圆生成·双圆法
  5. 垂足轨迹·圆上垂线
  6. 函数探究·正弦与摆线
- **构造工具**：自由点、中点、线段、直线、圆、垂线、平行线、交点、对称点、**圆上动点、线上动点、曲线动点**；右键删除、双击加点。
- **视图**：滚轮缩放、空白拖动平移、自适应网格刻度。
- **分享**：截图 PNG、导出/导入工程 JSON、种子链接一键复刻同款画板。

## 操作

| 操作 | 效果 |
|---|---|
| 拖拽点 | 移动自由点/动点 |
| 滚轮 | 缩放 |
| 空白拖动 | 平移 |
| 双击 | 添加自由点 |
| 右键 | 删除对象 |
| 空格 | 播放/暂停 |
| Delete | 删除选中 |

## 文献与致敬

- [JSXGraph](https://jsxgraph.org)（[jsxgraph/jsxgraph](https://github.com/jsxgraph/jsxgraph)，1533★）— 动态几何交互范式
- [GeoGebra](https://www.geogebra.org) — 几何探究教学范式
- [mathjs](https://github.com/josdejong/mathjs)（15116★）— 表达式解析参考
- [function-plot](https://github.com/mauriciopoppe/function-plot)（1072★）— 函数绘图参考

## License

MIT © 2026 Jerrynonename
