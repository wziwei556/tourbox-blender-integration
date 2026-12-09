# TourBox × Blender — Scene Switching

Move your mouse between Blender editors. TourBox Console selects the matching subpreset automatically.

**Windows · Unofficial integration · Free public beta**

## Download

[Get the latest release](https://github.com/wziwei556/tourbox-blender-integration/releases) and choose one language package:

| Language | Download file |
| --- | --- |
| English | `TourBox_Blender_en_US.zip` |
| 简体中文 | `TourBox_Blender_zh_CN.zip` |
| 日本語 | `TourBox_Blender_ja_JP.zip` |
| 한국어 | `TourBox_Blender_ko_KR.zip` |

Download the ZIP from **Assets**. GitHub’s automatically generated “Source code” archives are not the installer.

## What it does

- Switches subpresets based on the editor under your mouse and its mode, rather than the workspace tab.
- Keeps the expandable preset list and control editing in TourBox Console.
- Provides **Basic** (some common assignments) and **Blank** (named groups with no assignments).
- Includes installation, preset replacement, import and uninstall scripts.

## Quick start

1. Run Blender and TourBox Console at least once. Save your Blender work and close Blender.
2. Extract the downloaded ZIP completely.
3. Double-click `Install.cmd`. Enter **1** for Basic or **2** for Blank, then press Enter.
4. If prompted, select the folder containing `TourBox Console.exe`.
5. Wait for installation to finish, then reopen Blender.
6. Expand the Blender preset in Console and move the mouse between editors to check switching. Configure your controls in Console as usual.

Read the included user guide for detailed steps and recovery instructions.

## The 14 preset groups

| Group | Editors / modes |
| --- | --- |
| 01 Object and Pose | 3D Viewport: Object / Pose |
| 02 Geometry Editing | 3D Viewport: Edit, except Grease Pencil |
| 03 Sculpt and Paint | Sculpt / paint / Grease Pencil; Image Editor Paint |
| 04 UV and Images | UV Editor; Image Editor View / Render Result |
| 05 Shader Nodes | Shader Editor |
| 06 Geometry Nodes | Geometry Node Editor |
| 07 Compositing | Compositor |
| 08 Timeline | Timeline / Dope Sheet / Action Editor, except Mask |
| 09 Curves and NLA | Graph Editor / NLA Editor |
| 10 Properties and Outliner | Properties / Outliner |
| 11 Files and Assets | File Browser / Asset Browser |
| 12 Video and Tracking | Video Sequencer / Movie Clip Editor / Mask |
| 13 Text | Text Editor / Python Console / Info |
| 14 Default | Spreadsheet / Preferences / other or unrecognized contexts |

Default starts empty. Menus and temporary pop-ups are not separate tracked editors. See the included guide for the complete rules.

## Installation and removal

This is **not an official TourBox feature**. Installation adds a Blender startup module and a Console adapter, changes Console launch configuration, and creates a preset group. It does not bundle the official Console application.

Save your work and close Blender before installation, replacement or removal. `Uninstall.cmd` removes the integration and keeps the presets in Console.

**Changing between Basic and Blank replaces this group’s mappings. Export edited presets first.** Import also resets groups without supplied files to the chosen edition; it is not a partial merge.

## Feedback

This is an early public test. Please report your Blender version, Console version, the affected editor and steps to reproduce in [Issues](https://github.com/wziwei556/tourbox-blender-integration/issues). Please remove private paths and project details from logs or screenshots.

Japanese and Korean text has not yet received native-speaker review; wording feedback is welcome.

## 简体中文

鼠标移到 Blender 不同编辑器时，自动选择对应的 TourBox Console 子预设，保留原有小箭头和键位编辑。下载 Releases 中的中文 ZIP，完整解压后运行 `Install.cmd`，输入 1（基础）或 2（空白）。详细步骤见包内《使用说明.txt》。暂时免费，欢迎反馈。

## 日本語

Blenderでマウスを置いたエディターに合わせて、TourBox Consoleのサブプリセットを自動で切り替えます。Releasesから日本語版ZIPをダウンロードし、展開して `Install.cmd` を実行してください。詳しい手順は同梱の「お読みください.txt」をご覧ください。現在は無料で試用できます。

## 한국어

Blender에서 마우스가 놓인 에디터에 따라 TourBox Console의 하위 프리셋을 자동으로 전환합니다. Releases에서 한국어 ZIP을 내려받아 압축을 풀고 `Install.cmd`를 실행하세요. 자세한 방법은 포함된 `사용설명.txt`를 확인해 주세요. 현재 무료로 사용해 볼 수 있습니다.
