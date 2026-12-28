# Awesome Software for Image Coloring [![Awesome](https://cdn.rawgit.com/sindresorhus/awesome/d7305f38d29fed78fa85652e3a63e154dd8e8829/media/badge.svg)](https://github.com/sindresorhus/awesome)

A curated list of awesome AI-powered image coloring frameworks, libraries and software. Inspired by `josephmisiti/awesome-machine-learning`. It's a good idea to explore the GitHub topic as well - [Topic "Image colorization"](https://github.com/topics/image-colorization). In comparison to the awesome list `MarkMoHR/Awesome-Image-Colorization` (which focuses on research papers), I focus on practical open-source software.

**Important:** this list covers tools and algorithms that colorize or restore existing images and video, such as old black-and-white photos. Coloring-book and color-by-number apps, and general-purpose AI image generators, are out of scope.

## Considerations

Most of the software runs in `Python`, and requires some kind of an AI frameworks (e.g. `Tensorflow`) - which means you may need a GPU with a configured `CUDA` toolkit to run it in a reasonable time. 

## Frameworks and libraries

### :snake: Python

#### Tensorflow

* [Automatic Image Colorization](https://github.com/Armour/Automatic-Image-Colorization) - Automatic Image Colorization using TensorFlow based on Residual Encoder Network http://tinyclouds.org/colorize/
* [Image Colorization using Convolutional Networks](https://github.com/shekkizh/Colorization.tensorflow) - Image colorization using CNNs in tensorflow.
* [Image and video colorizer](https://github.com/PrimozGodec/ImageColorization) - Image and video colorizer is package for automatic image and video colorization. Models are already trained.
* [PIC - Probabilistic Image Colorization](https://github.com/ameroyer/PIC) - Probabilistic Image Colorization https://arxiv.org/abs/1705.04258
* [Photo Coloring Using End2end CNN based Model!](https://github.com/AbdelrahmanRadwan/photo-coloring) - A Deep Learning based coloring tool, which can color a black-white or gray picture.

#### Tensorflow with GANs

* [Image Colorization with Generative Adversarial Networks](https://github.com/ImagingLab/Colorizing-with-GANs) - 
Grayscale Image Colorization with Generative Adversarial Networks. https://arxiv.org/abs/1803.05400
* [Image-colorization-using-CycleGAN](https://github.com/ArkaJU/Image-Colorization-CycleGAN) - Colorization of grayscale images using CycleGAN in TensorFlow.

#### Keras

* [Coloring Black and White photos with Neural Networks](https://github.com/emilwallner/Coloring-greyscale-images) - Coloring black and white images with deep learning.
* [Image Colorization of Historical Paintings](https://github.com/kgeorgiev42/Image-Colorization-of-Historical-Paintings) - Recolorizing grayscaled historical paintings and photos with Deep Learning using an Autoencoder CNN.
* [Image-Coloring](https://github.com/aman-chauhan/Image-Coloring) - Deep Neural Net for coloring grayscale images using local and global image features
* [Image-Colorization](https://github.com/thevarunsharma/Image-Colorization) - Automatic Image Colorization using a Convolutional Network (U-Net)

#### Fast.AI

* [DeOldify](https://github.com/jantic/DeOldify) - A Deep Learning based project for colorizing and restoring old images.

#### Caffee

* [Colorful Image Colorization](https://github.com/richzhang/colorization) - Automatic colorization using deep neural networks. "Colorful Image Colorization." In ECCV, 2016. http://richzhang.github.io/colorization/
* [Interactive Deep Colorization](https://github.com/junyanz/interactive-deep-colorization) - Deep learning software for colorizing black and white images with a few clicks. https://richzhang.github.io/InteractiveColorization/

#### PyTorch

* [Interactive Deep Colorization in PyTorch](https://github.com/richzhang/colorization-pytorch) - PyTorch reimplementation of Interactive Deep Colorization https://richzhang.github.io/InteractiveColorization/
* [Automatic Image Colorization](https://github.com/kainoj/colnet) - Automatic Image Colorization with Simultaneous Classification – based on "Let there be Color!".
* [Image colorization with GANs](https://github.com/karoly-hars/GAN_image_colorizing) - Image colorization with generative adversarial networks on the CIFAR10 dataset.
* [Colorful Image Colorization PyTorch](https://github.com/Time0o/colorful-colorization) - A from-scratch PyTorch implementation of "Colorful Image Colorization" by Zhang et al. created for the Deep Learning in Data Science course at KTH Stockholm.
* [Square-Images-Colorization](https://github.com/done1892/Square-Images-Colorization) - Colorization algorithms for images depicting cities squares
* [DDColor](https://github.com/piddnad/DDColor) - Automatic colorization with dual decoders, for photo-realistic results on black-and-white photos (ICCV 2023). Pretrained models available. https://arxiv.org/abs/2212.11613
* [BigColor](https://github.com/KIMGEONUNG/BigColor) - Automatic colorization of natural images using a generative color prior (ECCV 2022). https://arxiv.org/abs/2207.09685
* [iColoriT](https://github.com/pmh9960/iColoriT) - Interactive colorization with a Vision Transformer, guided by a few color hints from the user (WACV 2023). https://arxiv.org/abs/2207.06831
* [Powerful Attention](https://github.com/satoshi-kosugi/powerful-attention) - Exemplar-based colorization that takes colors from a reference image, using a pre-trained diffusion model without fine-tuning. https://arxiv.org/abs/2505.15812

### C++

* [Beyond Landscapes: An Exemplar-based Image colorization method](https://github.com/saulo-p/Exemplar-Image-Colorization) - Exemplar-based Image Colorization method based on superpixel segmentation and classification.

### C#

* [StyleTransfer-Colorization-SuperResolution](https://github.com/ColorfulSoft/StyleTransfer-Colorization-SuperResolution) - Demonstration implementations of neural network image processing algorithms.
* [DeOldify.NET](https://github.com/ColorfulSoft/DeOldify.NET) - C# implementation of DeOldify for coloring black and white photos, with ready-made Windows and Linux builds.

## Language-based colorization

* [SketchySceneColorization](https://github.com/SketchyScene/SketchySceneColorization) - Language-based Colorization of Scene Sketches. (SIGGRAPH Asia 2019) https://sketchyscene.github.io/SketchySceneColorization/
* [L-CAD](https://github.com/changzheng123/L-CAD) - Colorization guided by text descriptions of any level of detail, using diffusion priors. Non-commercial license. https://arxiv.org/abs/2305.15217
* [Control Color](https://github.com/ZhexinLiang/Control-Color) - Interactive diffusion-based colorization guided by text, color strokes or a reference image. Non-commercial license. https://arxiv.org/abs/2402.10855

## Photo restoration

* [Bringing Old Photos Back to Life](https://github.com/microsoft/Bringing-Old-Photos-Back-to-Life) - Microsoft's old photo restoration: repairs scratches and fading, and enhances faces (CVPR 2020). Archived, but the code and models are still available. https://arxiv.org/abs/2004.09484
* [Zero Scratches](https://github.com/leonelhs/zeroscratches) - Lightweight Python package for removing scratches from old photos, based on Bringing Old Photos Back to Life. Installs with pip.
* [GFPGAN](https://github.com/TencentARC/GFPGAN) - Practical face restoration for old or low-quality photos. https://arxiv.org/abs/2101.04061
* [CodeFormer](https://github.com/sczhou/CodeFormer) - Face restoration for old photos, which can also colorize and inpaint cropped faces (NeurIPS 2022). Non-commercial license. https://arxiv.org/abs/2206.11253
* [SSDiff](https://github.com/PRIS-CV/SSDiff) - Diffusion model made specifically for restoring faces in old photos (NeurIPS 2025). Non-commercial license. https://arxiv.org/abs/2510.12114
* [FaithDiff](https://github.com/JyChen9811/FaithDiff) - Diffusion-based super-resolution and restoration of degraded images, including old photographs (CVPR 2025). https://arxiv.org/abs/2411.18824

## Video colorization and restoration

* [HAVC - Hybrid Automatic Video Colorizer](https://github.com/dan64/vs-havc) - VapourSynth filter for colorizing and restoring old images and video, combining DeOldify, DDColor, ColorMNet and other models.
* [Deep Exemplar-based Video Colorization](https://github.com/zhangmozhe/Deep-Exemplar-based-Video-Colorization) - Colorizes video to match a reference image while keeping colors consistent between frames (CVPR 2019). https://arxiv.org/abs/1906.09909
* [ColorMNet](https://github.com/yyang181/colormnet) - Memory-based video colorization guided by a reference image (ECCV 2024). Non-commercial license. https://arxiv.org/abs/2404.06251
* [DeepRemaster](https://github.com/satoshiiizuka/siggraphasia2019_remastering) - Restores and colorizes old film footage, guided by reference images (SIGGRAPH Asia 2019). Non-commercial license.

## Implementations / apps

### iOS

* [Colorizer iOS](https://github.com/Alex13832/Colorizer-iOS) - Transform grayscale photos to color photos in iOS

### Web

* [ArtImageHub](https://www.artimagehub.com/) - AI photo restorer, colorizer, and enhancer. Restore damaged or faded old photos, add color, and enhance faces. $4.99 one-time, no subscription.
* [Colorize Photos](https://colorize.photos/) - AI colorizer for black-and-white photos. Free preview with a watermark, 3 a day, no sign-up. Clean file $1.69, or $4.99 for 40.
* [VidTidy](https://vidtidy.cn) - Web app with an old-photo restoration tool (plus ID-photo background replacement) that runs locally in the browser, so photos are not uploaded; free for users who have topped up once, otherwise locked. The same site also offers AI video tools (subtitle/watermark removal for your own material, transcript extraction, quality restoration).

### Plugins

* [ComfyUI-DDColor](https://github.com/kijai/ComfyUI-DDColor) - ComfyUI node for colorizing images with DDColor. Downloads the models automatically.
* [sd-webui-deoldify](https://github.com/SpenserCai/sd-webui-deoldify) - DeOldify extension for the AUTOMATIC1111 Stable Diffusion web UI, for colorizing old photos and video.

## :books: Relevant knowledge, books and papers

* [Awesome-Image-Colorization](https://github.com/MarkMoHR/Awesome-Image-Colorization) - A collection of Deep Learning based Image Colorization and Video Colorization papers.

* [Build a Photo Restoration App with Python](https://www.youtube.com/watch?v=xgQpalRRW3A) - YouTube tutorial from AssemblyAI on how to build a photo restoration app with Python and Flask.

## :dark_sunglasses: Related awesome lists

* [Awesome Machine Learning](https://github.com/josephmisiti/awesome-machine-learning) - A curated list of awesome Machine Learning frameworks, libraries and software.
* [Awesome Deep Learning](https://github.com/ChristosChristofidis/awesome-deep-learning) - A curated list of awesome Deep Learning tutorials, projects and communities.
* [Awesome Deep Vision](https://github.com/kjw0612/awesome-deep-vision) - A curated list of deep learning resources for computer vision.
