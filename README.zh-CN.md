# Quest 3 + NDI 标定 — 3D 模型

[English](README.md) | **中文**

本仓库提供 **Meta Quest 3** 与 **NDI** 光学跟踪系统标定所需的 3D 打印件与参考资料。标定相关代码仍在整理中。

## 概览

![坐标转换示意图](src/coordinate%20transformation.jpg)

演示视频：[ndiQuest60hz.mp4](src/ndiQuest60hz.mp4)（60 Hz NDI + Quest 3 跟踪效果）

## Quest 3 ↔ DRF 连接件

Quest 3 外壳为曲面，不易直接粘贴 DRF（动态参考架）。我们从 [Cults3D 的 Quest 3 扫描模型](https://cults3d.com/en/3d-model/gadget/oculus-meta-quest-3-3d-scan-model) 出发，在 Blender 中建模：一侧贴合 Quest 曲面，另一侧平整，便于安装 DRF。

![头戴设备与 DRF](src/HMDwithDRF.jpg)
![连接件设计](src/connectionQuestDRF.png)

| 文件 | 说明 |
|------|------|
| [connection_quest_DRF.stl](models/connection_quest_DRF.stl) | 可 3D 打印的网格文件 |
| [connection_quest_DRF.blend](models/connection_quest_DRF.blend) | Blender 工程文件 |

图中 DRF 来自 [I-STAR/DRF](https://github.com/I-STAR/DRF)，可使用热熔胶粘接。

## 棋盘格标定板

使用带孔的铝板，通过螺钉螺母固定小球支架（3D 打印件）。棋盘格可自行打印或购买（我们使用玻璃基板棋盘格，以环氧树脂 AB 胶固定）。小球支架上的孔用于螺丝固定 DRF。

![棋盘格标定板](src/checkboard.png)

| 文件 | 说明 |
|------|------|
| [BallHolder.STL](models/BallHolder.STL) | 小球支架 — 打印文件 |
| [BallHolder.SLDPRT](models/BallHolder.SLDPRT) | 小球支架 — SolidWorks 源文件 |
| [aluminium_sheet.DWG](models/aluminium_sheet.DWG) | 铝板 — CAD 图纸 |

## 目录结构

```
├── models/     # 3D 模型与 CAD 文件（由 Git LFS 管理）
├── src/        # 图片与演示视频
└── README*.md  # 文档（英文 / 中文）
```

## Git LFS

较大的二进制文件（`.stl`、`.blend`、`.mp4`、`.SLDPRT`、`.DWG`）通过 [Git LFS](https://git-lfs.com/) 存储。克隆仓库后：

```bash
git lfs install
git clone <仓库地址>
```

若已克隆但未拉取 LFS 内容，可执行 `git lfs pull`。


