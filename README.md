<p align="center">
  <picture>
    <source media="(prefers-color-scheme: light)" srcset="./assets/banner-light.svg" />
    <img src="./assets/banner.svg" width="100%" alt="MsXiaoTian · Unity &amp; C# Game Developer — Small ideas. Playable worlds." />
  </picture>
</p>

<h1 align="center">Hi, I'm 萌神小天 👋</h1>

<p align="center">
  <strong>专注游戏客户端开发与底层架构 —— Unity / C# / DOTS (ECS) / Lua 5.4</strong>
</p>

<p align="center">
  🎓 郑州轻工业大学 &nbsp; · &nbsp; 🎮 Game Client Developer &nbsp; · &nbsp; ⚙️ ECS / Game AI / Engine Tooling
</p>

<p align="center">
  <a href="https://msxiaotian.top"><img src="./assets/blog.svg" alt="访问我的技术博客 msxiaotian.top" /></a>
  <a href="https://github.com/MsXiaoTian-Gamer?tab=repositories"><img src="./assets/code.svg" alt="查看我的 GitHub 仓库" /></a>
  <a href="https://msxiaotian.itch.io/tiny-pet-sand-wars"><img src="./assets/play.svg" alt="在 itch.io 试玩我的游戏" /></a>
  <a href="https://www.taptap.cn/user/683054906/works"><img src="./assets/taptap.svg" alt="查看我的 TapTap 作品" /></a>
  <a href="mailto:MsXiaoTian@icloud.com"><img src="./assets/contact.svg" alt="发送邮件联系我" /></a>
</p>

<p align="center">
  <a href="#projects">⚙️ 核心工程</a> &nbsp; / &nbsp;
  <a href="#games">🎮 游戏作品</a> &nbsp; / &nbsp;
  <a href="#about">👾 技术档案</a> &nbsp; / &nbsp;
  <a href="#toolkit">🛠️ 技术栈</a> &nbsp; / &nbsp;
  <a href="#connect">🌱 找到我</a>
</p>

<a name="projects"></a>

## ⚙️ 01 / 核心工程与开源

围绕 **ECS 高性能架构**、**游戏 AI（行为树 / 寻路）** 与 **客户端工具链** 持续打磨开源项目与技术实践：

