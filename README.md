# iro

个人开发仓库 —— 用于记录仓库规范、项目收藏与技术笔记。

## 目录约定

本机开发根目录统一为 `C:\dev\`：

```
C:\dev\
  ├── .ssh\            # SSH 配置（密钥、config、known_hosts）
  ├── iro\             # 当前仓库：笔记、收藏清单、自写代码
  ├── projects\        # 从 GitHub clone 的第三方项目（各自独立 .git）
  └── JavaProjects\    # Java 项目
```

> 第三方项目请 clone 到 `C:\dev\projects\`，**不要**直接提交进本仓库。

## 项目收藏

### 商城 / 电商类

| 项目 | 技术栈 | 说明 | 状态 |
|---|---|---|---|
| [macrozheng/mall](https://github.com/macrozheng/mall) | SpringBoot + MyBatis + Vue | 国内最火的商城练手项目，文档齐全 | 待跑 |
| [linlinjava/litemall](https://github.com/linlinjava/litemall) | SpringBoot + Vue + 小程序 | 轻量全端（后台+前台+小程序） | 待跑 |
| [newbee-ltd/newbee-mall](https://github.com/newbee-ltd/newbee-mall) | SpringBoot + Thymeleaf | 单体结构简单，适合第一次跑通 | 待跑 |
| [gz-yami/mall4j](https://github.com/gz-yami/mall4j) | SpringBoot + Vue | 多商户，业务复杂 | 待跑 |

### 其他

| 项目 | 技术栈 | 说明 | 状态 |
|---|---|---|---|
| - | - | - | - |

## 笔记

| 文档 | 内容 |
|---|---|
| [notes/git-commands.md](notes/git-commands.md) | Git / GitHub 常用指令速查 |
| [notes/github-ssh-setup.md](notes/github-ssh-setup.md) | 本机 GitHub SSH 配置说明与排错 |

## 环境

- OS: Windows
- Git: 2.56.1
- GitHub: [@zve-lave](https://github.com/zve-lave)
