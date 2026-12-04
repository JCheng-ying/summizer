# Video Friday: The Robot You’ll Want to Hug
https://spectrum.ieee.org/video-friday-general-purpose-robot

这周的 Video Friday 大部分是演示视频，标题说的 Verne Robotics 的 Ardan（"你会想抱一下的机器人"）只有外观设计和定位的介绍，没有技术或商业数据。真正值得记一下的是几条和"机器人到底有没有在干活"相关的信息。

第一条是 Boston Dynamics 的 Stretch。文章指出，Stretch 自 2022 年首次商业部署以来，已经从卡车车厢和集装箱里卸下了 5000 万箱货物。这是一个累计的真实作业量，而不是演示次数，说明卸货这种结构化程度较高的物流环节已经进入规模化运营。第二条是 Sunday Robotics 的家用机器人 Memo，视频称它今年秋天进入此前从未见过的家庭环境，开箱即用，自主率达到 99.8%。这个数字是公司自己给出的，统计口径（按时间、按任务还是按动作）文章没有说明，只能当作未经验证的宣传数据。第三条是 MoiréSkin 触觉皮肤：传感器表面有两层互成角度的细条纹，形成莫尔条纹，通过观察条纹变化测量内部压力和接触区域轮廓。原型可以感知一张便利贴的重量，定位接触区域的误差大约是一根头发丝的宽度；装到一台 50 美元的乐高机器人上后，可以抓起草莓而不捏碎，还能感知杯子装水时重量增加并自动加大握力。另外还有日本番茄种植公司 Tokuiten 为解决自家问题开发的采摘机器人，现在开始推广到其他农场。

个人看法：MoiréSkin 这一条和之前 [Ultrasound offers a scalable path to tactile intelligence for physical AI](2026-09-15-ultrasound-offers-a-scalable-path-to-tactile-intelligence-for-physical-ai.md) 以及 RoboReward 那篇讲的是同一个瓶颈：视觉看不出抓力度，草莓和纸杯在图像里差不多，决定成败的是压力。用摄像头读莫尔条纹来测力，相当于把触觉问题转成视觉问题，成本可以很低，这对机器人板块里的灵巧手和末端执行器是一个值得关注的方向，但它仍是研究原型。Stretch 的 5000 万箱则说明，机器人板块里最先跑通商业模式的仍然是物流卸货这类单一、高重复的场景，而不是通用人形机器人。Memo 的 99.8% 如果能被独立验证，会是家用机器人的一个重要信号，目前还只能观望。
