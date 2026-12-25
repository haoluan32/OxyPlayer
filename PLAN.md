# OxyPlayer 迁移至 .NET 9 计划

> 生成日期：2026-12-25  
> 目标：在保持 x86、最小可运行改动的前提下，将 `OxyPlayer` 从 `.NET Framework 4.8 (WinForms)` 迁移至 `.NET 9 (net9.0-windows)`，设置系统整体改为 JSON，发行改为「框架依赖 + .NET 9 桌面运行时检测」。

---

## 1. 现状盘点

### 1.1 仓库与项目结构

| 路径 | 说明 |
| :--- | :--- |
| `OxyPlayer.sln` | 单一项目解决方案，含 Debug/Release × Any CPU/x64/x86 六种配置；绝大多数映射到 `x86`，`Release|x64` 映射到 `x64` |
| `OxyPlayer/OxyPlayer.csproj` | 旧式（非 SDK 风格）MSBuild 项目，`ToolsVersion="12.0"`、`TargetFrameworkVersion=v4.8`、`LangVersion=7.3`、`PlatformTarget=x86` |
| `OxyPlayer-net9/OxyPlayer-net9.csproj` | **新建的 .NET 9 目标项目**：SDK 风格，`net9.0-windows`、`UseWindowsForms=true`、`RootNamespace=OxyPlayer_net9`、`Nullable=enable`、`ImplicitUsings=enable`；当前仅含模板 `Form1*`，待迁入旧项目源码与资源 |
| `OxyPlayer/*.cs` | 39 个 C# 文件，其中 `Form1.cs`、`Form1Back.cs` 在 csproj 中以 `<None>` 声明，**不参与编译**（且含过时/不存在的类型引用，如 `MusicPlayer`、`OxySettings.Default.MusicFolderPath`） |
| `OxyPlayer/*.resx`（10 个） | 窗体资源与 `Properties/Resources.resx`；含 `System.Drawing.Color/Point/Icon`、`ResXFileRef` 指向 `..\Resources\*.png`；仅 `.resx` 头部注释含 `BinaryFormatter` 示例，**实际数据无 BinaryFormatter 负载** |
| `OxyPlayer/app.config`、`*.settings`、`*.Designer.cs` | 4 套 ApplicationSettings：`AppInfo`、`OxySettings`、`Palette`、`Properties.Settings`；含 .NET Framework 程序集绑定重定向与 SQL CE 连接串 |
| `OxyPlayer/LdbStu/LiteDB.Studio.exe`、`Resources/*.png`、`SupportedFormating.txt`、`Logo_L.ico`、`LICENSE`、`NOTICE`、`matugen_template.json` | 输出/打包所需内容文件 |
| `installer/oxy.iss` | Inno Setup 脚本，检查注册表 `.NET Framework 4.8 (Release >= 528040)`，从 `..\OxyPlayer\bin\Release\*` 打包 |
| `.github/workflows/build-release.yaml` | tag 触发；写版本号到 `AppInfo.settings` + `AppInfo.Designer.cs` + `app.config` + `oxy.iss`；`nuget restore` + `msbuild`；Inno Setup 打包 |
| `MigrationBackup/`、`tables.md`、`Features to Update List.md` | 历史备份与说明文档，迁移期不改 |

### 1.2 代码中的框架耦合点

