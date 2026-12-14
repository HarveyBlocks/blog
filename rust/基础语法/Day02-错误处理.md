# 错误处理

## `panic!`

用于堵掉绝对不可能触发的分支

例如

```rust
loop {
    if stack.empty() {
        break;
    }
    stack.pop();
}
if !stack.empty() {
    panic!("栈不可能为空"); // 绝对不可能
}
```

常用于程序员自己排查错误

当运行到  `panic!` 时, 程序会展开(`unwinding`), 回溯并清理遇到的每一个函数栈帧后退出程序

如果不希望回溯清理, 直接终止(`abort`), 将内存清理的任务交给操作系统

使用 `abort`, 可以让二进制文件的占用更小, 因此可以在 `Cargo.toml` 里给 release 配置:

```toml
[profile.release]
panic = 'abort'
```

当然, 异常栈帧报告也会不同, `abort` 下打印的栈帧就只有一个了

## `todo!`

作用和 panic 类似, 但是语义表达的是未实现的过程



## `Result`

Rust 没有 try-catch 机制, 因此要捕获异常只能通过返回值的方式

使用枚举类型 `Result` 作为返回值

```rust
enum Result<T, E> {
    Ok(T),
    Err(E),
}
```



```rust
fn fun() -> Result<i32, String> {
    Result::Ok(1)
}
```

main 函数是特殊的, 返回值类型有限定, 只能是 `()`, 即无返回值, 或者 Result 类型

```rust
fn main() -> Result<i32, String> {
    Result::Ok(1)
}
```

### 用链式调用处理失败

```rust
let f = fun().unwrap(); // 当出现 err 时, 将 err 转换成 panic 
let f = fun().expect("Failed to open hello.txt"); // 转成 panic 并提供提示信息
```



### 失败传播

不想在本层处理异常, 就使用操作符 `?` 向上传给当前函数

当有异常时, 会提前退出

需要当前函数的返回值类型也注明是 `Result`

```rust
fn fun() -> Result<i32, String> {
    Result::Ok(1)
}
fn main() -> Result<(), String> {
    let res = fun()?;
    println!("{}", res);
    Result::Ok(())
}
```

相当于

```rust
fn main() -> Result<(), String> {
    let mut res = match fun() {
        Ok(o) => o,
        Err(e) => return Result::Err(e),
    };
    println!("{}", res);
    Result::Ok(())
}
```

## 捕获 `panic`

### `catch_unwind`

通过 `catch_unwind` 将 `panic `转化成 `Result`

```rust
// 引入 catch_unwind
use std::panic::{AssertUnwindSafe, catch_unwind};

fn fun() -> u32 {
    panic!("panic happen");
}
fn main() {
    let res = catch_unwind(AssertUnwindSafe(|| fun()));
    let ok: i64 = match res {
        Ok(ok) => ok as i64,
        Err(e) => {
            println!("Error occurred!");
            -1
        },
    };
}

```

**`UnwindSafe` 约束**：`catch_unwind` 要求闭包满足 `UnwindSafe`  trait。如果你捕获了 `&mut T` 或 `&RefCell` 等内部可变引用，编译器会报错。此时可以用 `AssertUnwindSafe(f)` 包裹闭包来跳过检查。

