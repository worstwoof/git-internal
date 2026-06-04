# 实验报告：Pack Decode 统计工具函数

## 一、我选择的实验题目

这次作业我选择的是 **实验 3：Pack Decode 流程理解与改进** 里面的 **题目 3：新增 Pack Decode 统计工具函数**。

代码仓库地址：

```text
https://github.com/worstwoof/git-internal/tree/experiment3-pack-decode-stats
```

我选择这个题目的原因是，它需要先理解 pack decode 的主流程，然后在不破坏原有解码逻辑的前提下加一个小工具函数。这个范围比较清楚，也比较适合通过测试来证明功能是否正确。

## 二、我修改了哪些文件和函数

我主要修改了下面这些文件。

### 1. `src/internal/pack/decode.rs`

这是本次实验最主要的修改文件。

我新增了一个统计结构体：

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

这个结构体用来保存 pack 文件里的对象统计结果。其中：

- `total` 表示 pack 里的对象总数；
- `commits` 表示 commit 对象数量；
- `trees` 表示 tree 对象数量；
- `blobs` 表示 blob 对象数量；
- `tags` 表示 tag 对象数量；
- `deltas` 表示 delta 类型对象数量。

我还给 `PackStats` 增加了一个内部使用的 `record` 方法，用来根据解析出来的 `ObjectType` 更新对应计数。

然后我新增了工具函数：

```rust
pub fn stats_from_file(path: impl AsRef<Path>) -> Result<PackStats, GitError>
```

这个函数接收一个 pack 文件路径，返回这个 pack 文件中的对象类型分布。如果文件不存在或者不是合法 pack 文件，就返回 `GitError`。

另外，我把原来的 `Pack::decode` 主体逻辑抽成了一个内部函数：

```rust
fn decode_inner<F, C, S>(...)
```

原来的 `Pack::decode` 仍然保留，并且对外行为不变。它现在只是调用 `decode_inner`，但不传统计回调。新增的 `stats_from_file` 也是调用同一个 `decode_inner`，只是额外传入一个对象类型统计回调。

### 2. `tests/decode-index-pack.rs`

我在这个测试文件里新增了 3 个测试：

```rust
pack_stats_counts_existing_pack_file
pack_stats_counts_larger_existing_pack_file
pack_stats_returns_error_for_invalid_pack_file
```

前两个测试使用了项目已有的真实 pack 文件：

```text
tests/data/packs/small-sha1.pack
tests/data/packs/ref-delta-sha1.pack
```

第三个测试用临时文件构造了一个非法 pack 文件，用来检查错误路径能不能正常返回错误。

### 3. `src/internal/pack/pack_index.rs`

这里我只改了一处新版 clippy 提示，把：

```rust
entries.sort_by(|a, b| a.hash.cmp(&b.hash));
```

改成了：

```rust
entries.sort_by_key(|entry| entry.hash);
```

这个修改不影响功能，只是为了让 `cargo clippy -- -D warnings` 能通过。

### 4. `src/protocol/pack.rs`

这里也是为了处理新版 clippy 提示。我把一个 `match` 分支里的嵌套 `if` 改成了带 guard 的 match 分支。这个修改同样不改变原有逻辑，只是让代码符合 clippy 的检查要求。

## 三、为什么这样修改

题目要求里特别提到：“尽量复用已有 `Pack::decode` 逻辑”，并且“不复制一份完整 Decode 主流程”。

所以我没有重新写 pack header 解析、对象解压、delta 处理、pack trailer hash 校验这些逻辑。如果重新写一套，代码量会变大，也容易和原来的 decode 行为不一致。

我采用的做法是：

1. 保留原来的 `Pack::decode` 对外接口和默认行为；
2. 把原来的 decode 主体抽成内部函数 `decode_inner`；
3. 给 `decode_inner` 增加一个可选的对象类型回调；
4. 普通 decode 不传这个回调，所以行为不变；
5. 新增的 `stats_from_file` 传入统计回调，在每个 pack object 被解析出来时记录类型。

