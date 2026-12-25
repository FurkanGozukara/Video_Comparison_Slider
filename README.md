<!-- SECOURSES:START -->
<div align="center">

# Video Comparison Slider and Image Comparison Slider for Your Browser

**Compare two videos in sync, or any pair from a batch of images, with a draggable slider and zoom. Two light local apps that open in your browser.**

<a href="https://www.patreon.com/posts/133935178"><img src="https://img.shields.io/badge/Patreon-Get%20the%20files-F96854?style=for-the-badge&amp;logo=patreon&amp;logoColor=white" alt="Video and Image Comparison Slider Apps With Batch Upload and Zoom"></a>
<a href="https://furkangozukara.com/apps/video-and-image-comparison-slider-apps-with-batch-upload-and-zoom/"><img src="https://img.shields.io/badge/Guide-furkangozukara.com-0EA5E9?style=for-the-badge&amp;logo=readthedocs&amp;logoColor=white" alt="Guide on furkangozukara.com"></a>
<a href="https://www.youtube.com/@SECourses"><img src="https://img.shields.io/badge/YouTube-SECourses-C50C0C?style=for-the-badge&amp;logo=youtube&amp;logoColor=white" alt="SECourses video tutorial on YouTube"></a>
<a href="https://discord.com/servers/software-engineering-courses-secourses-772774097734074388"><img src="https://img.shields.io/badge/Discord-Community-5865F2?style=for-the-badge&amp;logo=discord&amp;logoColor=white" alt="SECourses Discord community"></a>

</div>