| 项目 | 技术栈 | 核心亮点 |
| :--- | :--- | :--- |
| [**urhox-ecs-framework**](https://github.com/MsXiaoTian-Gamer/urhox-ecs-framework) | `Lua 5.4` `UrhoX` `ECS` `Agent Skill` | 面向 UrhoX 与 TapTap Maker 的零依赖高性能 ECS 框架及 AI Agent Skill：64-bit 分代 Entity ID、SoA + SparseSet 双存储模式、零 GC 空间哈希碰撞 |
| [**UnityAiTreaBuild**](https://github.com/MsXiaoTian-Gamer/UnityAiTreaBuild) | `Unity` `C#` `Behavior Tree` `UPM` | 轻量、无外部依赖的 Unity 行为树 AI 插件（`com.trea.behaviortree`）：完整节点生命周期、`Abort` 中断、Blackboard 黑板，支持 Inspector `[SerializeReference]` 与 ScriptableObject 双模式搭建 |
| [**ECS_Project**](https://github.com/MsXiaoTian-Gamer/ECS_Project) | `Unity 6` `Entities 6.4` `DOTS` `URP` | Unity 6 DOTS/ECS 工程实践：覆盖 Authoring / Baker 数据烘焙、Job System 并行处理、EntityCommandBuffer 安全结构变更与 Sub Scene 管线 |
| [**PathFinding Visualizer**](https://github.com/MsXiaoTian-Gamer/PathFinding-A-Unity-Grid-Pathfinding-Algorithm-Visualizer) | `Unity 6` `C#` `URP` `Algorithms` | Unity 网格寻路与迷宫生成算法实时可视化 Demo：支持运行时逐帧推进观察搜索扩散过程，直观对比路径与性能表现 |
| [**PHOSPHOR.SYS 技术博客**](https://msxiaotian.top) | `TypeScript` `CRT Terminal` | 复古 CRT 终端风格个人技术博客（[源码](https://github.com/MsXiaoTian-Gamer/mengshenxiaotian)），持续记录 Unity 客户端开发、底层架构设计与面试笔试复盘 |

<a name="games"></a>

## 🎮 02 / 游戏作品

<a href="https://msxiaotian.itch.io/tiny-pet-sand-wars">
  <picture>
    <source media="(prefers-color-scheme: light)" srcset="./assets/game-card-light.svg" />
    <img src="./assets/game-card.svg" width="100%" alt="Tiny Pet Sand Wars · Unity / C# · 点击前往 itch.io（装饰性作品封面，非游戏截图）" />
  </picture>
</a>

> 一只小宠物，一片沙盒世界，一场趣味对战冒险。

使用 **Unity + C#** 打造，把关于游戏的小想法，一点点变成真实的互动体验。

[**🎮 试玩 Tiny Pet Sand Wars →**](https://msxiaotian.itch.io/tiny-pet-sand-wars) &nbsp; · &nbsp; [**🕹️ 浏览我的 TapTap 作品 →**](https://www.taptap.cn/user/683054906/works)

<a name="about"></a>

## 👾 03 / 技术档案

```csharp
public sealed class MsXiaoTian
{
    public string Name   => "萌神小天";
    public string School => "郑州轻工业大学";
    public string Role   => "Game Client Developer";

    public string[] Focus => new[]
    {
        "Unity 6 / C# / DOTS (ECS)",
        "Game AI (Behavior Tree / Pathfinding)",
        "UrhoX / Lua 5.4 High-Performance ECS",
        "Engine Tooling & AI Agent Skills"
    };

    public string Blog   => "https://msxiaotian.top";
    public string Motto  => "Write clean architecture. Build playable worlds.";
}
```

<a name="toolkit"></a>

## 🛠️ 04 / 技术栈

**引擎与底层架构** <sub> / ENGINE &amp; ARCHITECTURE</sub>

<p>
  <img src="./assets/unity.svg" alt="Unity" />
  <img src="./assets/dots.svg" alt="Unity DOTS" />
  <img src="./assets/csharp.svg" alt="C#" />
  <img src="./assets/dotnet.svg" alt=".NET" />
  <img src="./assets/lua.svg" alt="Lua 5.4" />
  <img src="./assets/urhox.svg" alt="UrhoX" />
</p>

**工具链与工程协作** <sub> / TOOLCHAIN &amp; WORKFLOW</sub>

<p>
  <img src="./assets/visual-studio.svg" alt="Visual Studio" />
  <img src="./assets/typescript.svg" alt="TypeScript" />
  <img src="./assets/blender.svg" alt="Blender" />
  <img src="./assets/git.svg" alt="Git" />
  <img src="./assets/github.svg" alt="GitHub" />
</p>

<a name="connect"></a>

## 🌱 05 / 找到我

除了代码仓库，我也在技术博客与游戏平台持续分享工程笔记与可玩作品。

| 平台 | 传送门 |
| :--- | :--- |
| 🖥️ **技术博客** | [msxiaotian.top（PHOSPHOR.SYS）→](https://msxiaotian.top) |
| 📦 **GitHub** | [浏览开源项目与代码 →](https://github.com/MsXiaoTian-Gamer?tab=repositories) |
| 🎮 **itch.io** | [试玩我的独立游戏 →](https://msxiaotian.itch.io) |
| 🕹️ **TapTap** | [探索我的 TapTap 作品 →](https://www.taptap.cn/user/683054906/works) |
| ✉️ **Email** | [MsXiaoTian@icloud.com](mailto:MsXiaoTian@icloud.com) |

---

<p align="center">
  <strong>Write clean architecture. Build playable worlds.</strong><br />
  <sub>感谢来访，欢迎交流 Unity 客户端开发、ECS 架构与游戏 AI。 ✨</sub>
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: light)" srcset="./assets/footer-light.svg" />
    <img src="./assets/footer.svg" width="100%" alt="Thanks for playing. See you in the next world." />
  </picture>
</p>
