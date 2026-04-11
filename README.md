# frontend-basics

2026.4.11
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