| 耦合点 | 位置 | 迁移影响 |
| :--- | :--- | :--- |
| WPF `System.Windows.Media.MediaPlayer` | `MusicPlayer_MediaPlayer.cs:17`、`Form1.cs:27`（未编译） | 需 `<UseWPF>true</UseWPF>`；WinForms STA 消息循环上创建 WPF `MediaPlayer`，需在运行时验证播放与 Seek |
| `System.Windows.Forms.Integration` 引用 | `MainWindow.cs:18`、`CustomColor.cs:14`、`TreeNodeWithInfo.cs:16`、`SmoothLabel.cs:16` 等（多为无用 using） | 仅需 `UseWindowsForms`；无实际 `ElementHost` 实例化，可保留或清理 |
| WinRT SMTC / 流 | `SMTC.cs:9-12,18-19,58-75`、`MainWindow.cs:21-22,139-160`、`MusicPlayer_MediaPlayer.cs:8-10` | `SystemMediaTransportControls`、`Windows.Media.Playback.MediaPlayer`、`InMemoryRandomAccessStream`、`RandomAccessStreamReference`；需移除 `Microsoft.Windows.SDK.Contracts`，改用 SDK 内置 WinRT 投影 + `<TargetPlatformVersion>` |
| COM `Shell32` (`tlbimp`) | `OxyPlayer.csproj:265-273`，`MusicSh.cs:3,44-56,136-145` | SDK 风格下保留 `<COMReference>` + `<EmbedInteropTypes>false</EmbedInteropTypes>`（`new ShellClass()` 需要可嵌入互操作程序集外的 coclass 包装），并在 Windows/x86 下验证生成 `Interop.Shell32.dll` |
| `System.Deployment.Application` | `ldbc.cs:4`（仅 `using`，未使用） | .NET 9 不存在，直接删除 |
| `System.Web` / `System.Web.Extensions` / `System.Deployment` / `System.Transactions` / `System.Data.DataSetExtensions` / `Microsoft.CSharp` 等程序集引用 | `OxyPlayer.csproj:85-107` | SDK 风格不再手写 `<Reference>`，代码中也无对应使用，删除 |
| `System.Drawing`、`System.Windows.Forms` | 全局使用 | `UseWindowsForms=true` 自动引用（含 `System.Drawing.Common` Windows 实现） |
| `kernel32.GetTickCount` + `Application.DoEvents` 忙等 | `ldbc.cs:391-400`、`MusicSh.cs:227-236`、`Toolkit.cs:12-19` | P/Invoke 在 .NET 9 可用；仅做编译兼容，不在本次重构 |
| `app.config` 绑定重定向 / SQL CE 连接串 | `app.config:13-15,81-100`、`Properties/Settings.settings:8-15` | 全部删除；SQL CE 连接串从未被代码使用 |
| 相对路径资源 | `MusicSh.cs:170`（`SupportedFormating.txt`）、`ldbc.cs` 等 12 处（`songs.db`）、`Setting.cs:208`（`.\LdbStu\LiteDB.Studio.exe`） | SDK 风格下需显式配置 `CopyToOutputDirectory`，保证输出目录与运行目录一致 |

### 1.3 NuGet 依赖清单与安装方式（强制使用标准 CLI 指令）

> **约束**：所有 NuGet 包的安装/卸载/升级必须通过 `dotnet add package` / `dotnet remove package` 标准指令完成，**禁止手工编辑 `OxyPlayer-net9.csproj` 的 `<PackageReference>`**。
> 依据已编译代码（`Form1.cs`、`Form1Back.cs` 已排除）的命名空间引用统计：`AntdUI` 29 处、`SunnyUI` 34 处、`Ookii.Dialogs` 3 处、`LiteDB` 53 处、`TagLib` 2 处、`LrcParser` 2 处；`CSCore`/`ReaLTaiizor`/`System.Text.Json`/`Logging`/`HashCode` 均为 0 处。

**已通过标准指令安装到 `OxyPlayer-net9`（已执行并还原成功）：**

| 包 | 版本 | 可用 TFM | 代码依据 / 说明 |
| :--- | :--- | :--- | :--- |
| `AntdUI` | 2.4.1 | `net9.0-windows7.0` / `net8.0-windows7.0` / `net48` | `MainWindow.Designer.cs`、`Setting.Designer.cs`、`DesktopLyrics.Designer.cs` 使用 `AntdUI.Slider/Input/Button/Tabs/PageHeader/Spin`；原生支持 net9 |
| `SunnyUI` | 3.9.7 | `net8.0-windows7.0` / `net472` / `net40` | `MainWindow.cs`、`DesktopLyrics.Designer.cs` 使用 `Sunny.UI.UISymbolButton`；net8-windows7.0 资产可被 net9.0-windows 引用（自动带入 `SunnyUI.Common`） |
| `Ookii.Dialogs.WinForms` | 4.0.0 | `net6.0-windows7.0` / `net5.0-windows7.0` / `net462` | `Setting.cs`、`Setting.Designer.cs` 使用 `VistaFolderBrowserDialog` |
| `LiteDB` | 5.0.21 | `netstandard2.0` / `net45` | `ldbc.cs` 等 7 个文件；数据库格式与旧版一致，可直接读取现有 `songs.db` |
| `TagLibSharp` | 2.3.0 | `netstandard2.0` / `net462` | `MusicSh.cs:79`、`MainWindow.cs:19`（`TagLib.Matroska`）读取封面/歌词/元数据 |
| `Appleneko2001.LrcParser` | 1.0.4 | `netstandard2.0` | `MusicSh.cs:20,205`（`Opportunity.LrcParser`）解析 LRC 歌词 |
| `System.Resources.Extensions` | 8.0.0 | `net8.0` / `netstandard2.0` | 兼容旧 `.resx` 中 `System.Drawing.Color/Point/Icon`、`ResXFileRef` 与 `bytearray.base64` 资源反序列化 |

