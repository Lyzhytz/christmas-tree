# Christmas Tree · Merry Christmas

一棵粒子 3D 圣诞树，单文件网页版。

**在线体验：** https://<你的GitHub用户名>.github.io/christmas-tree/

## 来源

移植自 GitHub 仓库 [ZekangLi-Zico/Christmas-Tree](https://github.com/ZekangLi-Zico/Christmas-Tree) 中的 `tree.py`。

原版是 pygame 写的桌面程序，本仓库把它改写成一个**单独的 `index.html`**：不依赖任何框架，不需要安装或构建，浏览器直接打开就能跑。

## 效果

- 5 万颗粒子组成的圣诞树：70% 是螺旋灯带，30% 是蓬松填充
- 树顶一颗用隐式方程 (`(x²+y²-1)³ - x²y³ ≤ 0`) 采样的 3D 爱心
- 地面 6 圈法阵光环，空中 1200 颗星点
- 俯视相机，整棵树绕轴匀速自转
- 前景大雪花缓缓飘落

## 实现说明

原版用 pygame 每帧把所有粒子投影到屏幕、按深度排序后逐个画圆。移植时保留了两处关键改动：

| 部分 | 原版 | 网页版 |
| --- | --- | --- |
| 粒子渲染 | pygame 逐点画圆（5 万次/帧） | WebGL 点精灵，GPU 一次绘制 |
| 深度顺序 | 每帧按 `zp` 排序后从远到近绘制 | 深度缓冲（`gl.DepthFunc.LESS`），效果等价 |
| 前景雪花 / 文字 | pygame surface 叠加 | 上层 2D canvas |

相机、投影公式、粒子生成算法、配色、粒子数量都与原版一一对应。

## 兼容性

需要支持 WebGL 的浏览器（Chrome、Edge、Safari、Firefox 均可）。

小屏设备会自动降低粒子数量（树 3 万），保证流畅。

## 许可

原仓库未声明许可证；本移植版本仅作个人学习与展示用途。原代码版权归 ZekangLi-Zico 所有。
