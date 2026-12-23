# MTKMBOX 算力盒子 · 客户镜像与在线更新

适用于 **Orange Pi 5 Plus 4GB**。推荐配合 **Mt血手真透传盒子** 使用。

## 下载系统镜像

**[下载 v1.0.2-rc3 客户镜像 ZIP（约 881 MiB）](https://github.com/mtkmbox-mtbloody/aiyolo-ota/releases/download/opi5plus-v1.0.2-rc3/MTKMBOX-OrangePi5Plus-Bookworm-1.0.2-rc3.zip)**　·　[发布说明](https://github.com/mtkmbox-mtbloody/aiyolo-ota/releases/tag/opi5plus-v1.0.2-rc3)　·　[更新日志](https://github.com/mtkmbox-mtbloody/aiyolo-ota/releases/download/opi5plus-v1.0.2-rc3/CHANGELOG.txt)　·　[全部版本](https://github.com/mtkmbox-mtbloody/aiyolo-ota/releases)

> 新卡已包含本次更新。RC3 为预发布版，已完成镜像和隔离环境检查，尚待新卡实板验收。
>
> RC3 使用独立的预发布更新通道。RC2 和 v1.0.1 设备继续使用原有稳定通道，不会自动切换到 RC3。若要体验本版，建议使用备用卡烧录，保留原卡。
>
> 从 RC1 升级需要重新烧卡。烧录前请备份重要文件。历史镜像可从 [RC2](https://github.com/mtkmbox-mtbloody/aiyolo-ota/releases/tag/opi5plus-v1.0.0-rc2) 和 [RC1](https://github.com/mtkmbox-mtbloody/aiyolo-ota/releases/tag/opi5plus-v1.0.0-rc1) 下载。

下载文件名为 `MTKMBOX-OrangePi5Plus-Bookworm-1.0.2-rc3.zip`。GitHub 自动生成的 Source code 包不能烧卡。

| 项目 | 说明 |
| --- | --- |
| 系统 | Orange Pi Debian 12 Bookworm Server 1.2.2，Linux 6.1.99，ARM64 |
| 存储卡 | 建议使用 32 GB microSD 卡 |
| 解压内容 | 系统镜像 `.img`、快速上手说明 `START-HERE.txt`、更新日志 `CHANGELOG.txt`、镜像校验值 `IMAGE-SHA256.txt` |
| 模型 | 未预装模型。可导入适配 RK3588 的 `.rknn`，或在板端转换可信来源的 `.pt` 和 `.onnx` |

## 首次使用

1. **烧录系统**　使用支持 ZIP64 的工具解压到非 FAT32 磁盘，确保可写入单个 4 GiB 的文件。用镜像写入工具选择 `.img` 和目标卡，写入并校验。**烧录会清空所选卡，请先备份并核对容量。** 若电脑提示格式化，请取消。
2. **接线开机**　断电插卡，接入路由器网线和透传盒子。将鼠标接到透传盒子，用支持数据传输的 USB 线连接盒子的串口通信端与香橙派。通电后等待首次扩容和安装完成。
3. **打开管理页**　手机或电脑接入同一可信局域网，打开 [http://mtbox.local/](http://mtbox.local/)。如果打不开，请在路由器的 DHCP 设备列表中找到 `mtbox`，用浏览器访问它的局域网 IP 地址。
4. **设置管理员密码**　输入至少 8 位的独立密码，点击“开始配对”。看到提示后先松开鼠标全部按键，再同时按住左右键 2 秒。请在 25 秒内完成。客户版默认关闭 SSH，无需配置 SSH 密钥。
5. **绑定显示器**　先不要接 HDMI IN。将显示器接到香橙派 HDMI OUT，按网页提示读取和核验显示器信息（EDID）。通过后把显示器接回电脑，再将电脑另一路 HDMI 输出接到香橙派 HDMI IN，选择复制显示。
6. **导入模型**　在“模型库”导入并选用模型，在“检测”页选择类别。出厂没有预设按键规则，建议先用“试运行”检查日志。

管理页使用 HTTP，请仅在可信局域网中配对和管理，不要将管理端口映射到公网。

## RC3 更新日志

- **按住可换目标**　优先跟踪当前目标。原目标消失、换号或不再符合规则时，自动选择离检测区域中心最近的合格目标。无目标时等待，松键即停。
- **筛选条件继续生效**　新目标仍需满足类别、置信度、范围、目标数和连续确认帧数。同一次按住内换目标无需再等冷却。若只想跟踪某一类，请指定类别并先试运行。
- **短时中断恢复**　同一视频源短暂停顿后等待有效新帧。按键读取超时后，核实仍是同一次按住才恢复。真实断线、按键冲突或切换模型后仍需松开重按。转圈测试在写入前再次检查执行权限。
- **内置 v1.0.1 的官方公告功能**　登录后可从铃铛查看已发布的适用公告，支持本次不再提醒。新卡不需要先在线升级。

## 使用提示

- 在“模型库”选择兼容的 RKNN v6 模型后，等待系统识别输入尺寸和 6 或 9 输出布局。核对类别顺序，再点“试跑并切换”。已适配的 RKNN 可直接导入。
- 需要本地 AI Agent 连接时，在“网络与系统 → 系统 → SSH 远程访问”初始化。仅提交公钥，核对指纹后用实体按键确认。授权可撤销。请勿将配对指引、密码或私钥发给他人。

## 在线更新与公钥

**使用上面的客户镜像，无需手动配置 OTA 公钥或更新地址。** 首次安装会自动部署 Ed25519 验签公钥。系统使用公钥核对更新清单的签名，客户不需要生成密钥。

**从 RC2 开始**，在“网络与系统 → 系统 → 软件更新”中点击“检查更新”。有可用版本时请核对更新说明，暂停正在运行的任务后点“安装更新”。安装期间保持供电，完成后刷新页面，必要时重新登录。

### v1.0.1 · 官方公告

RC3 已包含此功能。

- 登录后可查看官方公告。勾选“本次公告不再提醒”并关闭，当前浏览器会记住选择。后续内容更新时会重新提示。点击顶部铃铛可再次查看。
- 设备从固定站点读取签名公告，断网时仍可使用本地管理页。请求不会携带模型、规则、登录凭据或设备编号。托管方能看到公网出口 IP。
- 软件更新默认手动检查，官方主源连接失败时会尝试镜像。
- 后续兼容的网页、管理服务、视觉和串口程序、应用运行库可在线增量更新。应用更新保留模型、网络和个人设置。“回滚上一版本”仅还原程序文件。
- RC1 的旧更新通道已停用，升级需重新烧卡。请勿手动混用两代更新源。内核、引导和系统权限等底层变更请按对应版本的说明操作。

<details>
<summary>下载校验值</summary>

压缩包 ZIP 的 SHA-256

```text
8353a606bb471a3e84e544521ae7fec51a40e158cec5b20c76ede3d5962ffa51
```

解压后 IMG 的 SHA-256

```text
2811f8dd2b523d1c96e22a806c013cb784fba565e732d7764d7d6c532e700003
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
| RC3 预发布版 · GitHub Pages 主源 | [opi5plus/v2/beta/update-manifest.json](https://mtkmbox-mtbloody.github.io/aiyolo-ota/opi5plus/v2/beta/update-manifest.json) |
| RC3 预发布版 · Cloudflare Pages 镜像 | [opi5plus/v2/beta/update-manifest.json](https://aiyolo-ota.pages.dev/opi5plus/v2/beta/update-manifest.json) |

清单使用相对路径引用 `blobs/*.gz` 和可选的 `patches/*.cdelta`。两个站点可以共用同一份签名清单。

</details>

## 问题反馈

在管理页打开“问题反馈”，或直接发邮件到 [mtkmbox@163.com](mailto:mtkmbox@163.com)。请附上版本、复现步骤和实际现象。表单原文会带入邮件，请在发送前移除密码、密钥和个人信息。
