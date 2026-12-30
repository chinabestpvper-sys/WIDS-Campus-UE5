# 武汉设计工程学院 · 藏龙岛校区

**项目作者与制作人 [@chinabestpvper-sys](https://github.com/chinabestpvper-sys)**

Unreal Engine 5.9 · 第一人称校园漫游 · 写实版 2.0

从得一堂广场出发，穿过拱廊，走上图书馆的大阶梯。沿荷池小桥走向天鹅湖木栈道，或在学生街和运动场之间自由漫游。

![得一堂广场的 UE5 实机画面](Docs/deyitang.png)

## 打开和运行

1. 克隆仓库，或下载 ZIP 后完整解压。保留 Config、Content 和 Build 的目录结构。
2. 使用 Unreal Engine 5.9 打开根目录的 [CampusWalk.uproject](CampusWalk.uproject)。首次打开需要等待着色器编译。
3. 默认关卡为 `/Game/Campus/Maps/Wuhan`。点击编辑器的“运行”，再点击游戏画面，用鼠标环顾四周。

| 操作 | 按键 |
| --- | --- |
| 移动、跑步、跳跃 | WASD 或方向键、按住左 Shift、空格 |
| 查看校园导览、切换提示 | 按住 M、按 H |
| 回到得一堂、前往校门 | R、G |
| 切换十个校园地点 | 主键盘 1 到 9、0 |
| 释放鼠标、退出预览 | Shift + F1、Esc |

[校园导览](校园导览.png) · [地点快捷键与游览路线](漫游操作说明.txt)

## 继续开发

本项目使用蓝图实现交互。打开内容浏览器，进入 `Content/Campus`，即可修改角色、界面、场景和材质。

| 目录 | 编辑内容 |
| --- | --- |
| [Play](Content/Campus/Play) | BP_Walker 控制移动、跳跃、脚步和地点切换，BP_Guide 绘制导览，BP_CampusMode 配置游戏模式 |
| [Maps](Content/Campus/Maps) | Wuhan 主地图和九个分区关卡。在“窗口 → 关卡”中切换编辑分区 |
| [Geo](Content/Campus/Geo) 和 [Materials](Content/Campus/Materials) | 建筑、植被、道路、湖面与材质节点 |
| [UI](Content/Campus/UI) 和 [Audio](Content/Campus/Audio) | 导览图、位置箭头、操作提示与音效 |

## 复原范围与来源

这是按公制制作的校园室外漫游作品。建筑高度、背立面、植被和部分道路细节依据有限资料推定，未经校方测绘验收。工程含可编辑资产，未附引擎、打包程序或私人原片。

地图数据 © [OpenStreetMap contributors](https://www.openstreetmap.org/copyright)，采用 [ODbL](https://opendatacommons.org/licenses/odbl/1-0/)。部分材质取自 Poly Haven，部分纹理由生成工具辅助制作。

[工程与校核说明](工程与校核说明.txt) · [素材来源与说明](素材来源与说明.txt) · [地图数据与署名](地图数据/坐标与署名.txt)
