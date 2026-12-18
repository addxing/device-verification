# Device Verification

English | [简体中文](README.zh.md)

An Agent Skill that guides AI coding tools through testing mobile app changes on a real device or emulator.

## Install

```bash
npx skills add addxing/device-verification
```

## Usage

Select the skill in your coding tool or ask for it by name:

```text
Use the device-verification skill to test the changes in this build.
```

You can also specify a regression to check:

```text
Use device-verification to check that a draft survives an app restart and that retrying after a network failure sends it only once.
```

## Verification Scope

- Confirm that the installed build matches the current clean source. Prefer a real device and use an emulator if necessary.
- Exercise the main flow, high-risk edge cases, and related features. Check that the original bug no longer occurs.
- Check for crashes, freezes, and UI issues. Test network failures, app lifecycle changes, data persistence, and analytics where relevant.

The agent reports which device or emulator it used, provides reproduction steps and logs or screenshots for failures, and lists anything it could not verify. If no device or emulator is available or the build cannot be verified, testing stops. A code review alone cannot establish that a test passed.

## Files

- [SKILL.md](SKILL.md): verification instructions and acceptance criteria in Chinese.
- `README.md` and `README.zh.md`: English and Chinese usage guides.
