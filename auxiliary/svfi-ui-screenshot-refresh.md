# SVFI 新版教程截图更新记录

素材为 SVFI 8.22.0-alpha Professional Retail 的中英文录屏。按 1 fps 从第 0 秒开始采样，中文 198 帧、英文 184 帧。按帧检测并裁除录制窗口外的黑边。文件名中的序号是视频起始后的整秒数。

教程源图位于 `src/.vuepress/public/screenshots/`。本地 `src/.vuepress/dist/screenshots/` 同步了这次替换的图。教程截图保留完整软件窗口，沿用录屏的背景与示例素材。原局部图的兴趣范围用红框标出，操作顺序用红色编号标出。

| 范围 | 核对 | 已替换 | 待补图或保留 |
| --- | ---: | ---: | ---: |
| 中文 | 47 | 44 | 3 |
| 英文 | 45 | 42 | 3 |
| 共用 | 2 | 0 | 2 |

## 待补图及保留项

- `01-chunk-files.png`

  来源：共用

  缺展示实际 chunk 输出文件的资源管理器画面。

  ![共用 01-chunk-files.png](../src/.vuepress/public/screenshots/shared/01-chunk-files.png)

- `01-steam-library.png`

  来源：中文

  录屏从 SVFI 内部任务页开始，缺 Steam 客户端库页面。

  ![中文 01-steam-library.png](../src/.vuepress/public/screenshots/zh/01-steam-library.png)

- `01-steam-library.png`

  来源：英文

  录屏从 SVFI 内部任务页开始，缺 Steam 客户端库页面。

  ![英文 01-steam-library.png](../src/.vuepress/public/screenshots/en/01-steam-library.png)

- `02-launch.png`

  来源：中文

  缺 Steam 启动选项弹窗。

  ![中文 02-launch.png](../src/.vuepress/public/screenshots/zh/02-launch.png)

- `02-launch.png`

  来源：英文

  缺 Steam 启动选项弹窗。

  ![英文 02-launch.png](../src/.vuepress/public/screenshots/en/02-launch.png)

- `02-preset-sr-usage.png`

  来源：共用

  这是教程引用的模型使用统计图。录屏中的预设列表没有提供生成对应统计图所需的汇总数据。

  ![共用 02-preset-sr-usage.png](../src/.vuepress/public/screenshots/shared/02-preset-sr-usage.png)

- `07-input-example.png`

  来源：中文

  缺含示例视频与输出目录的资源管理器画面。

  ![中文 07-input-example.png](../src/.vuepress/public/screenshots/zh/07-input-example.png)

- `07-input-example.png`

  来源：英文

  缺含示例视频与输出目录的资源管理器画面。

  ![英文 07-input-example.png](../src/.vuepress/public/screenshots/en/07-input-example.png)

## 已替换截图与来源时间

分:秒表示各语言录屏内的取帧时间。时:分:秒（表内以短横线分隔）对应 `screenrecording/PixPin_2026-12-11_时-分-秒.png`。

| 文件 | 中文 | 英文 | 备注 |
| --- | --- | --- | --- |
| `03-input-video.png` | 00:00 | 00:00 |  |
| `04-basic-settings.png` | 00:23 | 00:17 |  |
| `05-sr-steps.png` | 01:06 | 01:08 |  |
| `06-set-output-folder.png` | 00:23 | 00:17 |  |
| `08-output-format.png` | 00:23 | 00:17 |  |
| `09-keep-audio.png` | 00:23 | 00:17 |  |
| `11-sidebar.png` | 00:00 | 00:00 | 截图展示折叠侧栏的图标和底部偏好入口。 |
| `12-main-page.png` | 00:23 | 00:17 |  |
| `13-preview-page.png` | 02:35 | 02:30 |  |
| `14-status-page.png` | 02:39 | 02:32 |  |
| `15-steam-page.png` | 02:52 | 02:49 | 中文采样帧显示成就区，英文采样帧也显示 DLC 区。 |
| `16-task-basic.png` | 00:23 | 00:17 |  |
| `17-autoload-progress.png` | 00:23 | 00:17 |  |
| `18-io-timepoint.png` | 00:23 | 00:17 |  |
| `20-io-chunk.png` | 00:23 | 00:17 |  |
| `21-chunk-frame-count.png` | 00:33 | 00:35 |  |
| `22-auto-scene-detect-A.png` | 01:33 | 01:32 | 步骤 2 指向教程允许的直接打开播放器的开关。 |
| `22-auto-scene-detect-B.png` | 01:34 | 01:36 | 步骤 3 和 4 指向转场确认模式和时间轴右键位置。采样帧没有展开右键菜单，菜单命令见教程正文。 |
| `22-scene-detect.png` | 00:21 | `19-43-32` |  |
| `23-scene-detect-tc.png` | 01:26 | 00:22 |  |
| `24-output-resolution.png` | 00:28 | 00:23 |  |
| `25-tile-size.png` | `19-45-48` | — |  |
| `26-encode-quality.png` | 00:31 | 00:29 |  |
| `27-io-control.png` | 00:33 | 00:35 |  |
| `28-vfi-settings.png` | 00:39 | 00:37 |  |
| `29-preset-bar.png` | 00:43 | 00:41 |  |
| `30-remote-sr.png` | `19-48-17` | `19-47-00` | 新版远程超分网页，已在工具箱文档中引用。 |
| `31-sr-settings.png` | 01:06 | 01:08 |  |
| `32-inpaint-select-model.png` | `19-51-24` | `19-50-42` |  |
| `33-inpaint-player.png` | 00:16 | 00:13 | 红框标出完整窗口中的播放器开关。 |
| `34-inpaint-mask.png` | `19-52-36` | 02:06 |  |
| `35-inpaint-draw-mask.png` | `19-53-11` | 02:13 |  |
| `37-export-settings.png` | 00:33 | 00:35 |  |
| `38-settings-ini.png` | `19-54-24` | — | 红框标出软件内的设置导出成功通知。 |
| `39-config-loaded.png` | `20-04-13` | `19-55-41` | 中英文图均为载入预设后的成功通知。 |
| `40-realtime-interface.png` | 02:44 | 02:38 |  |
| `41-toolbox-B.png` | 00:56 | 00:54 |  |
| `41-toolbox.png` | 00:54 | 00:52 |  |
| `42-advanced-below-options.png` | 00:33 | 00:35 |  |
| `43-preferences.png` | 03:02 | 02:52 |  |
| `44-player.png` | `19-56-26` | `19-57-04` | 红框标出任务右键菜单里的两个播放器入口。 |
| `45-multiseg-A.png` | 02:10 | 01:47 |  |
| `45-multiseg-B.png` | 02:25 | 02:04 | 红框标出实际切分后的彩色时间轴。采样帧没有展开右键菜单。 |
| `46-streaming.png` | `20-47-26` | `20-49-22` | 新增串流播放网页。红框标出浏览器地址和 HLS 播放列表地址，实际主机地址替换为占位符。 |
