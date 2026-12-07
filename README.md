# Linux/KVM RISC-V Vector Context Scheduling Optimization

OSPP project materials for optimizing RISC-V Vector context scheduling in Linux/KVM.

本仓库保存项目的设计文档、开发阶段补丁、测试脚本和精选验证证据。owner 优化 RFC v0
已经投稿至 Linux RISC-V/KVM 邮件列表并进入评审，尚未合入 Linux 主线。

## Delivery snapshot (reviewer index refreshed 2026-12-07)

- owner 优化 RFC v0 已公开发送；Sashiko 自动审查指出的 RCU、preemptible kernel Vector
  和 selftest 可靠性问题已逐项修复，Anup Patel 已请求更多人工审阅；
- 修订版已迁移到 Torvalds master `19cc08c1a6a6`，完成 V=y/V=n 构建、fastpath N/Y
  selftest、Host/L2 RVV、trace 和 dmesg 验证；下一封公开邮件应编号为 RFC v2，但当前尚未发送；
- 单独投稿的 `CONFIG_RISCV_ISA_V=n` 构建修复与上游提交
  [`2ddd9c19780f`](https://git.kernel.org/torvalds/c/2ddd9c19780f) 等价。上游合入的是
  Zhanpeng Zhang 的实现，不应表述为本项目补丁被合入；未来 rebase 时直接使用上游版本；
- 当前交付范围、七项产出索引、验证边界和仓库审计结果见
  [`docs/27-社区反馈与导师交付状态.md`](docs/27-社区反馈与导师交付状态.md)；最新主线迁移与
  验证记录见 [`docs/28-RFC-v2最新主线迁移与验证.md`](docs/28-RFC-v2最新主线迁移与验证.md)。

## Patch review entry point

给导师或评审人查看时，优先使用以下入口；它们共同组成一版补丁系列，而不是整个 GitHub
仓库都作为补丁提交：

1. [RFC v2 封面邮件（0/3，含优化对比数据）](patches/upstream/owner-rfc-v2-draft/v2-0000-cover-letter.patch)
2. [补丁 1/3：通用 Vector owner 失效接口](patches/upstream/owner-rfc-v2-draft/v2-0001-riscv-vector-Add-a-guest-owner-invalidation-hook.patch)
3. [补丁 2/3：KVM owner 与 CSR-only restore](patches/upstream/owner-rfc-v2-draft/v2-0002-RISC-V-KVM-Preserve-guest-Vector-state-across-vCP.patch)
4. [补丁 3/3：KVM 回归测试](patches/upstream/owner-rfc-v2-draft/v2-0003-KVM-riscv-selftests-Add-Vector-owner-regression-t.patch)
5. [给导师的补丁交付说明](docs/29-RFC-v2补丁交付说明.md)

## Project goal

The prototype tracks per-hart Guest Vector residency and, under conservative safety conditions, avoids
reloading `v0-v31` when the same vCPU returns to the same hart. Vector CSRs are still restored, and every
uncertain or invalidated state falls back to the existing full-restore path.

关键限制：当前数据说明的是完整 Vector restore **事件数量**下降，不代表真实硬件性能同比
提升。真实性能结论仍需要 RISC-V 物理硬件。

## Performance proxy result

在现有 QEMU TCG + 嵌套 KVM 环境中，我们只报告机制和工作量代理，不报告耗时加速比：

| 指标 | 快路径关闭 | 快路径开启 |
|---|---:|---:|
| RVV 正确性 | 30/30 PASS | 30/30 PASS |
| full restore | 2194 | 6 |
| CSR-only restore | 0 | 1948 |

完整恢复事件减少 **99.7265%**。在 VLEN=256 下，开启组的 1948 次 CSR-only 直接对应
1.90234375 MiB 无需重新装入的 `v0..v31` 架构状态。该值不是缓存/DRAM 流量，也不是程序
加速百分比。完整口径、计算和限制见
[`docs/26-现有环境性能代理量化.md`](docs/26-现有环境性能代理量化.md)。

## Repository layout

```text
docs/                 调研、调用链、设计、安全论证、执行计划和最终状态
patches/development/  开发阶段补丁快照；不是正式上游投稿系列
patches/upstream/     当前上游邮件候选；发送前仍需人工复核
tests/lab/            构建、启动和定向回归脚本
tests/kvm-selftests/  KVM/RISC-V Vector owner 自测候选
evidence/final/       精选最终 selftest 日志和 trace
evidence/performance-proxy/  A/B 与 RFC 冒烟原始证据压缩包及复核说明
evidence/rfc-v2-latest/  最新主线启动日志、dmesg 与嵌套 KVM trace
```

建议从以下文档开始阅读：

1. `docs/27-社区反馈与导师交付状态.md`
2. `docs/03-RISC-V-Vector与KVM上下文调研报告.md`
3. `docs/28-RFC-v2最新主线迁移与验证.md`
4. `docs/04-RISC-V-Vector调用链与时序图.md`
5. `docs/13-M1C-默认关闭快路径原型与AB结果.md`
6. `docs/16-ABI隔离与安全不变量论证.md`
7. `docs/19-Linux7.3最终验证状态.md`
8. `docs/26-现有环境性能代理量化.md`

## Upstream status

Linux kernel submission uses emailed patches rather than a GitHub Pull Request. RFC v0 was posted on
2026-10-27 as a 0/3--3/3 thread after per-commit builds, final functional validation and a `git am`
round trip. Public archives:

- [linux-riscv thread](https://lists.infradead.org/pipermail/linux-riscv/2026-October/102208.html)
- [kvm-riscv thread](https://lists.infradead.org/pipermail/kvm-riscv/2026-October/013170.html)

The intended author identity is:

```text
Xiaochun Yu <yxcnew@outlook.com>
```

The public RFC received automated review, and Anup Patel requested additional human review. A revised
RFC v2 candidate is prepared and validated locally, but has not been sent. The same RFC v0 must not be
resent; the next public revision should incorporate any further human design feedback first.

## Baseline and validation

Latest revised candidate baseline:

```text
Torvalds master
19cc08c1a6a6
```

The revised series passed a V=y full Image and KVM module build, a V=n all-KVM-object build,
fast-path Y/N directed KVM tests, Host RVV, nested KVM/RVV smoke and final severe-kernel-log checks.
The original RFC v0 had separate full V=y/V=n Image/modules validation on `21a7f44fd076`; earlier Linux
7.3 validation also covered upstream `get-reg-list` and relevant RISC-V Vector kselftests. See
`docs/28-RFC-v2最新主线迁移与验证.md`, `docs/19-Linux7.3最终验证状态.md` and
`docs/26-现有环境性能代理量化.md` for scope and limitations.

## Notice

- `patches/development/` records the implementation history and must not be sent upstream as-is.
- `patches/upstream/owner-rfc-v2-draft/` is a review candidate, not proof that RFC v2 has been sent.
- Generated build trees, VM images, credentials, private keys, temporary worktrees and large repetitive
  traces are intentionally excluded.
- This repository is an engineering archive and portfolio aid; the Linux mailing-list discussion remains
  the authoritative upstream review record once submission begins.
