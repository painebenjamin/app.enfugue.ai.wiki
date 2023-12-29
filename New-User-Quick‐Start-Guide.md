# This guide is a **work in progress.** 
## If you come across this, please be patient while I complete it - feel free to contribute to it yourself as well!

# Introduction

Thank you for your interest in ENFUGUE!

## What is ENFUGUE?

ENFUGUE is a web application for creating and refining AI-generated images and video using a wide variety of open-source models, libraries and tools. It provides a simple goal-oriented interface, where advanced, multi-step image generation processes are all planned out for you when you simply select what features you wish to include.

ENFUGUE brings you all the best techniques from the open-source community for unprecedented control over your generations. With ENFUGUE, you don't need to settle of "okay" with your generations - there are hundreds of ways to make your image perfect, without needing to be an expert at some other program to do so.

## About this Guide

This guide will teach you to use the ENFUGUE web interface to generate images and video, with the intended audience being both self-hosted and cloud-hosted users. As such, it will not cover installation or configuration. This guide also assumes a general familiarity with the world of text-to-image or image-to-image generative AI. See the links below for guides that cover these topics.

# The ENFUGUE Web Interface
<div align="center">
<img src="https://github.com/painebenjamin/app.enfugue.ai/assets/57536852/416e0264-0eff-419e-9f8f-2cbf63814b7a" />
<em>The ENFUGUE web interface as of v0.3.2, in "Dynamic" mode (default.)</em>
</div>

1. **Status Bar**: This shows information and status of the ENFUGUE backend and the GPU it is running on.
2. **Menu Bar**: This is your main menu for accessing anything that isn't direct input into image generation, like your style presets, previous results, interface options, etc.
3. **Stop Button**: Whenever the ENFUGUE engine is active, this stop button will appear in the UI that will allow you to interrupt any active invocation.
4. **Model Picker**: This field allows you to select from installed models (checkpoints) and configured styles.
5. **Viewport**: This section displays the input **canvas** and output **samples**. You can use the default dynamic mode which lets you select which you're viewing with a toggle, or you can use a layout that splits the viewport vertically or horizontally into input and output.
6. **Global Options**: These options are all of the toggles, dials and inputs for generating images and video from text. The only options *not* in this section are the model, including checkpoint and adaptations (section 4) and any options pertaining to using images as input (section 7.)
7. **Layer Options**: When using images and/or video as input, this section will contain options for the active layer, allowing you to assign roles and fit the image in time and space.
8. **Logs**: AI image generation can occasionally be finnicky, and it can be useful to read through what was happening to figure out when things go wrong. This glance view shows the most recent logs, click the button in the corner to view more.
9. **Layers**: This interface allows you to select from the active layers on the canvas to change their options (in section 7,) lock them or hide them. Drag and drop to re-order.
10. **Generate**: Click this button to send your current inputs to the back-end and generate your image or video. Click the repeating icon to re-generate every time you change an input (recommended to be used with fast computers and accelerated models, read the advanced guide for more details.)
11. **Result Chooser/Timeline**: When generating images, this section will allow you to choose from samples when you want to generate multiple at once. When you're working with animation, this shifts to a timeline showing each frame of the animation, allow you to scrub through them.

# Your First Image

Generating your first image is simple! On the left-hand side in the **global options** menu, locate the *prompt* input (the second-last field in the sidebar.) Enter the prompt `digital vector art, a cat wearing a hat, solid colors` and then click the ENFUGUE button in the bottom left-hand corner.

<div align="center">
<img src="https://github.com/painebenjamin/app.enfugue.ai/assets/57536852/e7f4e591-4eb4-4173-b5a5-78e73458bcce" /><br />
<em>The interface after generating your first image. Your image will look different!</em>
</div><br />

You've now generated your first image! That may have taken a short time or a long time, depending on whether or not you have the default model downloaded and in easily loadable format. Now, click ENFUGUE again to generate another image, and observe it takes significantly less time. ENFUGUE will load and keep resources in GPU memory as long as you're using them, allowing you to iterate on ideas quickly. When you are no longer using ENFUGUE - i.e. you exit the UI or the tab loses focus for a period of time - the resources will be freed, allowing your computer to do other things.

Don't worry if you don't like the image, we're going to be working on that later. For now, let's get the hang of the controls.