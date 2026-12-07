# RFC v2 补丁交付说明

更新日期：2026-12-07

## 给导师看的内容

这里的“一版补丁”指基于同一 Linux 内核基线生成的一组邮件补丁，不是整个 GitHub 仓库：

1. [`v2-0000-cover-letter.patch`](../patches/upstream/owner-rfc-v2-draft/v2-0000-cover-letter.patch)：0/3 封面，解释问题、设计、验证、优化对比和版本变化；
2. [`v2-0001-*.patch`](../patches/upstream/owner-rfc-v2-draft/v2-0001-riscv-vector-Add-a-guest-owner-invalidation-hook.patch)：通用 RISC-V Vector owner 失效接口；
3. [`v2-0002-*.patch`](../patches/upstream/owner-rfc-v2-draft/v2-0002-RISC-V-KVM-Preserve-guest-Vector-state-across-vCP.patch)：KVM owner 跟踪与 CSR-only restore 优化；
4. [`v2-0003-*.patch`](../patches/upstream/owner-rfc-v2-draft/v2-0003-KVM-riscv-selftests-Add-Vector-owner-regression-t.patch)：三个定向 KVM selftest。

## 封面中的优化对比

受控 A/B 使用相同 RVV 正确性负载：

| 指标 | 快路径关闭 | 快路径开启 |
|---|---:|---:|
| RVV 正确性 | 30/30 PASS | 30/30 PASS |
| full restore | 2194 | 6 |
| CSR-only restore | 0 | 1948 |

完整寄存器恢复事件减少 99.7265%。VLEN=256 时，1948 次 CSR-only 事件对应
1.90234375 MiB 的 `v0-v31` 架构状态不必重复装入。

这些是嵌套 QEMU/KVM 环境中的事件计数和架构工作量代理，不是缓存或 DRAM 流量，也不代表
程序运行时间提高 99.7265%。绝对延迟和端到端性能仍需在真实 RISC-V Vector 硬件上测量。

## 当前状态

- 基线：Torvalds `master` `19cc08c1a6a650f8e54c0461ff198be6448f425d`；
- 三个提交：`c602c25c7`、`ce374035c`、`db7f85ab4`；
- V=y/V=n 构建、三个 selftest、fastpath N/Y、Host/L2 RVV、trace、dmesg 检查已完成；
- 本目录是审阅候选；尚未再次发送到 Linux 邮件列表。
