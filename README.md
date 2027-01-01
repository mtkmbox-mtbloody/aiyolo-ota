# MTKMBOX 算力盒子 · 客户镜像与在线更新

适用于 **Orange Pi 5 Plus 4GB**。推荐配合 **Mt血手真透传盒子** 使用。

**[下载 RC11 系统镜像 ZIP（876.9 MiB）](https://github.com/mtkmbox-mtbloody/aiyolo-ota/releases/download/opi5plus-v1.0.10-rc11/MTKMBOX-OrangePi5Plus-Bookworm-1.0.10-rc11.zip)** · [发布说明与校验值](https://github.com/mtkmbox-mtbloody/aiyolo-ota/releases/tag/opi5plus-v1.0.10-rc11) · [快速上手](#首次使用)

MTKMBOX · © MT血手哥 · [www.mtkmbox.com](https://www.mtkmbox.com)

## 下载系统镜像

**RC11 预发布版尚未实板验收，请保留原卡。**

**完整镜像含四块 EDID 内核。** 原版 RC9 及更早系统只更新应用后，HDMI IN 仍限 256 B。需要完整复刻 384 B 或 512 B 时，请用备用卡烧录 RC11 完整镜像。在「硬件 → HDMI 输入」可分别核对原件长度与驱动上限。[查看接线、核验与 Windows 比对工具](https://github.com/mtkmbox-mtbloody/MTKMBOX-AI-RK3588-RK3576-VS680-YOLO/blob/opi5plus-v1.0.10-rc11/docs/EDID4.md)。

**RC11 的新变化**　新装识别到 RK3588 时默认 3 线程并发、丢弃过期旧帧、推理不限帧。通用 YOLOv8n 需要手动下载和转换，固定为 320×320 INT8。自定义模型推荐先试 320×320。速度优先可试 160×160，小目标可能更容易漏检。

**beta 应用更新**　标准 RC10 约下载 2.65 MB。已有设备在线升级后保留原设置。如需启用三线程，请到「检测 → 采集与性能」，选择 3 线程和「丢弃过期旧帧」，将「推理帧率上限」拉到最左侧并保存。

如已启用 160×160 模型，回滚到 RC10 或更早版本前请先切回旧版支持的模型（例如 320×320）。回滚应用不会恢复模型和配置。

- RC3 至 RC10 的 beta 用户可直接在线更新应用。模型、规则和网络等长期设置保留，更新或重启可能清空临时数据。
- 应用更新不改变 SSH 权限。RC4 或更早系统如需授权后完整免密 sudo，请用备用卡烧录 RC11。RC5 及后续系统无需为此重刷。
- stable 通道不变。RC1 和使用稳定通道的 RC2、v1.0.1 如要试用 RC11，请用备用卡烧录，勿自行更换更新源。

[RC11 更新日志](https://github.com/mtkmbox-mtbloody/aiyolo-ota/releases/download/opi5plus-v1.0.10-rc11/CHANGELOG.txt) · [RC10 历史版本](https://github.com/mtkmbox-mtbloody/aiyolo-ota/releases/tag/opi5plus-v1.0.9-rc10) · [全部版本](https://github.com/mtkmbox-mtbloody/aiyolo-ota/releases)

下载文件名为 `MTKMBOX-OrangePi5Plus-Bookworm-1.0.10-rc11.zip`。本仓库自动生成的 **Source code** 只包含发布文件，无法烧卡。编译应用请使用以下源码入口。

**[查看算力盒子系统源码](https://github.com/mtkmbox-mtbloody/MTKMBOX-AI-RK3588-RK3576-VS680-YOLO)**　·　[下载源码 ZIP](https://github.com/mtkmbox-mtbloody/MTKMBOX-AI-RK3588-RK3576-VS680-YOLO/archive/refs/heads/main.zip)　·　[编译与适配指南](https://github.com/mtkmbox-mtbloody/MTKMBOX-AI-RK3588-RK3576-VS680-YOLO#linux)　·　[AI 安装提示词](https://github.com/mtkmbox-mtbloody/MTKMBOX-AI-RK3588-RK3576-VS680-YOLO/blob/main/AI-INSTALL.txt)

| 项目 | 说明 |
| --- | --- |
| 系统 | Orange Pi Debian 12 Bookworm Server 1.2.2，Linux 6.1.99，ARM64 |
| 存储卡 | 建议使用 32 GB microSD 卡 |
| 解压内容 | 系统镜像 `.img`、快速上手说明 `START-HERE.txt`、更新日志 `CHANGELOG.txt`、镜像校验值 `IMAGE-SHA256.txt` |
| 模型 | MTKMBOX 应用模型库出厂为空。底层系统保留板厂演示文件，未导入应用，也不会自动加载。可导入适配 RK3588 的 `.rknn`，或在板端转换可信来源的 `.pt` 和 `.onnx` |

<table>
  <tr>
    <td><img src="https://raw.githubusercontent.com/mtkmbox-mtbloody/MTKMBOX-AI-RK3588-RK3576-VS680-YOLO/main/docs/images/qq-group.png" width="156" alt="MTKMBOX QQ 交流群二维码"></td>
    <td>
      <strong>QQ 交流群</strong> <code>488657333</code><br>
      用手机 QQ 扫码或搜索群号加入。<br>
      欢迎交流系统安装、开发板适配和二次开发。
    </td>
  </tr>
</table>

## 首次使用

1. **烧录系统**　核对 ZIP 的 SHA-256。使用支持 ZIP64 的工具解压到非 FAT32 磁盘，确保可写入单个 4 GiB 的文件。按 `IMAGE-SHA256.txt` 核验 IMG，校验不一致请停止。用镜像写入工具选择 `.img` 和目标卡，写入并校验。**烧录会清空所选卡，请先备份并核对容量。** 若电脑提示格式化，请取消。
2. **接线开机**　断电插卡，接入路由器网线和透传盒子。将鼠标接到透传盒子，用支持数据传输的 USB 线连接盒子的串口通信端与香橙派。通电后等待首次扩容和安装完成。
3. **打开管理页**　手机或电脑接入同一可信局域网，打开 [http://mtbox.local/](http://mtbox.local/)。如果打不开，请在路由器的 DHCP 设备列表中找到 `mtbox`，用浏览器访问它的局域网 IP 地址。
4. **设置管理员密码**　输入至少 8 位的独立密码，点击“开始配对”。看到提示后先松开鼠标全部按键，再同时按住左右键 2 秒。请在 25 秒内完成。客户版默认关闭 SSH，无需配置 SSH 密钥。
5. **绑定显示器**　先不要接 HDMI IN。将显示器接到香橙派 HDMI OUT，按网页提示读取和核验显示器信息（EDID）。通过后按需选择接法。
   - **普通复制显示**　把显示器接回电脑，电脑另一路 HDMI 输出接到香橙派 HDMI IN，选择复制显示。
   - **软件环出**　保留已核验的单台显示器接在板上一个 HDMI OUT，将电脑 HDMI 输出接到板上 HDMI IN，在「硬件 → HDMI 输入」开启「HDMI 软件环出」。环出显示整幅视频，无检测框，不传音频。切换会短暂中断采集。换屏前先关闭环出，确认输出停止后再换线。
6. **导入模型**　在“模型库”导入并选用模型，在“检测”页选择类别。出厂没有预设按键规则，建议先用“试运行”检查日志。

管理页使用 HTTP，请仅在可信局域网中配对和管理，不要将管理端口映射到公网。请仅在获授权的设备和网络中合法合规使用，尊重他人隐私。

## HDMI 软件环出（延续 RC9 功能）

用手机打开管理页，核对「正在输出」状态和实际画面。输出 Hz 表示时序，环出 FPS 表示实际完成的显示提交帧率。额外时延、高刷新率和颜色表现均待实板验收。详见[接线与排查指南](https://github.com/mtkmbox-mtbloody/MTKMBOX-AI-RK3588-RK3576-VS680-YOLO/blob/main/docs/HDMI_LOOPOUT.md)。

<details>
<summary>RC8 更新日志（相对 RC3）</summary>


3D 人物改用骨骼步行动画，小车换成四门轿车。人物默认使用与小车相同的远景比例。W、A、S、D 自由移动，Shift 加速，R 复位。可调中心点不透明度，H 切换显隐。修复远景天空黑块。总览默认展开“更多移动参数”，可手动收起，已保存的开关和参数保持不变。新增总览移动参数、自适应提前量和串口诊断。YOLOv8n 权重与 COCO128 校准包仅通过第三方镜像 gh-proxy.com 下载，显示速度和进度，校验通过后在盒子本地转换。盒子拒绝重定向，不直连或回退到 GitHub。镜像服务可见下载请求及公网出口 IP。

</details>

**SSH 权限提醒**　新卡默认关闭 SSH。配对后授权电脑具有完整免密 sudo，可读取网络凭据、配置和模型。授权重启后保留，仅授权可信电脑。使用后可关闭并撤销授权，已执行的操作不会自动撤回。

## 使用提示

- 在“模型库”选择兼容的 RKNN v6 模型后，等待系统识别输入尺寸和 6 或 9 输出布局。核对类别顺序，再点“试跑并切换”。已适配的 RKNN 可直接导入。
- 需要本地 AI Agent 连接时，在“网络与系统 → 系统 → SSH 远程访问”初始化。仅提交公钥，核对指纹后用实体按键确认。授权可撤销。请勿将配对指引、密码或私钥发给他人。

## 在线更新与公钥

**使用上面的客户镜像，无需手动配置 OTA 公钥或更新地址。** 首次安装会自动部署 Ed25519 验签公钥。系统使用公钥核对更新清单的签名，客户不需要生成密钥。

**从 RC2 开始**，在“网络与系统 → 系统 → 软件更新”中点击“检查更新”。有可用版本时请核对更新说明，暂停正在运行的任务后点“安装更新”。安装期间保持供电，完成后刷新页面，必要时重新登录。

### v1.0.1 · 官方公告

RC3 及后续版本已包含此功能。

- 登录后可查看官方公告。勾选“本次公告不再提醒”并关闭，当前浏览器会记住选择。后续内容更新时会重新提示。点击顶部铃铛可再次查看。
- 设备从固定站点读取签名公告，断网时仍可使用本地管理页。请求不会携带模型、规则、登录凭据或设备编号。托管方能看到公网出口 IP。
- 软件更新默认手动检查，官方主源连接失败时会尝试镜像。
- 后续兼容的网页、管理服务、视觉和串口程序、应用运行库可在线增量更新。应用更新保留模型、网络和个人设置。“回滚上一版本”仅还原程序文件。
- RC1 的旧更新通道已停用，升级需重新烧卡。请勿手动混用两代更新源。内核、引导和系统权限等底层变更请按对应版本的说明操作。

<details>
<summary>下载校验值</summary>

压缩包 ZIP 的 SHA-256

```text
9445115f0dfabd5fa180e7ae9b7782ec5368ed9a4c14380684c5c076a78b3217
```

解压后 IMG 的 SHA-256

```text
45d0816e00db9922422f2fd657a83a2e7705cbef3b613a89536ce3fdedde0c3c
```

</details>

<details>
<summary>维护人员参考 · 验签公钥和更新源</summary>

仅在自行安装系统或排查验签问题时核对。公钥文件位于 `/etc/aiyolo/ota_pubkey.hex`，权限为 `0640`，属主和属组为 `root:aiyolo`。

```text
750a61fd78eaee54cedefadec156166b62059176b0a37eb2eba115e3abaf493e
```

| 应用通道 | 清单 |
| --- | --- |
| RC2 稳定版 · GitHub Pages 主源 | [opi5plus/v2/stable/update-manifest.json](https://mtkmbox-mtbloody.github.io/aiyolo-ota/opi5plus/v2/stable/update-manifest.json) |
| RC2 稳定版 · Cloudflare Pages 镜像 | [opi5plus/v2/stable/update-manifest.json](https://aiyolo-ota.pages.dev/opi5plus/v2/stable/update-manifest.json) |
| RC3 起预发布版 · GitHub Pages 主源 | [opi5plus/v2/beta/update-manifest.json](https://mtkmbox-mtbloody.github.io/aiyolo-ota/opi5plus/v2/beta/update-manifest.json) |
| RC3 起预发布版 · Cloudflare Pages 镜像 | [opi5plus/v2/beta/update-manifest.json](https://aiyolo-ota.pages.dev/opi5plus/v2/beta/update-manifest.json) |

清单使用相对路径引用 `blobs/*.gz` 和可选的 `patches/*.cdelta`。两个站点可以共用同一份签名清单。

</details>

## 问题反馈

在管理页打开“问题反馈”，或直接发邮件到 [mtkmbox@163.com](mailto:mtkmbox@163.com)。请附上版本、复现步骤和实际现象。表单原文会带入邮件，请在发送前移除密码、密钥和个人信息。
