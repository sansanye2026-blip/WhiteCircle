<div align="center">
  <h1>白圈 · WhiteCircle</h1>
  <p><strong>免费内测版　·　2.2.0-beta.12</strong>　·　由 SansanYe 制作</p>
  <p>批量遮脸、拆分穿搭拼图、生成深度素材和转换视频。<br>全部功能免费开放，无需注册、激活或绑定设备。</p>
  <p><strong>选择电脑型号，直接下载</strong></p>
  <p>
    <a href="https://github.com/sansanye2026-blip/WhiteCircle/releases/download/v2.2.0-beta.12/WhiteCircle-2.2.0-beta.12-mac-arm64.dmg"><img src="docs/images/download-mac-arm64.png" alt="下载 Mac Apple 芯片版（M 系列，DMG）" width="296"></a>
    <a href="https://github.com/sansanye2026-blip/WhiteCircle/releases/download/v2.2.0-beta.12/WhiteCircle-2.2.0-beta.12-win-x64.exe"><img src="docs/images/download-win-x64.png" alt="下载 Windows Intel 或 AMD 版（x64，EXE）" width="296"></a><br>
    <a href="https://github.com/sansanye2026-blip/WhiteCircle/releases/download/v2.2.0-beta.12/WhiteCircle-2.2.0-beta.12-mac-x64.dmg"><img src="docs/images/download-mac-x64.png" alt="下载 Mac Intel 版（x64，DMG）" width="296"></a>
    <a href="https://github.com/sansanye2026-blip/WhiteCircle/releases/download/v2.2.0-beta.12/WhiteCircle-2.2.0-beta.12-win-arm64.exe"><img src="docs/images/download-win-arm64.png" alt="下载 Windows ARM 版（ARM64，EXE）" width="296"></a>
  </p>
  <p><a href="https://github.com/sansanye2026-blip/WhiteCircle/releases/download/v2.2.0-beta.12/SHA256SUMS.txt">SHA-256 校验</a>　·　<a href="https://github.com/sansanye2026-blip/WhiteCircle/issues">反馈问题</a></p>
  <p><sub>Mac 版尚未公证，Windows 版尚未签名。Windows 和 Intel Mac 暂未在对应硬件上实测。</sub></p>
</div>

<details>
<summary>怎么选版本？查看系统要求、备用下载链接与签名说明</summary>