**明确不安装的包（无代码引用或已被框架内置）：**

| 包 | 原版本 | 原因 |
| :--- | :--- | :--- |
| `System.Text.Json` | 10.0.6 | .NET 9 已内置于 `Microsoft.NETCore.App`，JSON 设置系统直接用 `System.Text.Json`；不额外安装以避免版本漂移 |
| `Microsoft.Extensions.Logging.Abstractions` | 3.1.22 | 代码 0 处引用 |
| `Microsoft.Bcl.HashCode` | 6.0.0 | .NET 9 内置 `System.HashCode`，代码 0 处引用 |
| `CSCore` | 1.2.1.2 | 仅 `net35-client`；`MusicPlayer.cs`（`MusicPlayer_CSCore`）未被编译代码引用，避免 `NU1701` |
| `ReaLTaiizor` | 3.8.2.1 | 代码与设计器 0 处引用 |
| `Microsoft.Windows.SDK.Contracts` | 10.0.28000.1839 | 面向 .NET Framework/UWP 的 WinMD；改用 `net9.0-windows10.0.17763.0` 的 SDK 内置 C#/WinRT 投影（`Microsoft.Windows.SDK.NET.Ref` 由 SDK 自动还原，无需 `dotnet add package`） |

标准指令汇总（在 `OxyPlayer-net9` 目录执行）：

```powershell
dotnet add package AntdUI --version 2.4.1
dotnet add package SunnyUI --version 3.9.7
dotnet add package Ookii.Dialogs.WinForms --version 4.0.0
dotnet add package LiteDB --version 5.0.21
dotnet add package TagLibSharp --version 2.3.0
dotnet add package Appleneko2001.LrcParser --version 1.0.4
dotnet add package System.Resources.Extensions --version 8.0.0
```

### 1.4 环境确认

- 本机已安装 .NET SDK `9.0.321` 与 `Microsoft.WindowsDesktop.App 9.0.23`，可完成 net9.0-windows x86 构建与运行验证。

---

## 2. 已确认的实施决策

1. **目标框架**：以新建的 `OxyPlayer-net9/OxyPlayer-net9.csproj` 为迁移目标，设为 `net9.0-windows10.0.17763.0`（或 `10.0.19041.0`），`UseWindowsForms=true` + `UseWPF=true`，保留 WPF `MediaPlayer` 与 WinRT SMTC；**所有 NuGet 包仅通过 `dotnet add package` 标准指令管理，不手工改 csproj**。
2. **范围与平台**：最小可运行迁移，**保留 x86**；不做代码架构重构。
3. **设置存储**：整体迁移至 JSON，移除 `app.config`、`*.settings`、`*.Designer.cs` 中的 Settings 类与 `System.Configuration` 依赖，替换全部 `*.Default` 调用点。
4. **发行方式**：框架依赖发布（`dotnet publish -r win-x86 --self-contained false`），Inno Setup 改为检测 `.NET 9 Desktop Runtime`，GitHub Actions 改为 `dotnet` CLI。

---

## 3. 分阶段迁移计划

### 阶段 0：基线与备份

1. 创建新分支（如 `migration/net9`），确保工作区干净。
2. 记录当前 `.NET Framework 4.8` 构建产物与功能基线（播放、歌词、封面、SMTC 按钮、桌面歌词、歌曲库更新、设置保存）；保留 `songs.db` 样本用于回归。
3. 可选：保留旧 `app.config` 与 `*.settings` 的副本到临时目录，供 JSON 迁移对照默认值。

### 阶段 1：在新项目中完成配置与源码迁入

目标项目为已创建的 `OxyPlayer-net9/OxyPlayer-net9.csproj`（SDK 风格，无需重写旧 csproj；旧 `OxyPlayer/OxyPlayer.csproj` 仅作为源码与参考基线）。