> [!IMPORTANT]
> **Made for SECourses Patreon members.** Get the 1-click installer, the files and every update from this Patreon post: **[Video and Image Comparison Slider Apps With Batch Upload and Zoom](https://www.patreon.com/posts/133935178)**
>
> Not a member, or want to use it in another way? Ask me through [the About page of furkangozukara.com](https://furkangozukara.com/about/).

These two small apps put a before and an after on top of each other, with a line you drag between them. The video app keeps both clips on the same frame, and the image app works like imgsli with your files on your own computer.

Dr. Furkan Gözükara made them to judge upscalers, video models and training results for SECourses. The files load straight into your browser, so there is no upload to wait for and no size limit of a website.

## What you get

- Two videos that play, pause and seek together
- Many images or videos on each side, with instant switching
- Zoom and pan on both sides at once
- Fullscreen, keyboard shortcuts and touch support
- Light and dark theme
- Uploaded files sorted by name, so pairs are easy to find

## Screenshots

**Video comparison slider**

![screencapture-file-E-Ultimate-Video-Processing-v1-Video-Comparison-Slider-Video-Comparison-Slider-Start-Slider-App-html-2025-07-12-04_45_06](https://github.com/user-attachments/assets/77636119-b7e4-4409-86a8-2a7ea058b6c7)

**Image comparison slider**

<img width="3840" height="5189" alt="Image comparison slider with several uploaded pictures on each side" src="https://github.com/user-attachments/assets/2ea0d4f4-ac31-4f9a-817a-23b0a75204ed" />

## Compare two videos

Open `Start_Slider_App.html` in your browser.

1. Upload your videos, or paste direct links to them.
2. Check the preview, which shows the name, length and resolution of each file.
3. Click **Compare Videos** and drag the slider.

- Both videos play in sync, with play, pause, seek and mute for the pair.
- They loop until you clear the loop box.
- Zoom in and move around the picture to inspect one spot.
- Upload several videos and change the pair while you compare.

| Key | Action |
|---|---|
| Space | Play or pause |
| F | Fullscreen |
| Arrow keys | Seek |
| + and - | Zoom |

## Compare images

Open `Image_Comparison_Slider.html` in your browser.

1. Drag pictures into the left and right side, choose files, or load them from a link.
2. Pick one picture for each side in the dropdown lists.
3. Click **Compare Images** and move the slider.

- Zoom up to 500% with the mouse wheel and drag to pan.
- Switch to another pair from the lists on top of the picture, without going back.
- See file names and sizes, and remove a picture with one click.
- F opens fullscreen, + and - zoom, and the arrow keys move the slider.

## Good uses

- Original video against an AI upscaled one
- Two compression settings of the same clip
- Checkpoints of a LoRA training on the same prompt and seed
- A photo before and after editing
- Two design versions for a client

## Files in this repository

| File | What it is |
|---|---|
| `Start_Slider_App.html` | The video comparison app |
| `Image_Comparison_Slider.html` | The image comparison app |
| `Launch_Image_Comparison.html` | A start page for the image app |
| `FEATURES.md` | Notes on looping and video previews |
| `IMAGE_COMPARISON_FEATURES.md` | All functions of the image app |
| `SYNC-FIXES.md` | How the two videos stay in sync |

The apps are plain HTML, CSS and JavaScript with no other packages. They work in Chrome (recommended), Firefox, Safari and Edge, and with touch and pinch on a phone or tablet.

## Install and update

Get the zip from the [comparison slider post on Patreon](https://www.patreon.com/posts/video-comparison-133935178) and double-click `Install_Update_App.bat`. You only need Git on your PC. Run the same file again to update.

## 📖 Guides on furkangozukara.com

- [Video and Image Comparison Slider Apps With Batch Upload and Zoom](https://furkangozukara.com/apps/video-and-image-comparison-slider-apps-with-batch-upload-and-zoom/): Comparison slider apps for videos and images with batch upload and live change; extremely lightweight, run locally and need only Git to install.
- [SeedVR2 vs FlashVSR+ Video Upscaler Compared for Speed, VRAM and Quality](https://furkangozukara.com/guides/seedvr2-vs-flashvsr-video-upscaling/): SeedVR2 vs FlashVSR video upscaler compared on the same 4K job, with speed, VRAM from 8 GB, image and video strengths and the settings that matter most.
- [Best Local Video Upscaler in 2026: A Topaz Video AI Alternative for Your PC](https://furkangozukara.com/guides/best-local-video-upscaler-topaz-alternative/): Looking for a Topaz Video AI alternative? See the best local video upscaler options for PC, which to pick for video or images, VRAM needs and installers.
- [Captioning, Dataset and Image Processing Tools](https://furkangozukara.com/topics/dataset-tools/): Prepare training data and process images: JoyCaption and Qwen VL captioners, caption editor, batch cropping and resizing, similarity sorting, duplicate finder and class image datasets.

## 🧩 Related SECourses apps and posts

- **[SECourses Upscaler Pro: SeedVR2 & FlashVSR+ Video and Image Upscaler](https://www.patreon.com/posts/150202809)**: SECourses Upscaler Pro turns low-resolution videos and images into sharp 1080p, 2K and 4K results with nine AI engines in one standalone app. ([guide](https://furkangozukara.com/apps/secourses-upscaler-pro-seedvr2-flashvsr-video-and-image-upscaler/))
- **[Musubi Tuner App: 1-Click LoRA & Fine-Tune Training With 435 Presets](https://www.patreon.com/posts/137551634)**: SECourses Musubi Tuner trains LoRAs and full fine-tunes of Qwen Image, Wan 2.2, FLUX 2, Z Image and LTX 2.3 on Windows or cloud GPUs with 435 ready presets. ([guide](https://furkangozukara.com/apps/musubi-tuner-app-1-click-lora-fine-tune-training-with-435-presets/))
- **[SwarmUI Auto Installer & Ultimate Image and Video Model Downloader](https://www.patreon.com/posts/114517862)**: SwarmUI auto installer with extensions plus a unified AI models downloader for SwarmUI, ComfyUI, Automatic1111 and Forge, with 105 ready SwarmUI presets. ([guide](https://furkangozukara.com/apps/swarmui-auto-installer-ultimate-image-and-video-model-downloader/))

## ❓ Questions and answers

**Where can I download the video comparison slider?**

The zip is attached to the [Video and Image Comparison Slider post on Patreon](https://www.patreon.com/posts/133935178).

**How do I compare two videos side by side on my PC?**

Open `Start_Slider_App.html`, choose both videos and click Compare Videos. They play in sync while you drag the slider over the picture.

**Is there an offline alternative to imgsli?**

Yes. The image app in this repository opens your pictures locally, takes several per side and zooms up to 500%.

## 🔗 SECourses links

[Patreon](https://www.patreon.com/c/SECourses) · [furkangozukara.com](https://furkangozukara.com/) · [YouTube](https://www.youtube.com/@SECourses) · [Discord](https://discord.com/servers/software-engineering-courses-secourses-772774097734074388) · [Stable Diffusion and generative AI hub](https://github.com/FurkanGozukara/Stable-Diffusion) · [About Dr. Furkan Gözükara](https://furkangozukara.com/about/)

<!-- SECOURSES:END -->