- **Mac**　打开苹果菜单里的「关于本机」。看到 M 系列芯片，选 [Apple 芯片版](https://github.com/sansanye2026-blip/WhiteCircle/releases/download/v2.2.0-beta.12/WhiteCircle-2.2.0-beta.12-mac-arm64.dmg)。看到 Intel，选 [Intel 版](https://github.com/sansanye2026-blip/WhiteCircle/releases/download/v2.2.0-beta.12/WhiteCircle-2.2.0-beta.12-mac-x64.dmg)。白圈需要 macOS 13 或更高版本，本地智能模型需要 macOS 14 或更高版本。
- **Windows**　在「设置 → 系统 → 系统信息」查看系统类型。大多数电脑选 [Intel / AMD 版](https://github.com/sansanye2026-blip/WhiteCircle/releases/download/v2.2.0-beta.12/WhiteCircle-2.2.0-beta.12-win-x64.exe)，ARM 电脑选 [ARM64 版](https://github.com/sansanye2026-blip/WhiteCircle/releases/download/v2.2.0-beta.12/WhiteCircle-2.2.0-beta.12-win-arm64.exe)。推荐 Windows 11，ARM 版的视频工具需要 x64 兼容环境。
- **内测范围**　Apple 芯片 Mac 已实测，Intel 版通过 Rosetta 验证，两款 Windows 安装包均已解包校验。Intel Mac 和 Windows 尚未在对应硬件上实测。Mac 版采用临时签名，未经 Apple 公证，Windows 版未签名，首次打开时系统可能拦截。
- **下载说明**　安装包仅在 GitHub 发布。GitHub 自动生成的 Source code 压缩包只包含页面文案和配图。白圈桌面程序的源代码保留私有。

</details>

<img src="docs/images/01-workspace.png" alt="白圈工作台使用《电影感女主》走廊回眸画面。浅色大窗口并排显示原图和遮脸结果，深色小窗口上下对比。" width="100%">

**首次使用，直接把图片拖进「图片整理」。** 默认的「快速遮脸」可以离线使用，给检测到的每张脸加上白圈，保留整张图片。原图不变，结果另存。可以把小窗口置顶，随时收图。

## 这次更新了什么

**beta.12 · 新的演示画面**　打开白圈，就能用 SansanYe [《电影感女主 · 原生 4K》](https://www.douyin.com/video/7709074758663417791)里的走廊回眸镜头试用对比滑杆。切换到「深度素材」，可以查看同一帧生成的遮脸深度图。视频工具的缩略图也换成了这个镜头。

### 工作台与复核

**从 beta.10 升级的用户请注意**　旧版可能漏遮三视图中的全身侧脸。请复查之前导出的三视图。新版发现小脸的全图与局部判断冲突，或同排小脸疑似漏遮时，会暂停自动导出，请确认白圈位置后再保存。

- **看得更清楚**　上方看图，下方选工具。并排对比和滑杆对比随时切换。支持浅色、深色和跟随系统，也会响应系统的减少动态效果设置。
- **改起来更快**　放大到 6 倍检查遮挡，可以撤销和重做。按文件名搜索，拆出的多张结果可以逐张翻看、定位。
- **批量处理更稳**　修复连续导入、重试、取消和退出时的任务状态问题。视频导出后能查看体积变化。
- **图标统一**　Mac 和 Windows 使用同一枚珠光白圈。工作台、复核工具和设置采用统一的线条图标。

## 一张拼图，两套穿搭

<img src="docs/images/02-smart-crop.png" alt="穿搭拼图按人拆成两张单图。三视图保留整张，遮挡全身人物的脸并保留右侧特写。" width="100%">

选择「智能整理」，开启「自动裁切」。普通拼图按人物拆分到「普通图片」文件夹。同一套服装的正面、侧面和背面会保留在一张图里，存入「三视图」，只遮全身人物的脸。

**如果脸部特写也要遮，请选「快速遮脸」。** 侧脸、小脸和复杂拼图可能漏检或误判，分享前请逐张检查。

## 从复制到导出

<img src="docs/images/03-workflow.png" alt="放大到两倍复核白圈，撤销和重做、四种裁切预设，以及拆分后逐张翻页的控件。" width="100%">

1. **收图**　支持拖入图片和文件夹。开启「自动接收」后，复制的图片先在本机暂存，选好只遮脸、拆图、转深度或组合预设，确认后开始处理。可在窗口顶部关闭自动接收。
2. **复核**　打开「检查与调整」补圈、去掉误圈、修改大小，或拖动裁切框。Mac 用 ⌘Z 撤销、⇧⌘Z 重做，Windows 用 Ctrl+Z 和 Ctrl+Shift+Z。
3. **取图**　从文件列表查看导出文件。希望先检查再保存，可以在处理选项里关闭自动导出。

## 动作参考与视频

<img src="docs/images/04-depth-video.png" alt="滑动对比原片和已遮脸的相对深度图，右侧深色窗口显示视频转换和分辨率设置。" width="100%">

- **深度素材**　图片导出 PNG，视频逐帧处理后导出 MP4。可同步遮脸或反转深度方向。灰度只表示相对远近，无法精确测距。
- **剪辑兼容**　将视频转换为常见的 H.264 / AAC 格式，保存为 MP4。也可选择 ProRes MOV 剪辑中间格式，文件通常更大。
- **减小体积**　可保留原分辨率，或将长边限制为 1920 或 1280 像素。转码和压缩可能损失画质，已经压缩过的视频不一定会变小。
- **无损换封装**　编码兼容时，保留原有音视频流并换成 MP4 容器。遇到不兼容的编码会停止并提示。

## 模型、隐私与反馈

快速遮脸无需额外下载模型。智能整理可在设置中安装本地视觉模型，建议预留 12 GB 磁盘空间和 16 GB 内存。深度和视频组件按需下载。

仅当你配置云端视觉接口并同意发送时，智能整理才会把图片预览发给所选服务商。第三方服务可能另外收费。首页演示使用 SansanYe 作品的缩小静帧。穿搭演示使用 AI 生成的虚构人物，三视图经过复核确认。

如需反馈，请在 [GitHub Issues](https://github.com/sansanye2026-blip/WhiteCircle/issues) 写明系统、芯片、白圈版本和复现步骤。请勿公开私人照片、文件路径或 API Key。