1. **NuGet 包已通过标准指令安装完成**（见 1.3 节命令清单）；后续任何包变更一律使用 `dotnet add package` / `dotnet remove package` / `dotnet update`，不手工编辑 `<PackageReference>`。
2. **非 NuGet 的项目属性与项配置**：若同样禁止直接编辑 csproj，可通过以下标准手段实现，不改动 `OxyPlayer-net9.csproj` 本体：
   - 在 `OxyPlayer-net9/` 下新建 `Directory.Build.props` 定义属性：
     ```xml
     <Project>
       <PropertyGroup>
         <TargetFramework>net9.0-windows10.0.17763.0</TargetFramework>
         <UseWindowsForms>true</UseWindowsForms>
         <UseWPF>true</UseWPF>
         <PlatformTarget>x86</PlatformTarget>
         <RuntimeIdentifier>win-x86</RuntimeIdentifier>
         <SelfContained>false</SelfContained>
         <RootNamespace>OxyPlayer</RootNamespace>
         <AssemblyName>OxyPlayer</AssemblyName>
         <ApplicationIcon>Logo_L.ico</ApplicationIcon>
         <StartupObject>OxyPlayer.Program</StartupObject>
         <Nullable>disable</Nullable>
         <ImplicitUsings>disable</ImplicitUsings>
       </PropertyGroup>
     </Project>
     ```
     （说明：`RootNamespace` 设为 `OxyPlayer` 可保留 `Properties.Resources` 等命名空间与旧 `.resx` 资源名一致；`Nullable`/`ImplicitUsings` 关闭以贴合旧代码；如保留模板默认值则需在 C# 中适配命名空间。）
   - 在 `OxyPlayer-net9/` 下新建 `Directory.Build.targets` 定义 `Shell32` 的 `<COMReference>`（参数与旧 `OxyPlayer.csproj:265-273` 一致，`EmbedInteropTypes=false`）、排除模板及历史死代码 `<Compile Remove="Form1.cs;Form1.Designer.cs;Form1Back.cs" />`、以及内容文件的 `CopyToOutputDirectory`。
   - 构建时也可用 `dotnet build -p:UseWPF=true -p:PlatformTarget=x86 -p:TargetFramework=net9.0-windows10.0.17763.0` 传入属性，但为便于 VS/CI 持久化建议使用 `Directory.Build.props/targets`。
3. **迁入源码与资源**：将旧 `OxyPlayer/` 下的 `.cs`、`.resx`、`.settings` 之外的业务源码（`Program.cs`、`MainWindow.cs`、`MusicPlayer_MediaPlayer.cs`、`SMTC.cs`、`MusicSh.cs`、`ldbc.cs`、`Setting.cs`、`DesktopLyrics.cs` 等 37 个参与编译的 `.cs`）、`Properties/`、`Resources/`、`LdbStu/`、`Logo_L.ico`、`SupportedFormating.txt`、`LICENSE`、`NOTICE`、`matugen_template.json` 复制/移动到 `OxyPlayer-net9/`；删除模板 `Form1.cs`、`Form1.Designer.cs`、`Form1.resx`；确保旧 `Form1.cs`、`Form1Back.cs` 不被编入。
4. **资源与内容文件**：SDK 自动包含 `.resx` 为 `EmbeddedResource`；对 `Logo_L.ico`、`LICENSE`、`NOTICE`、`SupportedFormating.txt`、`matugen_template.json`、`LdbStu\LiteDB.Studio.exe`、`Resources\*.png` 设置 `CopyToOutputDirectory=PreserveNewest/Always`（后者供 `Properties/Resources.resx` 的 `ResXFileRef` 在编译期解析）。
5. **入口与高 DPI**：新模板 `Program.cs:13` 已有 `ApplicationConfiguration.Initialize()`，迁入旧 `Program.cs` 时保留该调用（替代旧的 `EnableVisualStyles()`/`SetCompatibleTextRenderingDefault(false)`）；高 DPI 行为与旧版对比，必要时设 `Application.SetHighDpiMode(HighDpiMode.SystemAware)` 保持布局一致。
6. **解决方案同步**：将 `OxyPlayer.sln` 中的项目指向 `OxyPlayer-net9\OxyPlayer-net9.csproj`（可通过 `dotnet sln OxyPlayer.sln add OxyPlayer-net9\OxyPlayer-net9.csproj` 与 `dotnet sln remove OxyPlayer\OxyPlayer.csproj` 标准指令完成），保留 x86 配置；确保 `dotnet build OxyPlayer.sln -c Release -r win-x86 --self-contained false` 可用。

**阶段验收**：`dotnet build OxyPlayer-net9\OxyPlayer-net9.csproj -c Debug -r win-x86 --self-contained false` 通过；处理编译错误并逐项记录。

