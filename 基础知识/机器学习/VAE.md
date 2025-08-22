#VAE 
## 自编码器 Auto Encoder
传统的自编码器（Autoencoder, AE）通过一个编码器（Encoder）将输入数据压缩成一个低维的潜在向量（latent vector），再由一个解码器（Decoder）尝试从这个向量中重构原始数据。然而，AE的潜在空间是离散且不连续的，直接在潜在空间中采样并解码，往往无法生成有意义的新数据。
![[attachments/Pasted image 20250820151044.png]]
## VAE

# Ref 
- VAE: https://mfaulk.github.io/2024/09/08/vae.html
- AE: https://mfaulk.github.io/2024/07/26/pytorch-ae.html
