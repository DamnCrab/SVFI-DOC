---
title: Toolbox settings
permalink: /en/pages/toolbox/
---

The toolbox is the wrench page in Advanced settings. It covers leftover-process cleanup, video-to-GIF, concatenating chunks, audio muxing, plus remote SR and streaming.

<div align=center>
<img src="/screenshots/en/41-toolbox.png"  width=600>
</div>

## Terminate Remaining Processes

Will end all tasks, including tasks that are opened by other SVFI instances.

::: tip
If you need to avoid terminating tasks that are started by other SVFI instances, you need to manually end all SVFI CLI processes under the current SVFI process in the task manager. When enabling multi-threading, **it is always recommended not to click the** Terminate button manually.
:::

## Video to GIF

Generate high-quality GIF animations

Usage example:
 > Input video path: `E:\VIDEO\video.mp4`
 >
 > Output animation (gif) path: `E:\GIF\video_gif_output.gif`
 >
 > Output frame rate: 30 fps 

::: tip
The output frame rate generally needs to be less than or equal to the frame rate of the original video; it is not recommended to be higher than 30.

Paths must be **full absolute paths**.
:::

## Concatenate Chunks

Merge scattered chunk fragments.
::: tip
If the task fails during the final merge, you can directly select the task item and click this button to complete the merge operation after adjusting the settings.
:::

## Audio Muxing

- Fill in the complete path of the video (<Badge text="Example"/> `D:\01\myvideo.mp4`)

- Fill in the audio path of the video (<Badge text="Example"/> `D:\01\myvideo.aac`), or use a video to input audio (<Badge text="Example"/> `D:\01\otherVideo.mp4`)

- Output video path (<Badge text="Example"/> `D:\01\output.mp4`)

- Secondary encoding audio: Compress the audio to aac format, 640kbps

## Remote task port service and streaming

Both sit on the right of the Advanced toolbox page (red box below).

<div align=center>
<img src="/screenshots/en/41-toolbox-B.png"  width=600>
</div>

### Remote task port service

Click **Start Remote SR Service** to get a web link that can control SVFI on this machine from another device.

Open the link in a browser on your phone or another device. Once the page shows **Client connected**, you can upload an image or video. The screenshot shows a photo as an example.

1. Upload the file and click **Init Task**.
2. Under **Output & Model**, select an output format, super-resolution algorithm, and model. Choose a process preset or tile size if needed.
3. Click **Start Task** and follow progress in the **Process Log**.

<div align=center>
<img src="/screenshots/en/30-remote-sr.png" alt="Remote super-resolution page with the upload area, Init Task, Output &amp; Model settings, and Process Log" width="600">
</div>

::: warning
Do not share this link publicly.
:::

### Streaming

Start a local HLS stream of the selected task so you can watch the output (in-progress chunks or a finished file) in a player or browser on this machine or another device.

1. Select the task in the input list.
2. Turn **Enable Streaming** on.
3. Pick an audio track and subtitle track if needed.
4. When the stream is ready, open the first URL in your browser to use the built-in player. To watch in another HLS-capable player, open the second URL, which ends in `.m3u8`.

<div align=center>
<img src="/screenshots/en/46-streaming.png" alt="Streaming page with audio and subtitle controls, a browser URL, an HLS playlist URL, and the built-in player" width="600">
</div>

The red box shows both URLs. The screenshot uses `[host]` as a placeholder. Use the addresses shown by SVFI.

Turn streaming off before you remove or replace that task.
