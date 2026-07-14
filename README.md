# Quest 3 + NDI Calibration — 3D Models

**English** | [中文](README.zh-CN.md)

This repository provides 3D-printable parts and reference assets for calibrating **Meta Quest 3** with an **NDI** optical tracking system. Software and calibration code are still being organized.

## Overview

![Coordinate transformation diagram](src/coordinate%20transformation.jpg)

Demo: [ndiQuest60hz.mp4](src/ndiQuest60hz.mp4) (60 Hz NDI + Quest 3 tracking)

## Quest 3 ↔ DRF Connector

Quest 3's curved shell makes it difficult to attach a DRF (Dynamic Reference Frame) directly. We used a [Quest 3 shell scan from Cults3D](https://cults3d.com/en/3d-model/gadget/oculus-meta-quest-3-3d-scan-model) and modeled a connector in Blender: one side conforms to the Quest curve, the other is flat for DRF mounting.

![HMD with DRF](src/HMDwithDRF.jpg)
![Connector design](src/connectionQuestDRF.png)

| File | Description |
|------|-------------|
| [connection_quest_DRF.stl](models/connection_quest_DRF.stl) | 3D-printable mesh |
| [connection_quest_DRF.blend](models/connection_quest_DRF.blend) | Blender project |

The DRF shown in the photos comes from [I-STAR/DRF](https://github.com/I-STAR/DRF). Attach with hot glue.

## Checkerboard Calibration Plate

A perforated aluminum sheet holds ball mounts fixed with screws and nuts. The mounts are 3D-printed; the checkerboard can be printed or purchased (we used a glass-based board bonded with epoxy AB glue). Holes on the ball holder accept screws for DRF attachment.

![Checkerboard setup](src/checkboard.png)

| File | Description |
|------|-------------|
| [BallHolder.STL](models/BallHolder.STL) | Ball holder — print file |
| [BallHolder.SLDPRT](models/BallHolder.SLDPRT) | Ball holder — SolidWorks source |
| [aluminium_sheet.DWG](models/aluminium_sheet.DWG) | Aluminum plate — CAD drawing |

## Repository Layout

```
├── models/     # 3D models and CAD files (tracked by Git LFS)
├── src/        # Images and demo video
└── README*.md  # Documentation (EN / 中文)
```

## Git LFS

Large binary files (`.stl`, `.blend`, `.mp4`, `.SLDPRT`, `.DWG`) are stored with [Git LFS](https://git-lfs.com/). After cloning:

```bash
git lfs install
git clone <repo-url>
```

If you already cloned without LFS, run `git lfs pull` to fetch the actual file contents.

## License

Add a license file if you plan to open-source this project.
