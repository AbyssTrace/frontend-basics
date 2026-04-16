# 3D模型展示页面使用说明

# 更新日志

## 2026.4.16

1.修复模型在竖直方向旋转时只能旋转180度的Bug，现已实现对模型水平及竖直方向进行连续旋转

2.增加手动调整模型爆炸后位置的功能，在调整位置后需下载保存`exploded_positions.json`文件，并放到项目的models文件夹中

3.为解决edge浏览器使用右键拖动模型会触发鼠标快捷手势的问题，优化模型拖动控制，兼容了shift键+鼠标中键和ctrl键+鼠标中键拖动模型（对应Creo和SolidWorks软件操作）

4.调整模型鼠标滚轮放大缩小方向，适配Creo和SolidWorks软件操作，鼠标向上滚动缩小，鼠标向下滚动放大

5.**gl格式注意事项**：目前代码使用以为mesh进行分组而非node分组的方式进行爆炸，所以如果出现装换后的模式爆炸除了很多个零件的情况请检查导出glb文件时的配置:

- 尝试将Node name format和Mesh name format改为Product
- 导出stp时不要选择外观和层，先正常导出stp，再对导出后的stp上色保存再导出stp并勾选上外观和层，这样就没有层的对mesh的影响
- 以上操作都是为了爆炸1个零件等于1mesh使得爆炸时的零件于最初设计时的意图相同

## 2026.4.11

1.提交初始版本，支持显示再html中显示3d模型，使用格式为glb

2.注意事项：笔者使用的是creo进行建模设计，导出文件是没有glb格式的，所以笔者是先导出stp格式的文件，这里导出stp时注意要保留零件层级和外观颜色，同时不要导出建模时的辅助面组。然后将stp格式的文件用CADAssistant装换为glb格式文件。同时CADAssistant在导出时配置不好还可能导致爆炸图爆炸成很多面片的情况。下面时笔者导出时使用的配置：


| 选项 | 必须选择的参数 | 核心作用 |
| :--- | :--- | :--- |
| Transformation format（变换格式） | **Mat4** | 【必选】完整保留Creo装配体的零件层级、位置关系，不会像Compact压缩模式那样丢失装配结构，是机械装配体导出的唯一稳定选择 |
| Node name format（节点名称格式） | **Instance** | 直接保留Creo里的零件实例名（01_00、02_00），让代码精准识别每个独立零件 |
| Mesh name format（网格名称格式） | **Instance** | 绑定零件所有曲面网格，配合合并面开关，合并为1个完整Mesh |
| Export UV for elements without texture maps | 保持关闭（灰色） | 无纹理贴图，开启仅增加文件体积，无作用 |
| Merge faces within the same part | **必须开启（蓝色高亮）** | 【核心】合并同一零件的所有曲面，解决炸成碎片问题，1个零件对应1个Mesh |
| Merge faces within 16-bit indices limit | 开启（蓝色高亮） | 优化网格，提升加载渲染速度，不破坏零件结构 |



CADAssistant官网：[CADAssistant](https://www.opencascade.com/products/cad-assistant/)

