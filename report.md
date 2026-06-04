# 实验报告：Pack Decode 统计工具函数

## 选择的实验题目

本次选择实验 3：Pack Decode 流程理解与改进，题目 3：新增 Pack Decode 统计工具函数。

代码仓库地址：https://github.com/worstwoof/git-internal

## 修改内容

主要修改文件：

- `src/internal/pack/decode.rs`
- `tests/decode-index-pack.rs`

为通过工程规范检查，额外修复了两个新版 clippy 提示：

- `src/internal/pack/pack_index.rs`
- `src/protocol/pack.rs`

新增结构体：

```rust
pub struct PackStats {
    pub total: usize,
    pub commits: usize,
    pub trees: usize,
    pub blobs: usize,
    pub tags: usize,
    pub deltas: usize,
}
```

新增函数：

```rust
pub fn stats_from_file(path: impl AsRef<Path>) -> Result<PackStats, GitError>
```

该函数接收一个 pack 文件路径，返回 pack 文件中的对象数量和对象类型分布。

## 实现思路

原有 `Pack::decode` 已经负责完成 pack header 校验、对象解压、delta 重建、pack trailer hash 校验、缓存清理等完整流程。因此本次没有复制一份 Decode 主流程，而是把原来的 decode 实现抽成内部函数 `decode_inner`。

公开的 `Pack::decode` 仍然保持原有行为不变，只是调用 `decode_inner` 且不传统计回调。

新增的 `Pack::stats_from_file` 复用同一个 `decode_inner`，并传入一个对象类型统计回调，在每个 pack object 被解析出来后记录其原始类型。这样既满足“尽量复用已有 Pack::decode 逻辑”的要求，也避免维护两套 Decode 流程。

## 测试说明

新增测试位于 `tests/decode-index-pack.rs`：

- `pack_stats_counts_existing_pack_file`
  - 使用 `tests/data/packs/small-sha1.pack`
  - 验证正常 pack 文件的对象总数和 commit/tree/blob/tag/delta 分布

- `pack_stats_counts_larger_existing_pack_file`
  - 使用 `tests/data/packs/ref-delta-sha1.pack`
  - 验证另一个真实 pack 文件的统计结果

- `pack_stats_returns_error_for_invalid_pack_file`
  - 构造非法 pack 文件
  - 验证错误路径能正常返回错误

## 验证结果

在 Windows 环境下运行测试时，`zstd-sys` 依赖 `bindgen`，需要设置：

```powershell
$env:LIBCLANG_PATH='F:\Environment\LLVM\bin'
```

已运行以下命令：

```powershell
cargo fmt --check
cargo clippy -- -D warnings
cargo test
```

验证结果：

- `cargo fmt --check` 通过
- `cargo clippy -- -D warnings` 通过
- `cargo test` 通过
  - 213 个单元测试通过
  - 7 个集成测试通过
  - 1 个 doctest 通过

## 总结

本次实现新增了一个小型 Pack Decode 统计工具函数，可以直接根据 pack 文件路径统计对象类型分布。实现过程中复用了原有 Decode 主流程，没有引入外部 Git 库，也没有复制完整解码逻辑，符合题目要求。
