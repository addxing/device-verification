# Device Verification

[![skills.sh](https://skills.sh/b/addxing/device-verification)](https://skills.sh/addxing/device-verification)

An agent skill for verifying mobile app changes on a real device or emulator. It guides agents through clean-build checks, core-flow testing, regression coverage, stability checks, UI and interaction validation, network and lifecycle scenarios, analytics verification, and evidence-based reporting.

## Install

```bash
npx skills add addxing/device-verification
```

### DeepSeek Harness

This repo follows the DeepSeek Harness (DSH) Skill format. Clone it into a skills directory and it will be auto-discovered:

```bash
# User-level install (available in all projects)
git clone https://github.com/addxing/device-verification ~/.dsh/skills/device-verification

# Project-level install (current project only)
git clone https://github.com/addxing/device-verification .dsh/skills/device-verification
```

DSH hot-reloads the skills directory after cloning; the skill becomes available in new sessions.

Or install it as an official bundle plugin in one line (requires pnpm; restart the web app afterwards):

```bash
dsh plugin --profile web add "github:addxing/device-verification#main"
```

## Usage

Select this skill using your tool’s skill mechanism, or ask for it by name:

```text
Use the device-verification skill to verify this mobile app change on a connected device or emulator.
```

## What It Does

This skill guides an agent to:

- verify that the installed build comes from the latest clean source
- prefer a real device and fall back to an emulator when necessary
- exercise the changed feature and high-risk edge cases
- check stability, UI states, network behavior, lifecycle transitions, persistence, and analytics
- record the test environment, reproduction steps, logs, screenshots, and unverified items

## Files

- [SKILL.md](SKILL.md) - the full device verification workflow and acceptance criteria
