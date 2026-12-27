SANDEVISTAN for GTA VI  -  v2.6.2
================================================================

[中文]

边缘行者风格的斯安威斯坦：慢放世界、真人 3D 残影、关闭时残影逐个飞回身体，
实战击杀自动升级 Mk.1 ~ Mk.5。

前置依赖
  - GTA6.Xbox v1.0.2.1（PC）+ VODKA v0.9.2，其中已包含 VISE（Luau 脚本运行库）。
  - 其他游戏版本未测试，部分功能会失效。
  - 仅供单人游戏。

安装
  1. 把压缩包里的 scripts 文件夹复制到游戏目录（vodka-launcher.exe 所在的文件夹），
     与原有的 scripts 合并，提示时选择覆盖。
  2. 最终应为：
       <游戏目录>\scripts\sandevistan.luau
       <游戏目录>\scripts\sandevistan\EdgeStart.wav / EdgeLoop.wav / EdgeExit.wav
  卸载：删除 sandevistan.luau 和 sandevistan 文件夹。

按键
  Home          开 / 关（能量用尽后再按 = 强行超频，消耗少量生命，面板可关）
  Ctrl + Home   设置面板（方向键选择和调整，Enter 切换，Backspace 关闭）

等级（击杀敌人自动升级，进度会保存）
  Mk.1    0 杀   10 秒 / 充满 22 秒
  Mk.2   10 杀   13 秒 / 充满 18 秒   附近敌人命中率和射速下降
  Mk.3   30 杀   17 秒 / 充满 14 秒   击杀回复能量
  Mk.4   60 杀   20 秒 / 充满 11 秒   开启时震退贴身敌人
  Mk.5  100 杀   23 秒 / 充满  8 秒   击杀回复生命，高亮更强
  能量条：提前关闭会保留剩余能量，并从剩余处继续回充，不扣血。
  只有能量用尽、回到 30% 之前强行开启才扣血，并得到半条能量。
  面板的 Free / showcase mode：不消耗能量、无限时长、自由选等级。

试验功能（默认全部关闭，在面板里开启；可能不稳定）
  Gentle aim help                瞄准时轻推视角靠近敌人头部
  Vehicle: faster too            开启期间你驾驶的车也加速
  Vehicle: afterimages           车辆模型残影（颜色和改装件与原车可能不同）
  Enemies with Sandevistan       部分敌人也有斯安威斯坦（Mk.1 ~ Mk.5），残血时会逃跑

可选：DualSense 触摸板下滑触发
  需另装 EnhancedTriggers。在它的菜单里，或关闭游戏后在 plugins\EnhancedTriggers.ini 中设置：
      swipe_down = key F13

可选：自己的脊柱图片
  新建文件夹 scripts\sandevistan\spine\，放入透明背景 PNG：
      01.png, 02.png, 03.png ...（两位数编号，从 01 开始，不断号，最多 99 张）
  一张 = 淡入淡出；多张 = 按序播放。之后在面板选 Look for the files again。

排查
  看游戏目录的 vise.log，搜索 sandevistan:

已知问题（欢迎社区大佬帮忙排查）
  - 持枪残影偶尔仍会出现“浮空黑枪”（残影本身已隐藏或淡出，但独立生成的武器道具仍偶发残留）。
    如了解 VISE/GTA6 下如何彻底绑定或同步销毁武器道具，欢迎在评论区或 Issue 指导！

音效来源
  原始 EdgeEnter.wav / EdgeExit.wav 取自 Cyberpunk 2077 模组
  《Edgerunners sandevistan enter and exit sounds》
  作者：Deppy（上传者：stahu112）
  来源：https://www.nexusmods.com/cyberpunk2077/mods/6107
  EdgeStart.wav 与 EdgeLoop.wav 由原始 EdgeEnter.wav 经 FFmpeg 处理而成（降调、拉长、低通滤波、循环拼接）。
  音效风格取自《赛博朋克：边缘行者》，原始素材权利归各自权利人所有。
  本模组为非官方爱好者作品，与 CD PROJEKT RED、TRIGGER、Rockstar Games 无关。


[English]

An Edgerunners style Sandevistan: the world slows down, real 3D afterimages follow you and
fly back into your body one by one when it ends. Kills level it up from Mk.1 to Mk.5.

Requirements
  - GTA6.Xbox v1.0.2.1 (PC) + VODKA v0.9.2, which already includes VISE (the Luau script runtime).
  - Other game versions are untested; parts will not work there.
  - Single player only.

Installation
  1. Copy the scripts folder from this archive into the game folder (where vodka-launcher.exe is),
     merge it with the existing scripts folder and overwrite when asked.
  2. The result:
       <game folder>\scripts\sandevistan.luau
       <game folder>\scripts\sandevistan\EdgeStart.wav / EdgeLoop.wav / EdgeExit.wav
  Uninstall: delete sandevistan.luau and the sandevistan folder.

Keys
  Home          on / off (again after the energy ran out = emergency start for a little health; can be disabled)
  Ctrl + Home   settings (arrows select and change, Enter switches, Backspace closes)

Levels (killing enemies levels it up, progress is saved)
  Mk.1    0 kills   10 s / refill 22 s
  Mk.2   10 kills   13 s / refill 18 s   enemies nearby shoot less often and less well
  Mk.3   30 kills   17 s / refill 14 s   kills give energy back
  Mk.4   60 kills   20 s / refill 11 s   pushes back enemies next to you at the start
  Mk.5  100 kills   23 s / refill  8 s   kills restore health, stronger highlight
  Energy bar: switching off early keeps what is left, and it refills from there. No health cost.
  Only an emergency start, after it ran out and before 30 % are back, costs health. It gives half a bar.
  Free / showcase mode in the settings: no energy use, no time limit, any level.

Experimental (all off by default, switch them on in the settings; may be unstable)
  Gentle aim help                a light push of the view towards an enemy's head while aiming
  Vehicle: faster too            the vehicle you drive speeds up as well
  Vehicle: afterimages           copies of the vehicle model (paint and parts may differ)
  Enemies with Sandevistan       some enemies have one too (Mk.1 to Mk.5) and flee when badly hurt

Optional: DualSense touchpad swipe down
  Needs EnhancedTriggers. Set this in its menu, or in plugins\EnhancedTriggers.ini with the game closed:
      swipe_down = key F13

Optional: your own spine pictures
  Create the folder scripts\sandevistan\spine\ and put PNG files with transparency into it:
      01.png, 02.png, 03.png ... (two digits, from 01, no gaps, 99 at most)
  One picture fades in and out, several are played in order. Then choose Look for the files again.

Troubleshooting
  Search vise.log in the game folder for sandevistan:

Known Issues (Help Wanted)
  - Occasional floating gun props: weapon copies attached to afterimages may rarely remain visible
    after their parent afterimage fades or hides. PRs / tips from VISE modders are very welcome!

Sound credits
  Original EdgeEnter.wav / EdgeExit.wav are from the Cyberpunk 2077 mod
  "Edgerunners sandevistan enter and exit sounds"
  Created by Deppy (uploaded by stahu112)
  Source: https://www.nexusmods.com/cyberpunk2077/mods/6107
  EdgeStart.wav and EdgeLoop.wav were processed from EdgeEnter.wav using FFmpeg
  (pitch-shifted, stretched, low-pass filtered, and looped).
  Inspired by Cyberpunk: Edgerunners; all rights to original materials remain with their respective owners.
  Unofficial fan work, not affiliated with CD PROJEKT RED, TRIGGER, or Rockstar Games.
