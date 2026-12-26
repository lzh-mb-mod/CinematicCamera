# Cinematic Camera

该mod让你可以在录制游戏电影时调整相机参数。

## 功能
- 调整[`RTS Camera`](https://www.nexusmods.com/mountandblade2bannerlord/mods/355)中的相机的视野，景深，移动速度。

- 可选地将玩家角色设为无敌，以避免其偶然阵亡。

- 保存配置：保存配置的文件夹为`(user directory)\Documents\Mount and Blade II Bannerlord\Configs\RTSCamera\`

  配置保存在文件`CinematicCameraConfig.xml`中。

  你可以修改配置，但如果你编辑有误或配置文件被移除，配置会被初始化为默认内容。

## 前置要求
- [`RTS Camera`](https://www.nexusmods.com/mountandblade2bannerlord/mods/355)

本分支适配游戏 v1.3.15 和已发布的 [RTS Camera v5.3.42](https://github.com/lzh-mb-mod/RTSCamera/releases/tag/release-v5.3.42-for-bannerlord-v1.3.15)，MissionLibrary 固定为该发布版使用的提交。

游戏 v1.3.15 使用 `v1.3.15` 分支，v1.4.8 使用 `v1.4.x` 分支，v1.5.7 使用 `v1.5.7` 分支（`master` 和 `beta` 也同步至此版本）。

## 如何安装
1. 请先下载安装前置mod[`RTS Camera`](https://www.nexusmods.com/mountandblade2bannerlord/mods/355)。

2. 复制`Modules`文件夹到砍二的安装目录下（例如`C:\Program Files\Steam\steamapps\common\Mount & Blade II Bannerlord - Beta`)，和砍二本体的Modules文件夹合并。
   
   或者你可以使用Vortex来自动安装。

## 加载顺序
- `Cinematic Camera`的加载顺序应当在`RTS Camera`之后。

## 如何使用
- 启动游戏启动器，并选择单人模式(Singleplayer)。在Mods选项卡中勾选`RTS Camera`和`Cinematic Camera`并点击`Play`。

  注意：请确保`Cinematic Camera`加载顺序在`RTS Camera`之后。目前官方启动器的加载顺序是错误的。你可以使用启动器修复mod或使用Vortex来对mod自动排序。

- 之后正常进行游戏。

- 进入关卡（即进入场景）后：

  - 默认情况下按`L(字母)`键，然后点击`扩展：电影摄像机设置`来打开本mod的菜单，你可以在其中访问本mod的所有选项。

  - 所有的选项都应用在RTS相机中。默认情况下你可以按`F10`来启用它。详细信息请阅读`RTS Camera`的说明。

## 解决问题
- 若启动器无法启动：

  - 卸载所有第三方mod，然后一个个重装它们来找出哪个mod导致了启动器不能启动。

- 若提示"Unable to initialize Steam API":

  - 请先启动Steam，并确保砍二在你登录的Steam账号的库中.

- 若mod启动后游戏崩溃：

  - 请确保加载顺序正确。

  - 请取消载入该mod并等待mod更新。

    你可以选择告诉我重现崩溃的步骤。

## 联系我
* 请发邮件到：lizhenhuan1019@qq.com