> **实测注意**：本机默认使用 SDK `10.0.300`（同时装有 `9.0.321`）。仅传 `-p:Platform=x86` 而不指定 `-r win-x86` 会报 `MSB3030: 找不到 obj\x86\Debug\net9.0-windows\apphost.exe`（apphost 默认按 win-x64 生成）；必须指定 `-r win-x86 --self-contained false`（或在 `Directory.Build.props` 中设置 `<RuntimeIdentifier>win-x86</RuntimeIdentifier>`）。若要固定 9.0 SDK，可在仓库根目录添加 `global.json` 指定 `9.0.321`。

### 阶段 2：框架 API / WinRT / COM 适配

1. 删除 `ldbc.cs:4` 的 `using System.Deployment.Application;`；清理 `MusicSh.cs`、`MainWindow.cs`、`MusicPlayer_MediaPlayer.cs` 中无效 `using`（`System.Web`、`Windows.Services.Maps`、`Windows.Media.AppBroadcasting` 等）。
2. WinRT 投影编译验证：
   - `<TargetPlatformVersion>10.0.17763.0</TargetPlatformVersion>` 触发 SDK 自动引入 `Microsoft.Windows.SDK.NET.Ref`，`Windows.Media.SystemMediaTransportControls` / `Windows.Media.Playback.MediaPlayer` / `Windows.Storage.Streams.InMemoryRandomAccessStream` / `RandomAccessStreamReference` 由 C#/WinRT 提供。
   - `SMTC.cs:72` 的 `accessStream.AsStreamForWrite()` 在新投影下可能需要 `using System.Runtime.InteropServices.WindowsRuntime;`；若扩展方法缺失，改为 `accessStream.AsStream()` 或通过 `DataWriter` 写入字节数组。
   - 检查 `SMTC.cs:62` 的 `new Bitmap(musicinfo.Cover, new Size(512, 512))` 在 WinRT 流复制时的 `accessStream.Seek(0)` / 长度同步（旧代码依赖 `memory.CopyTo(accessStream.AsStreamForWrite())` 后直接 `CreateFromStream`，如缩略图不显示需显式 `await accessStream.FlushAsync()` 或重置 `Position`）。
3. WPF `MediaPlayer` 在 WinForms 宿主的线程验证：
   - `Program.cs` 的 `[STAThread]` + `Application.Run` 提供 STA 消息泵，但 `System.Windows.Media.MediaPlayer` 依赖 WPF `Dispatcher`；编译后必须实测 `Play/Pause/Open/Position` 与音量设置（`MainWindow.cs`、`MusicPlayer_MediaPlayer.cs`）。
   - 若出现跨线程/无 Dispatcher 异常，最小修复是在 `MusicPlayer_MediaPlayer` 构造时确保当前线程 `Dispatcher.CurrentDispatcher` 已初始化，或按需引入 `ElementHost` 承载 WPF 内容。
4. `Shell32` COM 回归：
   - 确认 tlbimp 在 x86 下成功生成互操作类型，`MusicSh.GetSongInfo` / `GetMusicInfo` 的 `GetDetailsOf(item, 13/14/21/27)` 列编号行为与 .NET Framework 一致（列编号与系统区域设置相关，本次不改动逻辑，仅做数据对照）。
   - `Ldbc.UpdateSongsTableAsync` 中 STA 线程执行 COM 调用的逻辑保持不变。
5. 清理旧 `app.config` 的运行时绑定依赖：确认移除后无 `FileNotFoundException`（特别是 `System.Text.Json`、`System.Memory`、`System.Runtime.WindowsRuntime`）。

**阶段验收**：能启动主窗口并完成「扫描音乐文件夹 → 播放 → 暂停/切歌 → SMTC 控件响应 → 桌面歌词显示」全链路。

### 阶段 3：设置系统整体迁移到 JSON

> 当前实际被编译代码使用的设置类仅 3 个文件、共 56 处调用：
> - `DesktopLyrics.cs`（8 处 `OxySettings.Default`）
> - `MainWindow.cs`（16 处 `OxySettings.Default` + `AppInfo.Default`）
> - `Setting.cs`（32 处 `OxySettings.Default` + `AppInfo.Default`）
>
> `Form1.cs`、`Form1Back.cs` 中的调用因文件不参与编译可忽略；`Palette` 与 `Properties.Settings` 在已编译代码中无使用，可仅保留默认值定义或直接删除。

