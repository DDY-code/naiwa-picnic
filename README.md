# 奶蛙 · 草地野餐

三渲二（赛璐璐）风格的奶蛙角色和阳光草地野餐场景，用 Blender 4.5 制作。角色按参考三视图建模，场景、材质、灯光全部程序化生成，没有外部模型和贴图。本模型为MiniMax M4测试结果

![成片](images/final.png)

## 角色与参考图

上排是参考图和按它建出来的模型（A 字站姿，侧视 / 正视 / 背视），下排是成片里的姿势（一只手挥手，一只手自然下垂）。与参考图的轮廓重合度（IoU）约 0.93–0.94。

![参考图与模型对照](images/reference_vs_model.png)

## 模型多角度

直立版角色（胳膊自然下垂）六个角度：

| 正面 | 斜前（面朝画面左） | 斜前（面朝画面右） |
| --- | --- | --- |
| ![正面](images/upright_front.png) | ![斜前](images/upright_front_left.png) | ![斜前](images/upright_front_right.png) |
| 侧面 | 背面 | 上半身 |
| ![侧面](images/upright_side.png) | ![背面](images/upright_back.png) | ![上半身](images/upright_upper.png) |

## 场景布局

高机位俯瞰，看草地、野花带和野餐垫的相对位置。

![场景俯瞰](images/scene_overview.png)

## 文件

| 文件 | 内容 |
| --- | --- |
| `naiwa_picnic.blend` | 完整场景：角色、草地、野花、树、小屋、野餐垫和道具、灯光与相机，约 16 MB |
| `naiwa_upright.blend` | 单独的角色模型（直立版），约 3 MB |
| `images/` | 上面这些渲染图 |

两个 .blend 都没有外部依赖，Blender 4.5 直接打开即可。材质是赛璐璐着色，打开后把 3D 视图切到渲染预览，就能看到和成片一样的效果。

## 规格

- 成片 3840×2160，128 采样，EEVEE Next
- 场景 47 个对象、约 54 万顶点、58 个材质

## 制作说明

模型由 MiniMax M4 生成。
