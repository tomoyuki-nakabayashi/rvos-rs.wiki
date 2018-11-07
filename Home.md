Welcome to the rvos-rs wiki!

# お役立ち情報

## riscv-rust

実機動作するRust

[riscv-rust](https://github.com/riscv-rust)

## global_asm

https://github.com/riscv-rust/picosoc-example/blob/master/src/main.rs

```rust
// Make sure there is an abort when linking
#[cfg(target_arch = "riscv32")]
global_asm!(r#"
call Reset
.globl abort
abort:
  jal zero, abort
"#);
```