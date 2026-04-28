<h1 align="center">🔍 Image Super-Resolution using GAN (ESRGAN-style)</h1>

<p align="center">
Enhancing low-resolution images into high-resolution outputs using <b>RRDB-based Generator</b> and <b>GAN training</b>.
</p>

<hr>

<h2>📌 1. Overview</h2>

<p>
This project implements a <b>Super-Resolution (SR)</b> model that reconstructs high-resolution images from low-resolution inputs.
</p>

<p>
The architecture is inspired by <b>ESRGAN</b>, combining:
</p>

<ul>
<li>🧠 Generator: RRDB (Residual-in-Residual Dense Blocks)</li>
<li>🔍 Discriminator: CNN with Spectral Normalization</li>
<li>🎯 Losses: Content + Perceptual + GAN</li>
</ul>

<p>
Super-resolution is widely used in:
</p>

<ul>
<li>📸 Image enhancement</li>
<li>🎥 Video upscaling</li>
<li>🩺 Medical imaging</li>
<li>🛰️ Satellite imagery</li>
</ul>

<hr>

<h2>📂 2. Dataset</h2>

<p>
Dataset: <b>DIV2K (High-Resolution Images)</b>
</p>

<ul>
<li>High-quality images used for training SR models</li>
<li>Automatically generate:
    <ul>
        <li>LR (Low Resolution)</li>
        <li>HR (High Resolution)</li>
    </ul>
</li>
</ul>

<pre>
HR → Downsample → LR → Model → SR (reconstructed HR)
</pre>

<hr>

<h2>⚙️ 3. Data Pipeline</h2>

<ul>
<li>Random crop: 128x128</li>
<li>Downscale (×4) → Low-resolution image</li>
<li>Convert both LR & HR to tensors</li>
</ul>

<p>
This simulates real-world degradation.
</p>

<hr>

<h2>🧠 4. Model Architecture</h2>

<h3>4.1 Generator (RRDB)</h3>

<ul>
<li>Residual Dense Blocks (RDB)</li>
<li>Residual-in-Residual structure</li>
<li>Skip connections</li>
<li>PixelShuffle for upscaling</li>
</ul>

<pre>
LR → Conv → RRDB blocks → Upsample → SR
</pre>

<p>
Advantages:
</p>

<ul>
<li>Better feature reuse</li>
<li>Stable deep training</li>
<li>High-quality textures</li>
</ul>

<hr>

<h3>4.2 Discriminator</h3>

<ul>
<li>Convolutional network</li>
<li>Spectral normalization</li>
<li>Patch-based realism evaluation</li>
</ul>

<p>
Improves stability and prevents exploding gradients.
</p>

<hr>

<h3>4.3 Perceptual Network</h3>

<ul>
<li>Pretrained VGG19</li>
<li>Extract high-level features</li>
<li>Used for perceptual loss</li>
</ul>

<hr>

<h2>⚡ 5. Loss Functions</h2>

<ul>
<li><b>Content Loss (L1):</b> Pixel similarity</li>
<li><b>Perceptual Loss:</b> Feature similarity (VGG)</li>
<li><b>GAN Loss (Hinge):</b> Realism</li>
</ul>

<pre>
Loss_G = L1 + 0.01 × Perceptual + 0.005 × GAN
</pre>

<p>
This combination balances:
</p>

<ul>
<li>Sharpness</li>
<li>Structure</li>
<li>Realism</li>
</ul>

<hr>

<h2>🚀 6. Training Setup</h2>

<ul>
<li>GPU: CUDA</li>
<li>Batch size: 8</li>
<li>Epochs: 20</li>
<li>Generator trained 2x per step</li>
</ul>

<ul>
<li>Optimizer G: Adam (1e-4)</li>
<li>Optimizer D: Adam (5e-5)</li>
</ul>

<hr>

<h2>📊 7. Training Logs</h2>

<pre>
Epoch 0  | G: 0.0614 | D: 1.7141
Epoch 5  | G: 0.0453 | D: 1.4769
Epoch 10 | G: 0.0396 | D: 1.1518
Epoch 15 | G: 0.0235 | D: 1.5444
Epoch 19 | G: 0.0365 | D: 1.1873
</pre>

<p>
Observations:
</p>

<ul>
<li>Generator loss decreases → better reconstruction</li>
<li>Discriminator fluctuates → normal GAN behavior</li>
<li>Training remains stable</li>
</ul>

<hr>

<h2>🖼️ 8. Results</h2>

<h3>Single Sample</h3>

<p align="center">
<img src="output.png" width="700"/>
</p>

<p align="center">
<i>Left: LR → Middle: SR → Right: HR</i>
</p>

<hr>

<h3>Multiple Samples</h3>

<p align="center">
<img src="output1.png" width="300"/>
<img src="output2.png" width="300"/>
<img src="output3.png" width="300"/>
</p>

<p>
The model reconstructs sharper and more detailed images compared to low-resolution inputs.
</p>

<hr>

<h2>🔍 9. Visualization</h2>

<p>
Functions implemented:
</p>

<ul>
<li><code>test_random_sample()</code></li>
<li><code>test_multiple()</code></li>
</ul>

<p>
These help visually compare LR vs SR vs HR.
</p>

<hr>

<h2>📈 10. Key Insights</h2>

<ul>
<li>✔ RRDB improves feature learning</li>
<li>✔ Perceptual loss enhances visual quality</li>
<li>✔ GAN loss adds realism</li>
</ul>

<hr>

<h2>🚨 11. Limitations</h2>

<ul>
<li>GAN training is complex</li>
<li>Artifacts may appear</li>
<li>No PSNR/SSIM evaluation</li>
</ul>

<hr>

<h2>🚀 12. Future Improvements</h2>

<ul>
<li>Use full ESRGAN architecture</li>
<li>Add PSNR / SSIM metrics</li>
<li>Train longer (50+ epochs)</li>
<li>Use larger datasets</li>
</ul>

<hr>

<h2>🛠️ 13. Tech Stack</h2>

<ul>
<li>Python</li>
<li>PyTorch</li>
<li>Torchvision</li>
<li>Matplotlib</li>
</ul>

<hr>

<h2>📌 14. Key Takeaways</h2>

<ul>
<li>Super-resolution reconstructs missing details</li>
<li>GAN improves perceptual quality</li>
<li>RRDB is powerful for deep feature extraction</li>
</ul>

<hr>

<h2>👨‍💻 Author</h2>

<p>
Phat – A passionate researcher in <b>Computer Vision</b>, <b>Artificial Intelligence</b>, and <b>Multimodal Image Processing</b>.
</p>

<p align="center">
🔬 Enhancing image quality with deep learning.
</p>