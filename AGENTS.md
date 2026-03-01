# 仓库指南（Repository Guidelines）

## 项目结构与模块组织
本仓库是 Unreal Engine 5.3 项目（`CabbageSisters.uproject`），当前包含一个运行时 C++ 模块。
- `Source/CabbageSisters/`：C++ 代码（`*.h`、`*.cpp`、`*.Build.cs`）。
- `Config/`：项目默认配置（如 `DefaultEngine.ini`、`DefaultInput.ini`）。
- `Content/Game/`：游戏资源与蓝图（如 `01_Blueprint`、`03_UI`、`04_Map`）。
- `Binaries/`、`Intermediate/`、`DerivedDataCache/`、`Saved/`：构建或本地缓存产物，不要手工修改。

## 构建、测试与本地开发命令
先在 PowerShell 设置 UE 路径：

```powershell
$env:UE_ROOT="C:\Program Files\Epic Games\UE_5.3"
```

- 打开编辑器：
```powershell
& "$env:UE_ROOT\Engine\Binaries\Win64\UnrealEditor.exe" "$PWD\CabbageSisters.uproject"
```
- 构建 Editor 目标：
```powershell
& "$env:UE_ROOT\Engine\Build\BatchFiles\Build.bat" CabbageSistersEditor Win64 Development -Project="$PWD\CabbageSisters.uproject" -WaitMutex
```
- 无界面执行自动化测试：
```powershell
& "$env:UE_ROOT\Engine\Binaries\Win64\UnrealEditor-Cmd.exe" "$PWD\CabbageSisters.uproject" -ExecCmds="Automation RunTests Project; Quit" -unattended -nop4 -nosplash
```

## 代码风格与命名约定
- 遵循 Unreal C++ 习惯：类型/函数使用 PascalCase，宏使用 `UPPER_SNAKE_CASE`。
- 新增模块依赖时，显式维护 `Source/CabbageSisters/CabbageSisters.Build.cs`。
- 资源命名前缀与现有资产保持一致：`BP_`（蓝图）、`WBP_`（UI）、`GM_`、`PC_`、`IA_`、`IMC_`。
- 新资源优先放到 `Content/Game/` 下对应功能目录，避免根目录堆积。

## 测试规范
- 当前仓库未见独立测试模块；新增逻辑时请补充 Unreal Automation 测试。
- 建议 C++ 测试位置：`Source/CabbageSisters/Private/Tests/`。
- 使用 `IMPLEMENT_SIMPLE_AUTOMATION_TEST` 编写，并在提 PR 前执行自动化命令。
- 蓝图或 UI 改动需在 PR 中说明 PIE 验证步骤及涉及地图/控件名。

## 提交与合并请求规范
- 当前工作区缺少 `.git` 元数据，无法从本地历史提炼既有提交规范。
- 默认采用 Conventional Commits，例如：`feat: 增加闪避输入动作`、`fix: 处理空 GameInstance`。
- PR 至少包含：变更摘要、影响路径、构建/测试证据、关联任务；视觉改动附截图或录屏。
- 禁止提交本地/编辑器产物（如 `Saved/`、`DerivedDataCache/`、`.vs/`、`.idea/`）。

## 安全与配置提示
- `Config/DefaultEngine.ini` 中存在 Android 文件服务 `SecurityToken`，请按敏感信息处理。
- 机器相关配置优先使用本地覆盖，不要直接提交个人环境设置。
