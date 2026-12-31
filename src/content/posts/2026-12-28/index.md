---
title: 【速报】字体社区乱象大冲击：请停止使用《汀鹭文楷》《Anthropic Sans CJK Extension》等虚假开源字体
published: 2026-12-28
updated: 2026-12-31
pinned: false
image: "./cover.jpg"
lang: zh-CN
description: "偷来的火能照亮一时的便利，烧掉的却是整个生态的信誉。"
tags: ["乱象", "字体", "版权", "虚假开源", "仓耳今楷", "OPPO Sans", "Anthropic"]
category: 讨论
draft: false
---
:::NOTE[转载须知]  
本篇文章已在哔哩哔哩发表视频版本，微信公众号发表文章版本，欢迎转载，转载需标注原作者。
:::

嗨，大家好，这里是仲代骆驼 Magmeta。很抱歉如此仓促出现在大家面前。事发突然，文章<sup>(1)</sup>只能紧急加更。

说到开源字体，我们脑海中总能浮现出那些耳熟能详的名字，《得意黑》《霞鹜文楷》《无界黑》……它们之所以广受欢迎，除了字形美观，更重要的原因是允许修改、免费商用，不必担心哪天突然收到一封律师函。

然而诸位可曾想过，你所使用的开源字体，未必真的是开源字体？**近期<ruby>某博主<rp>（</rp><rt>Euphrosina</rt><rp>）</rp></ruby>发布的多款字体项目，正披着开源字体的皮，实际上在诱骗许多不知情的用户，使用换了皮的版权字体。**
<div align="center">

![涉事字体项目《汀鹭文楷》宣传片截图](./TingLuWenKai_cover.jpg)
![涉事字体项目《Anthropic Sans CJK Extension》宣传片截图](./Anthropic_CJK_cover.png)
涉事字体项目宣传片截图
</div>

一些字体爱好者在聊天过程中发现，近期发布并更新的 GitHub 项目《汀鹭文楷》疑似未经授权使用「仓耳今楷」并以 SIL OFL 1.1 授权分发，并配以相关视频宣传。该视频不直接托管字体文件，但在公开宣传这一未经仓耳字库核实的 OFL 授权，并通过置顶评论和简介把观众引向其 GitHub 仓库，分发这一侵权产物。得知此事后，一些用户曾通过相关视频评论区、仓库 Issue 等途径揭露此问题，但相关评论均被删除，话题（Issue）以及讨论（Discussion）功能被关闭，试图让使用者在收到版权方的律师函后投诉无门、售后无路，其心可诛！

<div align="center">

![涉事项目《汀鹭文楷》曾提出过的 Issue](./TingLuWenKai_Issue.jpeg)  

![涉事项目《汀鹭文楷》曾提出过的 Discussion](./discussion_2_1.jpeg)
部分群众曾在相关项目仓库提出质疑

![涉事博主的回复有明显 AI 风格](./reply_to_issue.png)  
涉事博主的回复有明显 AI 风格

![Issue 开启后的次日被关闭](./afterwords-2026-12-22.jpg)
提出问题后的次日，相关质疑评论被删除，功能被关闭

</div>

> 以下两张图片作为事件的后续补充，在 B 站视频版本和公众号文章版本均不包含。
> 
> <div align="center">
>
> ![后续回复 1](./discussion_2_2.png)
> 
> ![后续回复 2](./discussion_2_3.png)
> 
> 作者后续回复疑似真情流露，但是仍在使用「未成年」「抑郁症」等相关借口试图回避此类问题。  
> 作者不是意识到错误了，而是知道自己要完了。
> </div>

尽管部分讨论在 Issue 功能关闭前得到了答复，亦有邮箱记录留痕，但其回复语言有明显 AI 风格，态度敷衍、毫无诚意。由此可见，该博主不仅对此问题毫不关心，甚至用 AI 接管大脑，尝试回避和掩盖这类问题。但版权问题并不会随着掩盖而消失。

随后，一些字体爱好者辨认出《汀鹭文楷》实质上是商业需授权的《仓耳今楷 05 W03/W04》<sup>(2)</sup>，并经由「求字体网」等字体辨识网站，进一步验证了盗作猜想的正确性。随后，部分人员使用 FontDiff、FontTools 等工具，对字体字形、文件内部结构同原作逐项比对，最终得出结论：《汀鹭文楷》实质上就是《仓耳今楷 05 W03/W04》的改名换壳。

<div align="center">

![字体网站辨认《汀鹭文楷》实际上是《仓耳今楷》](./font_recognition.png)

经由字体网站辨认《汀鹭文楷》实际上是商用需授权的《仓耳今楷》

![使用 FontDiff 工具进行字形比对的结果](./fontdiff_compared.jpg)

字体工具验证结果表明，涉事字体与对照组字形重合度达到惊人的 100%
</div>