1. 新增 `OxyPlayer/AppSettings.cs`（或 `Settings/AppSettings.cs`）：
   - `public sealed class AppSettings` 静态单例 `Settings.Current`，包含属性分组：
     - `AppInfoSettings`：`VersionFull`、`Version`、`VersionPrefix`、`IsTesing`（默认 `1.22.26.08.30` / `1.22` / `Oxygen` / `false`，与 `app.config:101-116` 一致）
     - `OxyPlayerSettings`：对照 `OxySettings.settings` 与 `OxySettings.Designer.cs` 逐项迁移：`FileCount`、`DesktopLyricsFont`、`DesktopLyricsColor`、`Opacity`、`ShownDesklopLyrics`、`LockDesktopLyrics`、`DesktopLyricsLocation`、`ShowStartup`、`ExitWhenFormClosing`、`Volume`、`RandomPlay`、`MainWindowLyricsColor`、`MainWindowsLyricsFont`、`PreviousSongAddress`（string，替代 `OxyPlayer.Song`）、`UpdateOnStartup`、`ListSortKind`
     - `PaletteSettings`（可选）：`ActivedColor`、`ControlerBackgroudColor`、`PlaylistBackgroudColor`
   - 序列化方案：`System.Text.Json`，`WriteIndented = true`；对 `System.Drawing.Font`、`System.Drawing.Color`、`System.Drawing.Point` 编写自定义 `JsonConverter`（推荐存储为字符串：Font 用 `TypeDescriptor.GetConverter(typeof(Font)).ConvertToInvariantString/ConvertFromInvariantString`，Color 用 `Color.ToArgb()`/命名色，Point 用 `"x, y"`），避免框架类型直接序列化失败。
   - 读写策略：存储路径 `%APPDATA%\OxyPlayer\settings.json`（用户设置与版本信息分离更清晰；若希望随程序携带可改为 `AppContext.BaseDirectory/settings.json`，但需安装包目录写权限）。加载时：文件不存在→使用默认值；JSON 损坏→备份为 `.bak` 后回退默认值；保存时采用写临时文件 + `File.Move(..., overwrite: true)` 保证原子性。
   - `Save()` 方法：`Settings.Current.Save()`，替代原 `OxySettings.Default.Save()`。
2. 一次性替换 3 个编译文件的调用点：
   - `OxySettings.Default.X` → `Settings.Current.Oxy.X`（保持属性名以支持 `Setting.cs` 中字体/颜色 Dialog 的赋值）
   - `OxySettings.Default.Save()` → `Settings.Current.Save()`
   - `AppInfo.Default.X` → `Settings.Current.AppInfo.X`
   - `MainWindow.cs:107-108,132`：`PreviousSong` 由 `Song` 对象改为 `PreviousSongAddress` 字符串：读取时用 `File.Exists(address)` 判断并从 `Ldbc` 按地址查回 `Song`（或从 `MusicSh.GetSongInfo(address)` 重建），写入时存 `song.Address`。这同时消除了原 `.settings` 对自定义类型 `OxyPlayer.Song` 依赖 `BinaryFormatter` 的致命问题（.NET 9 已全面禁用 BinaryFormatter）。
   - `MainWindow.cs:132-133`、`Setting.cs:84-85,98-99,112-117,128-129,138-139` 等处赋值后调用 `Save()`。
3. 删除文件：
   - `OxyPlayer/app.config`
   - `OxyPlayer/AppInfo.settings`、`AppInfo.Designer.cs`
   - `OxyPlayer/OxySettings.settings`、`OxySettings.Designer.cs`、`OxySettings.cs`（若仅为占位）
   - `OxyPlayer/Palette.settings`、`Palette.Designer.cs`
   - `OxyPlayer/Properties/Settings.settings`、`Properties/Settings.Designer.cs`、`Properties/Settings.cs`
   - 保留 `Properties/Resources.resx` 与 `Properties/Resources.Designer.cs`、`Properties/AssemblyInfo.cs`。
4. （可选，增强体验）旧 `user.config` 一次性导入：首次启动若 `settings.json` 不存在，尝试从 `%LOCALAPPDATA%\OxyPlayer_*\user.config` 读取简单类型键值并写入 JSON，失败则忽略。非必需，视是否需要保留老用户设置决定。

**阶段验收**：`grep -r "\.Default" OxyPlayer-net9 --include=*.cs` 无编译文件命中；首次启动生成 `settings.json`，改字体/颜色/音量/随机播放/排序后重启保持；无 `BinaryFormatter`/`ConfigurationErrorsException` 异常。

