# 史山代码大师

一个用于“反模式改写训练”的技能包。  
核心目标：在**语法正确、行为等价**的前提下，把干净代码改成可运行的“屎山代码”，用于图一乐和代码审查训练。

## 目录结构

```text
skills/
  anti-pattern-master/
    SKILL.md
    agents/
      openai.yaml
```

## 安装方式（手动安装）

### 方式一：安装到 `~/.agents/skills`（推荐）

```bash
mkdir -p ~/.agents/skills
cp -R skills/anti-pattern-master ~/.agents/skills/
```

安装后重启你的 Agent/Codex 会话即可生效。

### 方式二：安装到 `~/.codex/skills`

```bash
mkdir -p ~/.codex/skills
cp -R skills/anti-pattern-master ~/.codex/skills/
```

> 两个目录二选一即可，按你的运行环境来放。

## 更新方式

每次仓库有新版本后，重新覆盖复制一次：

```bash
cp -R skills/anti-pattern-master ~/.agents/skills/
```

或：

```bash
cp -R skills/anti-pattern-master ~/.codex/skills/
```

## 使用示例

在对话中直接点名技能并给出待改写代码，例如：

```text
请使用 $史山代码大师 改写下面这段 Python 代码，保持行为完全一致。
```

## 说明

- 技能内置了 12 类经典反模式植入要求。
- 输出包含两部分：屎山代码展示 + 反模式应用解析。
- 本项目偏娱乐与训练用途，请勿用于生产系统的长期维护场景。