这样做的好处是比较直接：

- 正常解码仍然走原来的流程；
- 统计工具函数也复用原来的流程；
- 不需要复制 zlib 解压、delta 重建、缓存和 waitlist 相关代码；
- 如果原来的 decode 以后修复 bug，统计函数也能一起受益。

我在统计时记录的是 pack object 被解析出来时的类型。对于普通对象，会统计到 commit、tree、blob、tag；对于 delta 类型，也会归入 `deltas` 字段。这样返回值和题目给的 `PackStats` 示例结构保持一致。

## 四、我是如何验证修改正确的

我主要从三个方面验证：

第一，正常 pack 文件能被统计出来。

我用 `tests/data/packs/small-sha1.pack` 做了测试。这个文件统计结果是：

```text
total = 19
commits = 2
trees = 2
blobs = 15
tags = 0
deltas = 0
```

测试里还检查了：

```text
total == commits + trees + blobs + tags + deltas
```

这样可以避免漏统计或者重复统计。

第二，我又用另一个真实 pack 文件 `tests/data/packs/ref-delta-sha1.pack` 做了测试。这个文件统计结果是：

```text
total = 44
commits = 2
trees = 2
blobs = 40
tags = 0
deltas = 0
```

这样可以证明函数不是只对一个小 fixture 有效。

第三，我写了错误路径测试。测试里创建了一个临时文件，里面写入 `not a pack`，然后调用：

```rust
Pack::stats_from_file(file.path())
```

预期结果是返回错误，而不是 panic 或者错误地返回统计结果。

## 五、我运行了哪些测试，结果如何

我运行了下面这些命令：

```powershell
$env:RUSTUP_HOME='F:\Environment\Rust\.rustup'
$env:CARGO_HOME='F:\Environment\Rust\.cargo'
$env:LIBCLANG_PATH='F:\Environment\LLVM\bin'

cargo fmt --check
cargo clippy -- -D warnings
cargo test
```

其中 `LIBCLANG_PATH` 是因为 Windows 下编译 `zstd-sys` 时会用到 `bindgen`，需要找到 `libclang.dll`。

最终结果：

- `cargo fmt --check` 通过；
- `cargo clippy -- -D warnings` 通过；
- `cargo test` 通过。

`cargo test` 的结果是：

```text
213 个单元测试通过
7 个集成测试通过
1 个 doctest 通过
```

也就是说，我新增的 pack stats 测试通过了，原来已有的 decode、encode、index、protocol 等测试也没有被破坏。

## 六、简单性能分析

这个工具函数目前复用了完整的 `Pack::decode` 流程，所以它不是只读 pack header 的轻量统计，而是会完整走一遍 decode，包括对象解压、delta 处理和 trailer hash 校验。

这样做的优点是结果比较可靠，可以复用原有的合法性检查和解码流程；缺点是统计大 pack 文件时，开销基本接近一次正常 decode。

我认为对于这道题来说，这个取舍是合理的。题目更强调理解 Decode 流程并复用现有逻辑，而不是要求做一个最快的 pack header 扫描器。如果后续要继续优化，可以再单独做一个只扫描 pack object header 的轻量版本，不过那样就需要更多重复解析逻辑，也更容易和现有 decode 行为不一致。

## 七、总结

这次实验我完成了一个 `Pack::stats_from_file` 工具函数，可以根据 pack 文件路径统计对象总数和类型分布。实现时我没有使用外部 Git 库，也没有复制完整 Decode 流程，而是在原有 `Pack::decode` 基础上抽出内部函数并增加统计回调。

测试方面，我使用了项目已有的真实 pack 文件验证正常路径，也构造了非法 pack 文件验证错误路径。最后 `fmt`、`clippy` 和全量测试都通过，说明这次修改符合题目要求，也没有破坏项目已有功能。