### 阶段 4：版本信息、CI 与安装包

1. 版本号单一来源：由于移除 `AppInfo.settings` / `AppInfo.Designer.cs` / `app.config`，`.github/workflows/build-release.yaml` 中「更新版本」步骤（第 90-168 行）改为：
   - 更新 `installer/oxy.iss` 的 `#define MyAppVersion`；
   - 更新 `OxyPlayer-net9/version.json`（仅含 `VersionFull`/`Version`/`VersionPrefix`/`IsTesing`，由 `Settings.Current.AppInfo` 读取内嵌默认值或作为发布期覆盖文件），或直接使用 MSBuild `<Version>` + `<AssemblyMetadata>` 并在代码中从程序集读取。推荐 `version.json` 随程序输出，CI 只改这一处 + `oxy.iss`。
2. CI 构建步骤替换：
   - 删除 `NuGet/setup-nuget@v2` 与 `nuget restore`；
   - 使用 `actions/setup-dotnet@v4` 安装 `9.0.x`（`dotnet --version` 验证）；
   - `microsoft/setup-msbuild@v2` 可保留或移除；
   - 构建/发布命令：
     ```powershell
      dotnet publish OxyPlayer-net9\OxyPlayer-net9.csproj -c Release -p:Platform=x86 -r win-x86 --self-contained false -o publish
     ```
     保留 `CONFIGURATION`/`PLATFORM` 环境变量，并将 `PLATFORM: x86` 与 `-r win-x86` 绑定。
3. `installer/oxy.iss` 改造：
   - `[Code]` 中 `IsDotNet48OrNewer` 替换为 `.NET 9 Desktop Runtime` 检测：调用 `dotnet --list-runtimes`（或读取 `dotnet --info`）判断是否含 `Microsoft.WindowsDesktop.App 9.`；也可检查注册表 `HKLM\SOFTWARE\dotnet\Setup\InstalledVersions\x86\sharedfx\Microsoft.WindowsDesktop.App` 的版本 `>= 9.0.0`。提示文案与下载链接改为 `https://dotnet.microsoft.com/download/dotnet/9.0/runtime`；保留「强制安装」兜底分支。
   - `[Files]` 源目录由 `..\OxyPlayer\bin\Release\*` 改为 `..\publish\*`（与 CI `-o publish` 一致），打包全部框架依赖输出（`OxyPlayer.exe`、`OxyPlayer.dll`、`OxyPlayer.runtimeconfig.json`、`AntdUI.dll`、`SunnyUI.dll`、`LiteDB.dll`、`Interop.Shell32.dll`、`Resources\*`、`LdbStu\*`、`SupportedFormating.txt`、`LICENSE`、`NOTICE`、`version.json` 等）。
   - 确认 `.runtimeconfig.json` 中 `framework.name = Microsoft.WindowsDesktop.App`、`version = 9.0.0`，与运行时检测一致。
4. 更新 `README.md`：运行依赖从 `.NET Framework 4.8` 改为 `.NET 9 Desktop Runtime (x86)`，构建命令从 `dotnet restore + msbuild` 改为 `dotnet build/publish`，环境依赖表同步；`tables.md` 移除已删除包并更新 .NET 版本行（如需要）。
5. 保留 `.github/workflows/build-release.yaml` 的 tag 版本规则与 GitHub Release 上传逻辑不变。

**阶段验收**：本地 `dotnet publish` 产物能在仅安装 .NET 9 Desktop Runtime（无 .NET Framework 4.8）的 x86 环境下启动；Inno Setup 编译通过；运行时检测在缺失/存在 .NET 9 时提示正确。

### 阶段 5：功能回归、清理与文档

1. 功能回归清单（最小可运行标准）：
   - [ ] 首次启动自动创建 `songs.db`、扫描默认音乐目录，歌曲列表/标题/歌手/专辑/时长正确（Shell32 + TagLibSharp）
   - [ ] 播放、暂停、上下曲、进度条拖动、音量、随机播放
   - [ ] 歌词解析与滚动显示（`Appleneko2001.LrcParser`）、封面显示、空歌词不崩溃
   - [ ] 桌面歌词显示/锁定/位置/字体/颜色设置持久化
   - [ ] SMTC 媒体信息/封面缩略图更新、系统媒体按钮 Play/Pause/Next/Previous 响应
   - [ ] 设置窗口：字体/颜色/透明度/启动项/排序修改并重启后生效
   - [ ] `SupportedFormating.txt`、`LICENSE`、`NOTICE`、`LiteDB.Studio.exe` 均存在于输出目录
   - [ ] 关闭 `Shell32` 相关后台刷新线程（STA）无死锁/异常
