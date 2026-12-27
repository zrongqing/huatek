# Devkit 客户端 GitFlow

Git 命令在 `huatek` 仓库执行。`devkit/` 是项目目录，使用仓库根目录的 `.git` 和 `.github/workflows/`。以下流程只需要标准 Git。

| 分支 | 起点 | PR 目标 | 用途 |
| --- | --- | --- | --- |
| `main` | 长期分支 | `develop` | 保留正式发布记录，发布或热修复后合回开发分支 |
| `develop` | `main` | 以此切出发布分支 | 集成日常开发 |
| `feature/*`、`fix/*` | `develop` | `develop` | 功能和普通缺陷 |
| `release/*` | `develop` | `main` | 冻结版本、验收、修复发布问题 |
| `hotfix/*` | `main` | `main` | 紧急修复并递增补丁版本 |

## 首次接入

先将 `develop` 发布到远端，迁移分支 `feature/devkit-client` 通过 PR 合入 `develop`。首次发布沿用下述流程。原仓库已有 `client-v0.0.1` 至 `client-v0.0.3`，保留原标签和安装包。下一次正式发布使用未发布过的新版本。

## 日常开发

```powershell
git switch develop
git pull --ff-only origin develop
git switch -c feature/menu-tabs
```

完成变更并提交后，推送当前分支并创建指向 `develop` 的 PR。提交标题示例为 `[client][feat] 支持菜单页签复用`。在 `devkit` 目录执行 `dotnet build DevkitPrism.slnx -c Release`。

[Client CI](../../../.github/workflows/client-ci.yml) 对指向 `develop`、`main`、`release/*` 和 `hotfix/*` 的客户端 PR 运行还原、Release 构建及完整测试。向 `develop`、`release/*` 和 `hotfix/*` 推送客户端相关变更也会触发检查。只有 `release/*` 和 `hotfix/*` 的 PR 可通过指向 `main` 的分支检查。

## 正式发布

1. 从最新的 `develop` 执行 `git switch -c release/0.0.4`。以下以 `0.0.4` 为例。
2. 将 [Directory.Build.props](../../Directory.Build.props) 中的 `VersionPrefix` 更新为 `0.0.4`，提交并推送该分支。通过 PR 合入 `main`。
3. [Package Devkit Client](../../../.github/workflows/client-package.yml) 在 `main` 收到客户端相关变更时生成 `0.0.4-ci.<编号>` 安装包。也可从 Actions 手动打包。校验产物并确认待发布提交。
4. 在已验收的 `main` 提交上创建带注释标签并单独推送该标签。若 `main` 已前移，将示例中的 `HEAD` 换成验收过的提交 SHA。

```powershell
git switch main
git pull --ff-only origin main
git tag -a client-v0.0.4 HEAD -m "Devkit Client 0.0.4"
git push origin client-v0.0.4
```

5. [Release Devkit Client](../../../.github/workflows/client-release.yml) 复用打包工作流。它要求标签为 `client-vX.Y.Z`，版本匹配源码且提交属于 `origin/main`。全量测试和 SHA-256 校验通过后才创建 GitHub Release。已存在的版本不会被覆盖。
6. 确认 Release 包含 EXE 和同名 `.sha256`，通过 `main → develop` 的 PR 同步发布变更。保留合并历史，随后可删除短期分支。

## 紧急修复

从最新 `main` 切出 `hotfix/0.0.5`，修复后更新 `VersionPrefix` 并向 `main` 提 PR。按正式发布步骤打包、验收、推送新标签，再合回 `develop`。若已有进行中的发布分支，也要同步修复并检查版本号。

## GitHub 仓库设置

建议保护 `main` 和 `develop`，要求通过 PR 合并，限制直接推送。客户端 PR 应通过 `Client build and test`。工作流按 `devkit/**` 和 `.github/workflows/client-*.yml` 过滤路径，其他项目的 PR 不会触发该检查。请勿将它设为所有路径的必需检查。为 `client-v*` 配置标签创建权限，禁止移动或删除已发布标签。首次合入工作流后，在 GitHub 仓库设置中启用这些规则。工作流文件本身不会更改远端保护设置。

[打包与安装](packaging.md) · [工作流详解](github-workflows.md)

拆仓前的设计见 [Devkit 三端独立发布流程（历史资料）](https://github.com/zrongqing/Devkit/blob/119ce2eccc5b43d0cb41f278aa12c43b8c2506a0/docs/Devkit-GitHub-三端独立发布流程.md)。
