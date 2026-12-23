# v0.4.9-canary-233

- 增加 OMMega 支持：识别 `ommega` 模块及其 TEE / StrongBox keybox。
- OMMega keybox 缺少 `map[3]` 时，使用 `config.toml [device] manufacturer`。
- OMMega 远端模式使用提供给应用的有效启动状态，WebUI 显示 `green`。
- OMMega 不再被冲突扫描误报为“可能的冲突”。
- 修复含 OMMega 适配的 `post-fs-data.sh` 必须使用 LF 行尾，避免 WebUI 无法读取模块状态。
