ref:https://erdem.pl/2023/11/step-by-step-visual-introduction-to-diffusion-models

# 李宏毅课程
## Diffusion Model如何运作？
不断去噪
![[../pic/Diffusion-01.png]]
Denoise内部实际上做的事情：
![[../pic/Diffusion-02.png]]
可以通过Diffusion过程获取噪声-图片对。
![[../pic/Diffusion-03.png]]
公式：
![[../pic/DDPM.png]]
## Stable Diffusion
### Framework
文字->Text Encoder->生成模型
```mermaid
flowchart LR
a-->b
```
