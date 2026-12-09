# scoop-bucket

个人自用的 [Scoop](https://scoop.sh) bucket，收录我自己维护的 manifest。

## 安装与使用

```pwsh
scoop bucket add scoop-bucket https://github.com/YRSB/scoop-bucket
scoop install scoop-bucket/<应用名>
```

验证尚未推送的 manifest：把 Scoop 指向本地 clone，路径必须写成 `file:///`。

manifest 由工作流自动更新；没有 `scoop bucket update` 的 Scoop 版本，可用 `scoop bucket list` 查到本地 bucket 名后重新 clone。

## 应用

| 应用 | 说明 | 注意 |
| --- | --- | --- |
| [svt-av1-essential](https://github.com/nekotrix/SVT-AV1-Essential) | SVT-AV1 分支：默认参数更实用，支持自动胶片颗粒分析、场景切换检测与 FFMS2 输入 | Windows x64 Generic 版，shim：`SvtAv1EncApp`、`SvtFgEssential`、`SvtScdEssential`；与 Optimized 版互斥 |
| [svt-av1-essential-optimized](https://github.com/nekotrix/SVT-AV1-Essential) | 同上，但使用 x86-64-v3 Optimized 构建 | 需支持 AVX2/FMA/BMI2 的 CPU；与 Generic 版 shim 同名，只能装一版，换版前先卸载 |
| [videometricslab](https://github.com/4KVCD/VideoMetricsLab) | 测量和对比视频编码质量：VMAF、VMAF NEG、PSNR、SSIM、XPSNR、SSIMULACRA2、Butteraugli、ColorVideo VDP | 需 FFmpeg 9 及以上且带 libvmaf（未写入 `depends`，`PATH` 找不到时弹窗询问） |
| [opencode2api](https://github.com/jasonxu114514/opencode2api) | Go 写的 OpenCode Zen 网关，兼容 OpenAI/Anthropic API，带密钥与代理池、自动路由和 WebUI | 配置在 `~/scoop/persist/opencode2api/config.json`；示例 API 监听 `127.0.0.1:8080`、WebUI 监听 `0.0.0.0:8081`，对外暴露前先改 `server_keys` 和 `webui.password` |
| [garbro](https://github.com/crskycode/GARbro) | 视觉小说资源浏览器：打开、解包游戏用的各种压缩包格式 | 运行 `GARbro.GUI.exe`，需 .NET Framework 4.7.2 及以上（Win10/11 自带）；本 bucket 跟 crskycode 的 Mod 版，上游 [morkt/GARbro](https://github.com/morkt/GARbro) |
| [lunatranslator](https://github.com/HIllya51/LunaTranslator) | 视觉小说翻译器：HOOK 取文、OCR、语音合成，接入多种翻译引擎 | 仅 x64（Win10/11）；设置与翻译记录存在 `~/scoop/persist/lunatranslator`，升级不丢。extras 同名 manifest 停在 10.17.1.11，要用本 bucket 的 12.x 需写全 `scoop install scoop-bucket/lunatranslator` |
| [galtransl](https://github.com/GalTransl/GalTransl) | 接 GPT/Claude/DeepSeek/Sakura 等大模型 API 的 Galgame 提取翻译工具，图形界面，无需 Python | 字典与翻译指南在 `~/scoop/persist/galtransl`，会话与设置在 `~/.galtransl`，升级不丢；用 `scoop update` 升级，不要用内置升级 |
| [argus](https://github.com/Ray-lea/Argus) | Rust + GPUI Kit 写的现代 Windows 任务管理器：进程/性能/历史回溯、文件占用、端口与服务、托盘监控 | 用免安装版（shim：`argus`）；设置与历史在 `%APPDATA%/dev.argus.taskmanager` 和 `%LOCALAPPDATA%/dev.argus.taskmanager`，升级不丢；需 Win10 22H2 及以上、DirectX 11 |
| [fluentcleaner](https://github.com/builtbybel/FluentCleaner) | 透明无广告的 CCleaner 替代品，WinUI 3 现代版：Winapp2 规则、自定义清理、调整项与可移植数据库 | 只收 Modern ZIP（shim：`fluentcleaner`），不收 Classic；需 Win10 1809+ 和 Windows App SDK 2.0.1 x64 运行时；设置与规则在 `~/scoop/persist/fluentcleaner`，升级不丢 |

## 维护

- **Excavator**（`.github/workflows/excavator.yml`）：每 4 小时检查一次 `checkver`，发现新版就开 PR 更新版本号和 hash。
- **Pull Requests**（`.github/workflows/pull_request.yml`）：校验每个 PR 的 JSON 格式、必填字段、下载得到的 hash、`checkver` 与 `autoupdate`。

Fork 需要在 `Settings > Actions > General > Workflow permissions` 中把 workflow 权限设为 `Read and write`（本仓库已这样设置）。新增或修改 manifest 前，请先读 [AGENTS.md](AGENTS.md)。

## 许可

manifest 以公有领域方式发布，见 [LICENSE](LICENSE)。应用本身各有各的许可，二次分发之前请先看上游项目的许可。
