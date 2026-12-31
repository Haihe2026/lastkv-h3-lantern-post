# 星光邮船

一枚星星，两道桥墩。等在码头的小兔子，能收到船帆上那点光吗？

![折纸小船穿过两座桥，星光点亮码头](preview.gif)

[20 秒无声短片](demo.mp4) · [英文](README.md) · [提示词](prompts.md)

## 把桥藏起来看

下载[源文件包](https://github.com/Haihe2026/lastkv-h3-lantern-post/archive/refs/heads/main.zip)并解压，用浏览器打开 index.html。无需安装依赖。系统开启减少动态效果时，按 Play 播放。

1. 点 First arch 停在第 4 秒，关掉 Show arches。确认船帆上的星形印记、青绿色燕尾旗和船头折痕都在。
2. 把 Star 改成 Heart，重新勾选桥梁，点 Second arch 跳到 10.25 秒，再播放。小船驶出后看帆上的心形，留意它最后出现在哪盏灯上。
3. 把进度条拖到靠岸前后。船慢下来，尾迹逐渐消失。先是一束光从船帆飞向兔子身旁的灯，随后沿河的灯依次亮起。

房屋、桥墩和纸船共用一条时间轴，移动速度各不同。遮挡时船仍在水面上行进。关闭桥梁只去掉前景，适合逐帧查验。

## 自己做一组亮灯对比

保存[靠岸](before.png)和[点灯](after.png)，也可在 Arrival 与 Lights on 各点一次 Save frame，保存自己选的印记。进入 [Teruns 双图编辑器](https://teruns.com/before-after-studio?utm_source=github&utm_medium=lantern_post&utm_campaign=before-after-studio)，加载两张图，选 Side by side，展开 Adjust individual images 并完整显示两图，导出 PNG。站内做双图对比，连续运镜与隐藏桥梁留在本地网页。

## 与 LastKV-H3 的关系

[模型卡](https://huggingface.co/ZefanCai/LastKV-H3)、[作者文章](https://zefancai.com/en/blog/lastkv/)和[推理代码](https://github.com/Zefan-Cai/LastKV)介绍了自回归视频生成中的历史缓存共享。这里把长镜头连续性变成一道可目测的练习。影片与图像全部由原创 Canvas 代码绘制，未运行模型，没有验证上游的速度、显存或生成质量。

[更多动效练习](https://github.com/Haihe2026/awesome-ai-motion-examples) · 本项目的原创素材、代码和视频按 [MIT](LICENSE) 许可使用，未附模型权重、他人影片或音乐。
