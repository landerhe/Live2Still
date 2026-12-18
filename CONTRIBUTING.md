# Contributing to Live2Still

Thank you for contributing to **Live2Still**!

## Getting Started

1. Fork and clone the repository:
   ```bash
   git clone https://github.com/landerhe/Live2Still.git
   cd Live2Still
   ```
2. Open `Live2Still.xcodeproj` in Xcode (select your own Signing Team locally if building on a physical device; do not commit personal `DEVELOPMENT_TEAM` IDs or `xcuserdata/`).

## Running Tests & QA

Before opening a pull request, run the unit test suite (`Live2StillTests`):

```bash
xcodebuild test \
  -project Live2Still.xcodeproj \
  -scheme Live2Still \
  -destination 'platform=iOS Simulator,name=iPhone 17'
```

For UI, PhotoKit conversion, memory, and accessibility changes, also review the manual verification checklist:

```bash
bash scripts/qa-verification.sh
```

## Pull Request Guidelines

- Preserve the **100% on-device / zero external network** guarantee — do not add third-party analytics, ads, or network SDKs.
- Keep `PhotoKit` conversion safety invariants intact: never delete an original Live Photo before verifying the converted still asset and journal state.
- Add unit tests in `Live2StillTests/` for any new store, queue, or journal recovery behavior.
