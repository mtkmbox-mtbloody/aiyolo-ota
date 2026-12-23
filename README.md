# MTKMBOX 算力盒子 · 客户镜像与在线更新

适用于 **Orange Pi 5 Plus 4GB**。推荐配合 **Mt血手真透传盒子** 使用。

## 下载系统镜像

**[下载 v1.0.0-rc2 客户镜像 ZIP（约 881 MiB）](https://github.com/mtkmbox-mtbloody/aiyolo-ota/releases/download/opi5plus-v1.0.0-rc2/MTKMBOX-OrangePi5Plus-Bookworm-1.0.0-rc2.zip)**　·　[查看发布说明](https://github.com/mtkmbox-mtbloody/aiyolo-ota/releases/tag/opi5plus-v1.0.0-rc2)　·　[全部版本](https://github.com/mtkmbox-mtbloody/aiyolo-ota/releases)

> **RC1 用户升级至 RC2 需要重新烧卡。** 旧卡中的模型、规则与设置不会自动迁移，请先备份重要文件。可随时下载 [RC1 历史版本](https://github.com/mtkmbox-mtbloody/aiyolo-ota/releases/tag/opi5plus-v1.0.0-rc1)。
>
> 当前为预发布版。已完成镜像校验和隔离环境启动检查，尚未完成新卡实板验收。请使用备用 microSD 卡，保留原来的系统卡。

下载文件名为 `MTKMBOX-OrangePi5Plus-Bookworm-1.0.0-rc2.zip`。GitHub 的绿色 **Code** 按钮和 **Source code** 附件只提供本仓库文件，无法用于烧卡。

| 项目 | 说明 |
| --- | --- |
| 系统 | Orange Pi Debian 12 Bookworm Server 1.2.2，Linux 6.1.99，ARM64 |
| 存储卡 | 建议使用 32 GB microSD 卡 |
| 解压内容 | 系统镜像 `.img`、快速上手说明 `START-HERE.txt`、镜像校验值 `IMAGE-SHA256.txt` |
| 模型 | 未预装模型。可导入适配 RK3588 的 `.rknn`，或在板端转换可信来源的 `.pt` 和 `.onnx` |

## 首次使用

1. **烧录系统**　使用支持 ZIP64 的工具解压到非 FAT32 磁盘，确保可写入单个 4 GiB 的文件。用镜像写入工具选择 `.img` 和目标卡，写入并校验。**烧录会清空所选卡，请先备份并核对容量。** 若电脑提示格式化，请取消。
2. **接线开机**　断电插卡，接入路由器网线和透传盒子。将鼠标接到透传盒子，用支持数据传输的 USB 线连接盒子的串口通信端与香橙派。通电后等待首次扩容和安装完成。
3. **打开管理页**　手机或电脑接入同一可信局域网，打开 [http://mtbox.local/](http://mtbox.local/)。如果打不开，请在路由器的 DHCP 设备列表中找到 `mtbox`，用浏览器访问它的局域网 IP 地址。
4. **设置管理员密码**　输入至少 8 位的独立密码，点击“开始配对”。看到提示后先松开鼠标全部按键，再同时按住左右键 2 秒。请在 25 秒内完成。客户版默认关闭 SSH，无需配置 SSH 密钥。
5. **绑定显示器**　先不要接 HDMI IN。将显示器接到香橙派 HDMI OUT，按网页提示读取和核验显示器信息（EDID）。通过后把显示器接回电脑，再将电脑另一路 HDMI 输出接到香橙派 HDMI IN，选择复制显示。
6. **导入模型**　在“模型库”导入并选用模型，在“检测”页选择类别。出厂没有预设按键规则，建议先用“试运行”检查日志。

管理页使用 HTTP，请仅在可信局域网中配对和管理，不要将管理端口映射到公网。

## RC2 使用提示

- 在“模型库”选择兼容的 RKNN v6 模型后，等待系统识别输入尺寸和 6 或 9 输出布局。核对类别顺序，再点“试跑并切换”。已适配的 RKNN 可直接导入。
- 需要本地 AI Agent 连接时，在“网络与系统 → 系统 → SSH 远程访问”初始化。仅提交公钥，核对指纹后用实体按键确认。授权可撤销。请勿将配对指引、密码或私钥发给他人。

## 在线更新与公钥

**使用上面的客户镜像，无需手动配置 OTA 公钥或更新地址。** 首次安装会自动部署 Ed25519 验签公钥。系统使用公钥核对更新清单的签名，客户不需要生成密钥。

**从 RC2 开始**，在“网络与系统 → 系统 → 软件更新”中点击“检查更新”。有可用版本时请核对更新说明，暂停正在运行的任务后点“安装更新”。安装期间保持供电，完成后刷新页面，必要时重新登录。

### v1.0.1 · 官方公告

已安装 RC2 的用户可直接在线升级，预计下载 **2.93 MiB**。安装会重启管理服务，建议暂停任务再操作。升级完成后刷新网页，必要时重新登录。首次烧卡仍使用上面的 RC2 镜像。

- 登录后可查看官方公告。勾选“本次公告不再提醒”并关闭，当前浏览器会记住选择。后续内容更新时会重新提示。点击顶部铃铛可再次查看。
- 设备从固定站点读取签名公告，断网时仍可使用本地管理页。请求不会携带模型、规则、登录凭据或设备编号。托管方能看到公网出口 IP。
- 软件更新默认手动检查，官方主源连接失败时会尝试镜像。
- 后续兼容的网页、管理服务、视觉和串口程序、应用运行库可在线增量更新。应用更新保留模型、网络和个人设置。“回滚上一版本”仅还原程序文件。
- RC1 的旧更新通道已停用，升级需重新烧卡。请勿手动混用两代更新源。内核、引导和系统权限等底层变更请按对应版本的说明操作。

<details>
<summary>下载校验值</summary>

压缩包 ZIP 的 SHA-256

```text
71185c859494289af11afd69897099d9c678c3c36ab058fda8f62efa685ac980
```

解压后 IMG 的 SHA-256

```text
b10d94421dc2f6cf7552792171322ef242c440779dc683177454a0ef4680665e
```

</details>

<details>
<summary>维护人员参考 · 验签公钥和更新源</summary>

仅在自行安装系统或排查验签问题时核对。公钥文件位于 `/etc/aiyolo/ota_pubkey.hex`，权限为 `0640`，属主和属组为 `root:aiyolo`。

```text
750a61fd78eaee54cedefadec156166b62059176b0a37eb2eba115e3abaf493e
```

| RC2 应用通道 | 清单 |
| --- | --- |
| GitHub Pages 主源 | [opi5plus/v2/stable/update-manifest.json](https://mtkmbox-mtbloody.github.io/aiyolo-ota/opi5plus/v2/stable/update-manifest.json) |
| Cloudflare Pages 镜像 | [opi5plus/v2/stable/update-manifest.json](https://aiyolo-ota.pages.dev/opi5plus/v2/stable/update-manifest.json) |

清单使用相对路径引用 `blobs/*.gz` 和可选的 `patches/*.cdelta`。两个站点可以共用同一份签名清单。

</details>

## 问题反馈

在管理页打开“问题反馈”，或直接发邮件到 [mtkmbox@163.com](mailto:mtkmbox@163.com)。请附上版本、复现步骤和实际现象。表单原文会带入邮件，请在发送前移除密码、密钥和个人信息。