2. 清理：删除 `MigrationBackup` 之外的临时文件、`OxyPlayer.csproj.user`、无用 using；更新 `README.md` 中「项目正在向 .NET 9 迁移」提示（迁移完成后移除）。
3. 记录编译警告清单（如 `NU1701`、`SYSLIB`、`CS8618`），仅处理影响运行的项，其余登记为后续技术债。

---

## 4. 关键风险与应对

| 风险 | 说明 | 应对 |
| :--- | :--- | :--- |
| WinRT SMTC 投影差异 | `Microsoft.Windows.SDK.Contracts` 的 WinMD 与 .NET 9 C#/WinRT 投影不同，`AsStreamForWrite` 等扩展方法签名/命名空间可能变化 | 阶段 2 优先编译 `SMTC.cs`，按编译错误补齐命名空间或改用 `DataWriter`；实测缩略图与按钮事件 |
| WPF `MediaPlayer` 需要 Dispatcher | WinForms 宿主无 WPF `Application`，可能出现播放无回调/异常 | 保留 `UseWPF=true`；实测播放与 `Position` 更新；必要时初始化 `Dispatcher.CurrentDispatcher` |
| `Shell32` COM 生成失败 | SDK 风格 + x86 + tlbimp 需 Windows SDK 工具链 | 保持 `<EmbedInteropTypes>false</EmbedInteropTypes>`；CI 使用 `windows-latest`；如需替代可用 `dynamic` 调 `Shell.Application` 或 CsWin32 |
| `PreviousSong` 二进制序列化 | 自定义 `Song` 类型在旧 `.settings` 中依赖 BinaryFormatter，.NET 9 不可用 | JSON 设置改用 `PreviousSongAddress` 字符串，从 `Ldbc`/`MusicSh` 重建对象 |
| 设置迁移导致用户数据丢失 | 旧用户设置位于 `user.config` | 提供默认值回退；可选加入旧 `user.config` 一次性导入 |
| x86 + 高 DPI 布局变化 | `ApplicationConfiguration.Initialize()` 会启用 PerMonitorV2 DPI，旧 WinForms 设计器布局可能错位 | 若布局异常改用 `HighDpiMode.SystemAware` 或 `DpiAware`，与旧版对比 |
| CI 版本号三处同步被破坏 | 旧 workflow 依赖 `.settings`/`.Designer.cs`/`app.config` 三处写入 | 与 JSON 设置迁移同批修改 workflow，避免发布版本错误 |

---

## 5. 执行命令速查

```powershell
# 安装/管理 NuGet 包（标准指令，禁止手工改 csproj）
dotnet add package <PackageId> --version <Version>
dotnet remove package <PackageId>

# 恢复与构建（x86）
dotnet restore OxyPlayer-net9\OxyPlayer-net9.csproj
dotnet build OxyPlayer-net9\OxyPlayer-net9.csproj -c Debug -r win-x86 --self-contained false

# 框架依赖发布（供 Inno Setup 打包）
dotnet publish OxyPlayer-net9\OxyPlayer-net9.csproj -c Release -p:Platform=x86 -r win-x86 --self-contained false -o publish

# 运行（输出目录）
.\publish\OxyPlayer.exe

# 检查可执行文件 framework 依赖
Get-Content .\publish\OxyPlayer.runtimeconfig.json
```

---

## 6. 仍需确认的小问题

1. **JSON 设置文件位置**：默认计划为 `%APPDATA%\OxyPlayer\settings.json`；是否希望放在程序目录（便于绿色便携/随安装包卸载清除）？
2. **旧用户设置迁移**：是否需要首次启动时从 .NET Framework 的 `user.config` 导入旧设置？（默认不做，仅用默认值。）
3. **`version.json` vs 程序集元数据**：CI 版本号是写入随程序发布的 `version.json`（默认），还是写入 csproj `<Version>`/`<AssemblyFileVersion>` 并从程序集读取？
4. **是否删除历史死代码**：`Form1.cs`、`Form1Back.cs`、`MusicPlayer.cs`（CSCore）计划先在 csproj 中排除/移除包引用，是否在本轮直接删除文件？
