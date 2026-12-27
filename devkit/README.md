# Devkit 桌面客户端

[DevkitPrism.slnx](DevkitPrism.slnx) 包含 WPF 主程序、Prism 和 DryIoc 基础设施、服务、三个动态模块及两个测试项目。使用 Windows x64 和 [global.json](global.json) 指定的 .NET 10 SDK。

## 构建与运行

在 `huatek` 仓库根目录打开 PowerShell，先进入 `devkit`，使 .NET CLI 读取本目录的 SDK 配置。

```powershell
Set-Location devkit
dotnet build DevkitPrism.slnx -c Release
dotnet run --project src/Devkit/Devkit.csproj
```

通过环境变量 `DEVKIT_API_BASE_URL` 设置网关地址，`DEVKIT_MENU_CONFIG_URL` 可覆盖菜单地址。Syncfusion 许可证从本机 `SYNCFUSION_LICENSE_KEY` 读取。服务端 OpenAPI 与版本化 HTTP 契约由 [Devkit](https://github.com/zrongqing/Devkit) 维护。

## 打包与发布

在本目录执行 `pwsh ./packaging/Package-Devkit.ps1`。需要 Inno Setup 6。脚本执行完整测试，成功后在 `build/client/package/` 输出 Windows x64 安装器和 SHA-256。构建输出由 Git 忽略。

- [GitFlow 分支与发布](docs/client/gitflow.md)
- [GitHub Actions 工作流](docs/client/github-workflows.md)
- [安装器参数与故障排查](docs/client/packaging.md)

## 工程资料

- [技术栈](TECH_STACK.md) · [协作规则](AGENTS.md) · [目录结构](docs/project-structure.md) · [项目分层](src/AGENTS.md)
- [分端导航](docs/navigation-framework.md) · [菜单接入](docs/navigation-client.md) · [HTTP 调用模板](templates/WorkspaceApi.http)
- [动态模块改造](docs/client/dev/DevkitPrism%20可动态卸载模块改造.md) · [开发记录](docs/dev/开发记录.md)
- [Barcode2 使用说明](src/Modules/Devkit.Modules.Barcode2/README.md) · [SQLite 配置方案](docs/ai_plan/Barcode2%20本地%20SQLite%20配置中心.md)

客户端从 [Devkit 119ce2e](https://github.com/zrongqing/Devkit/tree/119ce2eccc5b43d0cb41f278aa12c43b8c2506a0/client) 迁入。原项目的 [Apache 2.0 许可文本](LICENSE) 随源码保留，旧提交和已发布版本在原仓库查阅。