该仓库的 README、字段说明及 OFL.txt 将字体作者写为「穗穗念」，以 SIL Open Font License 1.1 发布，并声明保留字体名「汀鹭文楷」「TingLuWenKai」。仓库的 GitHub 许可标识也被识别为 OFL-1.1.

此外，该博主的《Anthropic Sans CJK Extension》项目中缝合了英文字体 Anthropic Sans 和中文字体 OPPO Sans 这两款不开源的字体，并以 OFL 协议发布，而根据 OPPO Sans 的使用条款，使用过程中不能对字体进行改编或二次开发。这无疑也违反了 OPPO Sans 的使用条款。

<div align="center">

![OPPO 开放平台上关于 OPPO Sans 的使用条款](./oppo_sans_license.png)

OPPO 开放平台上关于 OPPO Sans 的使用条款，其中规定不得改编字体或二次开发
</div>

相关对比报告及验证方法已放在文末<sup>(3)</sup>，想进一步了解的观众可以自行前往查阅。

该博主将商业需授权的字体稍作修改，调整字体信息，即当作开源字体，并以 OFL 协议发布，这一行为不仅违反了协议的相关内容，更是侵犯了原版权方的著作权。作为一名尊重字体版权的开源字体爱好者，我对此明确表示强烈抵制！

经过多方交叉验证，我想借此机会提醒各位：《汀鹭文楷》字形高度碰瓷版权字体「仓耳今楷」，而《Anthropic Sans CJK Extension》也违反了 OPPO Sans 的使用条款，商业使用有极高的风险，加之原博主有删除评论、使用 AI 套路化回复、关闭 issue 等异常行为。如看到这篇文章的您有在商用场合使用免费字体的需求，请务必不要使用上述字体！

开源本应是「让用户安心使用」的代名词，但这一事件突发得太快，快到来不及为此细致展开。这一行为的恶劣程度，甚至比字体倒卖还要严重。字体倒卖尚可通过拒绝付款、按下举报键来规避，但当今字体早已成为信息时代不可或缺的一部分，字体厂商的维权行动早已人尽皆知，又有谁希望在使用开源字体的过程中，突然收到一张律师函，等到追究责任时，字体背后的人却早已删库跑路？

<div align="center">

> **请把开源还给真正遵循开源协议的字体**  
> **但愿世间再无虚假开源字体**

</div>

## 附录 1 | 参考文献
1. [OPPO Sans 4.0 字体](https://open.oppomobile.com/documentation/page/info?id=13223)
2. [仓耳今楷 05 W04](https://www.tsanger.cn/product/48)
3. [仓耳字库免费商用字体](https://www.tsanger.cn/107.html)
4. [仓耳字库商业授权](https://www.tsanger.cn/2.html)
5. [相关比对分析报告及截图留档](https://github.com/Des-Magmeta/Font-and-prooF/tree/main/Images/Fake-Open-source)
6. [霞鹜《年终几个「普罗米修斯」式字体项目：它们照亮了什么，又烧掉了什么？》](https://mp.weixin.qq.com/s/lGsTApRbXJvYx8lz4B-ojw)
6. 涉事字体介绍视频：
- AnthropicSans-CJK-Extension：BV1v9kDz4Ehf
- MoSans：BV18pSTz5Euh
- 汀鹭文楷：~~BV1YcUfz4ESj~~（已失效）

## 附录 2 | 事件后续
1. 《汀鹭文楷》`Euphrosina/TingLuWenKai`原存储库在 2026 年 12 月 30 日 00:50 (UTC+8) 时被发现已删除或隐藏。根据作者自述，删除于 2026 年 12 月 29 日中午 (UTC+8) 。  
2. 《Anthropic Sans CJK Extension》`Euphrosina/AnthropicSans-CJK-Extension`原存储库在 2026 年 12 月 30 日 05:36 (UTC+8) 时被发现已删除或隐藏。根据作者自述，该仓库在 2026 年 12 月 29 日中午 (UTC+8) 被设为仅自己可见。
3. 编者发现，始于最晚 2026/12/30 16:11 (UTC+8)，《汀鹭文楷》相关视频已被设为仅自己可见。尽管涉事视频在后续被隐藏，涉事视频及其相关信息已存档，以保留证据真实存在于此事件。

## 附录 3 | 注释
1. 本文章附有视频版本，可通过 BV1eg2Ez3E5G 查看正片；
2. 《仓耳今楷 05 W03/W04》：涉事项目《汀鹭文楷》包含两个字重，其中涉事组的 Regular 对应《仓耳今楷 05》的 W04 字重，Light 则对应 W03；
3. 相关对比报告内容见下列仓库，具体查看方法见下图。
  ::github{repo="Des-Magmeta/Font-and-prooF"}
  ![](./direction.jpg)
  > 修正：第二步当中的子目录应为`Images/Fake-Open-source`。