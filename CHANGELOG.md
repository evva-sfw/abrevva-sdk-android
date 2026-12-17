## [6.0.0](https://evva.ghe.com/SFW/abrevva-sdk-android/compare/5.0.1...6.0.0) - 2026-12-16

### BREAKING CHANGE
- Fix in the underlying status codes of `DisengageStatusType`. The statuses `AUTHORIZED_PERMANENT_ENGAGE` and `AUTHORIZED_PERMANENT_DISENGAGE` are not **flipped**. Please expect to get either now in the opposite order.

### 🚀 Continuous Integration

- Fixed sudo permissions in maven publish script ([#8](https://evva.ghe.com/SFW/abrevva-sdk-android/pull/8))
## [5.0.1](https://evva.ghe.com/SFW/abrevva-sdk-android/compare/5.0.0...5.0.1) - 2026-12-09

### 🚀 Continuous Integration

- Removed github package creation from publish sequence ([#6](https://evva.ghe.com/SFW/abrevva-sdk-android/pull/6))
- Moved deploy to maven to first position in publish sequence ([#7](https://evva.ghe.com/SFW/abrevva-sdk-android/pull/7))
## [5.0.0](https://evva.ghe.com/SFW/abrevva-sdk-android/compare/4.2.0...5.0.0) - 2026-12-07

### 🚀 Continuous Integration

- Build release and sign jar file workflows ([#1](https://evva.ghe.com/SFW/abrevva-sdk-android/pull/1))
- Rectified reference to action sign reference sha ([#2](https://evva.ghe.com/SFW/abrevva-sdk-android/pull/2))
- Rectify nexus URL in publish SDK step ([#3](https://evva.ghe.com/SFW/abrevva-sdk-android/pull/3))
- Replaced github deployment PAT with token ([#4](https://evva.ghe.com/SFW/abrevva-sdk-android/pull/4))
- Removed declaration of permissions from token request ([#5](https://evva.ghe.com/SFW/abrevva-sdk-android/pull/5))
## [4.2.0](https://evva.ghe.com/SFW/abrevva-sdk-android/releases/tag/4.2.0) - 2026-12-03
