# 运动中的三角函数 · Manim 数学微课

单位圆上的点转过一周，正弦曲线为什么恰好走完一个周期？这节微课从角和弧度讲起，用同一个运动点把圆上的坐标和函数图像联系起来。

**[在哔哩哔哩观看微课](https://www.bilibili.com/video/BV1QCTWzdEiJ/)** · [设计与开发文档](2024067804-03设计与开发文档/2024067804-设计与开发文档.pdf) · [仓库内的演示视频](2024067804-04作品演示视频/2024067804-演示视频.mp4)

作品获 **2024 年大学生计算机设计大赛市级一等奖、国家级三等奖**。

[![三角函数数学科普微课封面](./封面.png)](https://www.bilibili.com/video/BV1QCTWzdEiJ/)

## 从一段动画读懂代码

先看 [正弦动画片段](2024067804-02素材与源码/素材/动画素材/动画素材/SIN.mp4)，再打开 [SIN.py](2024067804-02素材与源码/源代码/SIN.py)。在 `move_dot_and_draw_curve` 里，`add_updater` 让点沿圆周移动，`always_redraw` 持续更新连接线和曲线。曲线上的点和圆上的点保持同一高度，横坐标记录转过的角度。

| 想看什么 | 对应场景 |
| --- | --- |
| 弧长和角度怎样联系起来 | [Radian](2024067804-02素材与源码/源代码/Radian.py) · [UnitCircle](2024067804-02素材与源码/源代码/UnitCircle.py) |
| 正弦、余弦和正切的图像怎样生成 | [SIN](2024067804-02素材与源码/源代码/SIN.py) · [COS](2024067804-02素材与源码/源代码/COS.py) · [TAN](2024067804-02素材与源码/源代码/TAN.py) |
| 怎样用对称性理解诱导公式 | [Induction_Formula](2024067804-02素材与源码/源代码/Induction_Formula.py) |
| 看完后练一练 | [思考题 PDF](2024067804-02素材与源码/素材/思考题.pdf) · [题目源码](2024067804-02素材与源码/源代码/Thinking_problem.md) |

## 单独渲染正弦场景

准备 Python、Manim Community、支持中文的系统字体，以及供 `MathTex` 使用的 LaTeX 和 `dvisvgm`。从仓库根目录执行以下命令。

```sh
python -m pip install manim
cd "2024067804-02素材与源码/源代码"
python -m manim -ql SIN.py SIN
```

`-ql` 适合快速预览。渲染结果在当前目录的 `media/videos/` 下，终端也会打印路径。要渲染余弦场景，把命令末尾换成 `COS.py COS`。完整微课还包含旁白和后期剪辑。

也可以看看我的另一个数学动画项目 [用最小二乘法理解线性回归](https://github.com/hunter23912/manim-linear-regression)。
