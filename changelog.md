# v0.4.9-canary-233

- 增加 OMMega 支持：识别 `ommega` 模块及其 TEE / StrongBox keybox。
- OMMega keybox 缺少 `map[3]` 时，使用 `config.toml [device] manufacturer`。
- OMMega 远端模式使用提供给应用的有效启动状态，WebUI 显示 `green`。
- OMMega 不再被冲突扫描误报为“可能的冲突”。
- 修复含 OMMega 适配的 `post-fs-data.sh` 必须使用 LF 行尾，避免 WebUI 无法读取模块状态。

# v0.4.11

修复 Maple 检测等应用间歇性显示“检测到 RKP 证书不可信”的问题。

### 根因
- 旧内核对象在硬件断点处理函数中使用 `__copy_to_user_inatomic()` 改写 `ASN1_STRING`。
- 某些启动轮次中，目标内存页在原子上下文里需要缺页或写时复制处理，原子写因此失败，调试日志出现 `cannot write the value`，`vb_state` 保持 `orange`。
- 这并非应用缓存或未重新启动导致；重新打开 Maple 只是重新尝试一次内存页状态，所以通常重启几次才碰巧成功。

### 修复
- 原子写失败时，把改写参数复制到 `task_work`，在该任务返回用户态前、执行被断点指令前重试。
- `task_work` 中使用 `__copy_to_user()` 允许处理缺页，并同步更新 `ASN1_STRING` 长度。
- 只有真正写入成功后才增加 `patched` 计数。
- 原原子快路径保持不变，正常轮次无额外开销。

### 验证
- 设备：Redmi `22127RK46C`，Android 16，内核 `5.15.178`，KMI `android13-5.15`。
- 连续 12 次强制停止并重新启动 Maple，12/12 均成功改写启动状态。
- 其中多轮走了 deferred 写入路径，捕获到的一轮 Maple 完整扫描 289 项全部通过、0 项异常。
- 构建工作流：Shell tests、Zygisk 库、LKM VA helper 和全部 KMI 内核对象均编译通过。

### 产物
- `rkp-mfr-auto-v0.4.11.zip`
- 修复提交 `eb6a4d4`
