# v0.4.10

基于上游 `main` 的 fork 构建，包含启动状态开关修复。

### 修复
- 当 keybox 的 RKP 扩展只有 `map[8]`、没有顶层 `map[3]` 厂商字段时，仍解析并输出 `VB:<state>`。
- 选中的无 `map[3]` RKP keybox 会保存 `RKP_VB`，WebUI 对任意 RKP keybox 都可显示并启用启动状态控制。
- 修复“为所选应用伪装启动状态（内核）”里“每个应用的启动状态开关”置灰，以及应用页启动状态开关不显示的问题。
- 增加 `tests/rkp_vb.test.sh` 回归覆盖。
- 将模块更新检查地址改为本 fork 的 `update.json`。

### 验证
- 构建工作流：Shell tests、Zygisk 库、LKM VA helper、内核对象打包均通过。
- 实机验证：Android 16 / Redmi `22127RK46C`，`RKP_VB=orange`，总开关与每应用开关可点击，内核 `apps` 参数实时更新。

### 产物
- `rkp-mfr-auto-v0.4.10.zip`
- 基于上游 `main` + `78b0ed4`；包含所有构建产物。

说明：当前 keybox 缺少顶层 `map[3]`，厂商自动匹配会继续提示缺少制造商；本版本修复的是启动状态开关。
