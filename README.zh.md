# Device Verification

一个用于移动端代码变更验收的 AI 技能，指导代理在真机或模拟器上执行冒烟、自测、回归和上线前验收，并基于实际运行结果记录证据。

## 安装

```bash
npx skills add addxing/device-verification
```

### DeepSeek Harness

本仓库遵循 DeepSeek Harness（DSH）Skill 格式。将仓库克隆到 skills 目录后即可自动发现：

```bash
# 用户级安装（所有项目可用）
git clone https://github.com/addxing/device-verification ~/.dsh/skills/device-verification

# 项目级安装（仅当前项目可用）
git clone https://github.com/addxing/device-verification .dsh/skills/device-verification
```

DSH 会在克隆后热加载 skills 目录，新会话即可使用该技能。

## 用法

通过工具的 skill 机制选择本技能，或直接按名称提出请求：

```text
使用 device-verification skill，在已连接的真机或模拟器上验收这次移动端改动。
```

## 能力范围

本技能指导代理：

- 确认安装包来自最新的干净源码
- 优先使用真机，无真机时使用模拟器
- 覆盖改动主流程和高风险边界场景
- 检查稳定性、UI 状态、网络行为、生命周期、持久化和埋点
- 记录设备环境、复现路径、日志、截图以及未验证项

## 文件

- [SKILL.md](SKILL.md) - 完整的设备验证流程和验收标准
