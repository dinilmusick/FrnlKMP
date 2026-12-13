# FrnlKMP

Frontend Semantic UI Runtime (`Frnl`) for **Kotlin Multiplatform** (Android / JVM & iOS) in the **ULTRST Armada** ecosystem.

## Targets
- `jvm()` (Android / JVM compatible)
- `iosArm64()`, `iosSimulatorArm64()`, `iosX64()`

## Responsibilities
- Shared `ComponentState`, state-resolved events, and theme tokens
- Attack/Sustain/Release (`EnvelopeSpec`) contracts
- Runtime boundary validation via `FrnlRuntime`

## Build & Test
```bash
gradle jvmTest --no-daemon
```
