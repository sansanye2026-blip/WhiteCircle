<div align="center">
  <img src="docs/images/01-workspace.png" alt="白圈工作台截图，左侧原图与右侧遮脸结果并排，下方可选处理模式，右侧是文件列表" width="100%">
  <h1>白圈 · WhiteCircle</h1>
  <p><strong>整理服装、角色和动作参考的 AI 工作台</strong></p>
  <p>拖入一组照片，给人脸加白圈，把每套穿搭单独存好。需要动作参考时，还能生成深度图和深度视频。</p>
  <p><strong>免费使用</strong>　·　2.2.0-beta.9　·　macOS / Windows　·　由&nbsp;SansanYe&nbsp;制作</p>
  <p><a href="https://github.com/sansanye2026-blip/WhiteCircle/releases/tag/v2.2.0-beta.9"><strong>免费下载</strong></a>　 · 　<a href="#开始使用">使用说明</a>　 · 　<a href="https://github.com/sansanye2026-blip/WhiteCircle/issues">反馈问题</a></p>
</div>

## 免费下载

选择与你的电脑匹配的版本。安装包仅在 GitHub 发布，无需付费、注册或激活。

| 电脑 | 下载安装包 |
| --- | --- |
| Mac · Apple 芯片（M 系列） | [下载 ARM64 版](https://github.com/sansanye2026-blip/WhiteCircle/releases/download/v2.2.0-beta.9/WhiteCircle-2.2.0-beta.9-mac-arm64.dmg) |
| Mac · Intel 芯片 | [下载 x64 版](https://github.com/sansanye2026-blip/WhiteCircle/releases/download/v2.2.0-beta.9/WhiteCircle-2.2.0-beta.9-mac-x64.dmg) |
| Windows · Intel / AMD | [下载 x64 版](https://github.com/sansanye2026-blip/WhiteCircle/releases/download/v2.2.0-beta.9/WhiteCircle-2.2.0-beta.9-win-x64.exe) |
| Windows · ARM 芯片 | [下载 ARM64 版](https://github.com/sansanye2026-blip/WhiteCircle/releases/download/v2.2.0-beta.9/WhiteCircle-2.2.0-beta.9-win-arm64.exe) |

[版本说明](https://github.com/sansanye2026-blip/WhiteCircle/releases/tag/v2.2.0-beta.9)　·　[SHA-256 校验文件](https://github.com/sansanye2026-blip/WhiteCircle/releases/download/v2.2.0-beta.9/SHA256SUMS.txt)

本次为免费预览版。Apple 芯片 Mac 已实测，Intel 版通过 Rosetta 验证，Windows 两版均已解包校验，尚未在 Windows 电脑上实测。Mac 版使用临时签名，未经 Apple 公证，Windows 版未签名，首次打开时系统可能拦截。

## 一张拼图，两套穿搭

<img src="docs/images/02-smart-crop.png" alt="普通拼图拆为绿外套和棕红裙两张单图。风衣三视图保留正面、侧面、背面和右侧面部特写。" width="100%">

选 **智能整理**，再开启 **自动裁切**。左边的拼图会拆成两张，外套和长裙各存一份。右边是同一人物穿同一套风衣的正面、侧面和背面，白圈会保留整张三视图，只遮全身人物的脸，留下右侧特写。

如果连特写也要遮，选 **快速遮脸**。内置检测器会给检测到的所有人脸加圈，整张导出，无需另装视觉模型或填写 API Key。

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

## 开始使用

- **免费使用**　无需购买、注册、激活码或设备绑定。新用户默认使用「快速遮脸」。如果旧版提示激活，请改用本页免费版。
- **本地处理**　快速遮脸可离线运行。智能整理可安装本地视觉模型，深度和视频工具按需下载组件。只有主动配置并允许使用云端视觉接口时，智能整理才会把图片预览发送给所选服务商。第三方服务可能另行收费。
- **示例说明**　主界面取自 2.2.0-beta.9，功能图使用内置人像和 AI 生成的虚构人物素材。服装示例用应用内工具复核了白圈、图片分类和裁切范围。自动检测可能漏检或误检，分享前请检查结果。

此仓库提供安装包、产品展示和问题反馈。提交反馈时请注明系统、白圈版本和复现步骤，避免公开包含隐私的照片、文件路径或 API Key。
