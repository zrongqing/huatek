# DevkitPrism 目录结构

在 `huatek/devkit` 下打开 [DevkitPrism.slnx](../DevkitPrism.slnx)。解决方案包含 9 个应用与库项目、2 个测试项目。

```text
devkit/
├── DevkitPrism.slnx
├── Directory.Build.props           # 版本、目标平台和输出目录
├── Directory.Packages.props        # NuGet 包版本
├── global.json                     # .NET SDK
├── NuGet.config                    # 包源
├── src/
│   ├── Devkit/                     # WPF 主程序、启动和依赖注入
│   ├── Devkit.Core/                # 无 WPF 依赖的核心类型与工具
│   ├── Devkit.Core.UI/             # WPF、Syncfusion 与 MVVM 公共组件
│   ├── Devkit.Prism/               # Prism 与 DryIoc 适配
│   ├── Modules/
│   │   ├── Module.Build.props      # 动态模块输出与依赖处理
│   │   ├── Devkit.Modules.Barcode2/
│   │   ├── Devkit.Modules.Demo/
│   │   └── Devkit.Modules.ModuleName/
│   └── Services/
│       ├── Devkit.Services.Interfaces/
│       └── Devkit.Services/
├── tests/
│   ├── Devkit.Loading.Tests/
│   └── Devkit.Modules.ModuleName.Tests/
├── packaging/                      # PowerShell 打包脚本和 Inno Setup 安装器定义
├── templates/                      # HTTP 调用模板
├── docs/                           # 开发、配置与发布资料
└── build/client/                   # 本机生成的构建与打包产物
```

主程序从 `src/Devkit/App.xaml.cs` 启动。页面和视图模型分别放在所属项目的 `Views` 与 `ViewModels`。应用服务通过接口注入，契约和实现按功能在两个服务项目中对应组织。详细边界见 [源码协作规则](../src/AGENTS.md)。

在 `devkit` 执行 `dotnet build DevkitPrism.slnx -c Release`。主程序和动态模块的输出根目录由 `Directory.Build.props` 统一指定。打包脚本使用同一目录收集模块，生成的安装器位于 `build/client/package/`。

[构建与运行](../README.md) · [打包与安装](client/packaging.md) · [GitFlow](client/gitflow.md)
