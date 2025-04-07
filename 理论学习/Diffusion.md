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

![[../Excalidraw/Drawing 2025-03-24 14.51.45.excalidraw|Drawing 2025-03-24 14.51.45.excalidraw]]

- 文字的encoder的size非常重要
- diffusion的size相对不那么重要
### Frechet inception Distance(FID)
用于衡量生成图片与原始图片的特征差异度，越小越好

### CLIP
![[attachments/clip.png]]
