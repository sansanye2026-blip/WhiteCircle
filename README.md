<div align="center">
  <h1>白圈 · WhiteCircle</h1>
  <p><strong>免费内测版　·　2.2.0-beta.9</strong>　·　由 SansanYe 制作</p>
  <p>批量遮脸、拆分穿搭拼图，把动作参考转成深度图或视频。<br>全部功能免费开放，无需注册、激活或绑定设备。</p>
  <p><strong>选择电脑型号，直接下载</strong></p>
  <p>
    <a href="https://github.com/sansanye2026-blip/WhiteCircle/releases/download/v2.2.0-beta.9/WhiteCircle-2.2.0-beta.9-mac-arm64.dmg"><img src="docs/images/download-mac-arm64.png" alt="下载 Mac Apple 芯片版（M 系列，DMG）" width="296"></a>
    <a href="https://github.com/sansanye2026-blip/WhiteCircle/releases/download/v2.2.0-beta.9/WhiteCircle-2.2.0-beta.9-win-x64.exe"><img src="docs/images/download-win-x64.png" alt="下载 Windows Intel 或 AMD 版（x64，EXE）" width="296"></a><br>
    <a href="https://github.com/sansanye2026-blip/WhiteCircle/releases/download/v2.2.0-beta.9/WhiteCircle-2.2.0-beta.9-mac-x64.dmg"><img src="docs/images/download-mac-x64.png" alt="下载 Mac Intel 版（x64，DMG）" width="296"></a>
    <a href="https://github.com/sansanye2026-blip/WhiteCircle/releases/download/v2.2.0-beta.9/WhiteCircle-2.2.0-beta.9-win-arm64.exe"><img src="docs/images/download-win-arm64.png" alt="下载 Windows ARM 版（ARM64，EXE）" width="296"></a>
  </p>
  <p><a href="https://github.com/sansanye2026-blip/WhiteCircle/releases/download/v2.2.0-beta.9/SHA256SUMS.txt">SHA-256 校验</a>　·　<a href="https://github.com/sansanye2026-blip/WhiteCircle/issues">反馈问题</a></p>
</div>

<details>
<summary>如何选择安装包？查看系统要求、文字下载链接和内测说明</summary>

- **Mac**　打开苹果菜单里的「关于本机」。看到 M 系列芯片，选 [Apple 芯片版](https://github.com/sansanye2026-blip/WhiteCircle/releases/download/v2.2.0-beta.9/WhiteCircle-2.2.0-beta.9-mac-arm64.dmg)。看到 Intel，选 [Intel 版](https://github.com/sansanye2026-blip/WhiteCircle/releases/download/v2.2.0-beta.9/WhiteCircle-2.2.0-beta.9-mac-x64.dmg)。白圈需要 macOS 13 或更高版本，本地智能模型需要 macOS 14 或更高版本。
- **Windows**　在「设置 → 系统 → 系统信息」查看系统类型。大多数电脑选 [Intel / AMD 版](https://github.com/sansanye2026-blip/WhiteCircle/releases/download/v2.2.0-beta.9/WhiteCircle-2.2.0-beta.9-win-x64.exe)，ARM 电脑选 [ARM64 版](https://github.com/sansanye2026-blip/WhiteCircle/releases/download/v2.2.0-beta.9/WhiteCircle-2.2.0-beta.9-win-arm64.exe)。推荐 Windows 11，ARM 版的视频工具需要 x64 兼容环境。
- **内测范围**　Apple 芯片 Mac 已实测，Intel 版通过 Rosetta 验证，两款 Windows 安装包均已解包校验。Intel Mac 和 Windows 尚未在对应硬件上实测。Mac 版采用临时签名，未经 Apple 公证，Windows 版未签名，首次打开时系统可能拦截。
- **下载说明**　安装包仅在 GitHub 发布。GitHub 自动生成的 Source code 压缩包只包含页面文案和配图。白圈桌面程序的源代码保留私有。

</details>

<img src="docs/images/01-workspace.png" alt="白圈工作台截图，左侧原图与右侧遮脸结果并排，下方可选处理模式，右侧是文件列表" width="100%">

**拖入图片，先看处理前后。** 新用户默认使用「快速遮脸」，无需下载模型或填写 API Key。可以直接导出，也可以先调整白圈，原图会保留。

## 一张拼图，两套穿搭

<img src="docs/images/02-smart-crop.png" alt="普通拼图拆为绿外套和棕红裙两张单图。风衣三视图保留正面、侧面、背面和右侧面部特写。" width="100%">

选 **智能整理**，再开启 **自动裁切**。左边的拼图会拆成两张，外套和长裙各存一份。右边是同一人物穿同一套风衣的正面、侧面和背面，白圈会保留整张三视图，只遮全身人物的脸，留下右侧特写。

如果连特写也要遮，选 **快速遮脸**。白圈会遮住检测到的所有人脸，整张导出。

## 从复制到导出

<img src="docs/images/03-workflow.png" alt="选择剪贴板处理预设、调整白圈大小、查看文件列表和分类导出的四个步骤" width="100%">

1. **收图**　拖入文件或文件夹，也可以开启「自动接收图片」。复制的图片会先放进待处理区，选好预设再开始。
2. **复核**　在「检查与调整」里修改白圈大小，点掉误圈、补上漏掉的人脸，或拖动裁切框。侧脸、小脸和遮挡场景值得多看一眼。
3. **取图**　普通图片与三视图分文件夹保存，结果可从文件列表直接定位。原文件保留，重名时自动加序号。

## 动作参考和视频处理

<img src="docs/images/04-depth-video.png" alt="同一幅花园人像转成带白圈的相对深度图，另有剪辑兼容、视频压缩和无损换封装三个选项" width="100%">

- **深度图 / 视频**　把人物姿态和空间层次转成灰度画面，同步遮脸。图片导出 PNG，视频逐帧处理后导出 MP4。明暗表示相对远近，不能用来精确测距。
- **剪辑兼容**　遇到剪辑软件打不开的视频，可转成 H.264 视频和 AAC 音频，保存为 MP4。
- **减小体积**　压缩视频时可保留原分辨率，或把长边限制在 1920 或 1280 像素。转码和压缩都可能损失细节。
- **无损换封装**　只想换成 MP4 时，源编码兼容就能保留原有音视频流。如果不兼容，白圈会停止并提示。

## 使用提示

- **本地处理**　快速遮脸可离线使用。智能整理可在设置中安装本地视觉模型，深度和视频工具按需下载组件。
- **可选云端服务**　只有自行配置云端视觉接口并同意发送图片预览时，智能整理才会将预览发给所选服务商。第三方接口可能单独计费。
- **导出前复核**　侧脸、小脸和复杂拼图可能漏检或误检。上面的示例使用白圈内置人像和 AI 生成的虚构人物，服装示例已在应用内复核分类、裁切和白圈位置。

遇到问题，请在 [GitHub Issues](https://github.com/sansanye2026-blip/WhiteCircle/issues) 注明系统、芯片、版本和复现步骤。请勿公开私人照片、文件路径或 API Key。
