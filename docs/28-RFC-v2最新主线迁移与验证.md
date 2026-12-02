# owner RFC v2 最新主线迁移与验证

更新日期：2026-12-02

## 1. 结论

Sashiko 自动审查对应的 v1 工作修复已经迁移到 2026-12-01 获取的 Torvalds
`master` `19cc08c1a6a650f8e54c0461ff198be6448f425d`。当前主线已经包含与先前 C1
等价的无 Vector 构建修复，因此 owner 系列不再携带 prerequisite。

最新主线的三个提交是：

1. `c602c25c7` `riscv: vector: Add a guest owner invalidation hook`
2. `ce374035c` `RISC-V: KVM: Preserve guest Vector state across vCPU put/load`
3. `db7f85ab4` `KVM: riscv: selftests: Add Vector owner regression tests`

补丁 2 和补丁 3 可直接应用；补丁 1 因上游 `vector.h` 上下文变化进行了人工移植，保留
早期 ecall/RCU 修复和 preemptible kernel Vector 首次启动迁移窗口修复。最终差异通过
`git diff --check`。

## 2. 构建与静态验证

| 项目 | 结果 |
|---|---|
| V=y、PREEMPTIVE=y、KVM=m：完整 `Image` | 通过 |
| V=y：`arch/riscv/kvm/kvm.ko` | 通过 |
| V=n、KVM=m：全部 RISC-V KVM 对象和 `kvm.o` | 通过 |
| 三个 RISC-V KVM selftest 交叉编译 | 通过 |
| selftest 反汇编 | Vector load/store 与裸 SBI `ecall` 保持在直接序列中 |
| `git diff --check` | 通过 |

构建产物 SHA-256：

```text
Image                        bc1f6aaadca307482c29d9a01428c708d909383bfe48e4497cc10908688661aa
V=y kvm.ko                   27ab87754302159a2fcb5476696ed55e93a42591d1bbd5d3c5af63525a2f1347
V=n kvm.o                    07ca60ec5aaaef966df4fe5554a49a9eaaab774bfb7edbf6219483ed6a770d35
vector_owner_fault_test      71216deef30a9bcce5ce29333ee9a47967089bc79930f28f18d4258063f72a53
vector_owner_lifetime_test   901ed963b9820e1e9e040467e5a19754b933742fea402bbc649f343194ca67e2
vector_owner_onereg_test     f815df017c170c1b46d95e55a3400105b9b3dcadae9cd051e45d9a60625dbf19
```

`checkpatch.pl --strict` 的剩余输出与旧基线一致：导师要求保留的非标准 `Assisted-by`
在每封补丁产生一个 warning 和一个 invalid-email error；补丁 2 的 trace 宏沿用本文件排版
产生九个 strict check；补丁 3 有新增文件 MAINTAINERS 通用 warning。没有新增的源码类
error，但非标准 trailer 的流程冲突仍需在公开发送前明确解决。

## 3. 精简运行验证

L1 使用本轮 `Image` 启动为：

```text
Linux ospp-riscv 7.4.0-rc5-gdb7f85ab4d93 #1 SMP PREEMPT riscv64 GNU/Linux
```

仅运行针对本改动的最小矩阵，没有重复大量循环：

| 模式 | lifetime | ONE_REG | partial fault | Host RVV |
|---|---:|---:|---:|---:|
| fastpath=N | PASS | PASS，vlenb=32 | PASS，vlenb=32 | 不重复 |
| fastpath=Y | PASS | PASS，vlenb=32 | PASS，vlenb=32 | PASS，VLEN=256 |

L2 QMP 返回 `enabled=true, present=true`，L2 RVV 连续 3/3 通过。trace 结果：

```text
entries-in-buffer/entries-written: 3435/3435
full=6
csr=851
owner hit=852
```

L1 的 emerg/alert/crit/err 以及 `WARNING/BUG/Oops/Call Trace/RCU stall` 扫描为空。

## 4. 邮件候选回放

最新主线 public v2 审阅候选位于：

`patches/upstream/owner-rfc-v2-draft/`

从 base `19cc08c1a6a6` 建立临时 worktree，顺序 `git am` 本地 1/3～3/3 成功。应用后
tree 和已验证分支均为：

```text
f49898cde98f1124307a7cbdcf4a93b9404ebac9
```

候选目录没有发送脚本；本轮没有发送任何邮件。正式发送前还需吸收人工设计反馈、刷新
维护者收件人、完成最终人工/DCO 审阅，并解决非标准 `Assisted-by` 与内核邮件规范的冲突。

## 5. 本地证据

目录：`evidence/rfc-v2-latest/`

```text
l1-console.log       12d6ca37f9290026892892c0f56e2b310be2d2dcbf0603d57b89cfade5e61746
l1-dmesg.log         63f481f6acd911bcb3000bfc1e8adec2fe72968226ae146e2f0c1c3b5929f0e2
rfc-v2-latest.trace  45b2c67fdc1f45fc15bd08070a154cdacd00f02aaf4edb1407b13befcd6997e3
```
