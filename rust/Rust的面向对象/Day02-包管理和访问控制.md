# 包管理和访问控制

## package 和 Crate

*crate*  是一个二进制项或者库 

 *create root* 是一个源文件, Rust 编译器以它为起点, 构成 *crate* 模块根

*package* 是提供一系列功能的一个或多个 crate

一个 *package* 会包含有一个 `Cargo.toml` 文件, 阐述如何取构建这些 `crate`



用 `cargo` 创建新项目的时候,  `cargo new <package_name>`, 发现 `Cargo.toml` 里没有提到 *src/main.rs*, 因为 `Cargo` 遵循 *src/main.rs* 就是一个与 *package* 同名的二进制 *crate* 的 *crate root*

- 如果 *package* 目录中包含 *src/main.rs*, 就是一个与 *package* 同名的二进制 crate 的 crate root
- 如果 *package* 目录中包含 *src/lib.rs*, 就是一个与 *package* 同名的库 crate 的 crate root
- 如果一个 *package* 同时包含 *src/main.rs* 和 *src/lib.rs* , 则它有两个 crate: 一个库和一个二进制项, 且名字都与 *package* 相同
- 通过将文件放在 *src/bin* 目录下, 一个 *package* 可以拥有多个二进制 crate, 每个 *src/bin* 下的文件都会被编译成一个独立的二进制 crate



上层 crate 依赖下层 crate, 即使两个crate中存在同名的声明, 编译器依然可以区分这两个标识符的正确含义

- 在下层 crate 提供了一个fn/trait/struct标识符, 依旧可以在深层 crate 中定义一个同名标识符(即使不同fn/trait/struct)
- 因为一个 crate 的功能是在自身的作用域进行命名的，编译器不会混淆这个标识的指向。

可以使用 **路径 *paths*** 表达式来区分两个fn/trait/struct



## mod

```rust
mod <mod_identifier>{
    <top_statement>
}
```

top_statement 包含 mod 定义

## paths

使用路径用于引用模块中的项

- **绝对路径**（*absolute path*）从 crate 根部开始，以(第三方) crate 名或者字面量 `crate` 开头。
- **相对路径**（*relative path*）从当前模块开始，以 `self`、`super` 或当前模块的标识符开头。

```rust
pub mod mod1 {
    pub mod mod2 {
        pub mod mod3 {
            pub mod mod4 {
                pub fn func() {
                    println!("inner func");
                }
            }
        }

        pub fn func() {
            crate::mod1::mod2::mod3::mod4::func(); // 绝对路径
            
            mod3::mod4::func(); // 相对路径
            
            self::mod3::mod4::func(); // 相对路径
            super::mod2::mod3::mod4::func(); // 相对路径
            super::super::mod1::mod2::mod3::mod4::func(); // 相对路径
            
            self::super::mod2::mod3::mod4::func(); // 相对路径
        }
    }
}
```

这里姑且在每个mod/fn上标注了mod, 以便于不必过多思考访问控制的问题



## pub

模块内部的访问内容, 默认是私有的

外界可以访问同级的, 能访问外界的, 但是被mod隔绝的, 就无法访问

```rust
mod mod1 {
    mod mod2_0 {
        mod mod3 {
            fn func() {}
        }
        fn func() {
            crate::mod1::func(); // 可以访问上级
            crate::mod1::mod2_0::func(); // 可以访问同级
            // crate::mod1::mod2_1::func(); // 不可以访问被mod2_1隔开的
            // crate::mod1::mod2_0::mod3::func(); // 不可以访问被mod3隔开的
        }
    }
    mod mod2_1 {
        fn func() {}
    }
    fn func() {
        crate::mod1::func(); // 可以访问同级
        // crate::mod1::mod2_0::func(); // 不能访问被mod2_0隔开的
    }
}
```

在mod上加pub, 其内部的成员, 依旧默认全部私有, 必须在具体成员上指定pub, 才能访问

```rust
mod mod1 {
    mod mod2 {
        fn func() {}
        pub fn pub_func() {}
        mod mod3 {
            pub fn pub_func() {}
        }
    }
    mod mod2_{
        mod mod3 {
            fn pub_func() {
                // 能通过上级访问到目标
                crate::mod1::mod2::pub_func(); // 能被访问到
            }
        }
    }
    fn func() {
        // crate::mod1::mod2::func(); // 不能被访问到
        crate::mod1::mod2::pub_func(); // 能被访问到
        // crate::mod1::mod2::mod3::pub_func(); // mod3不能被访问到, 因此此方法也不能被访问到
    }
}
```

- 外部模块可以访问到的, 内部模块一定能访问到
- 同在同一个 scope 的模块和成员可以直接访问到, 即使没有pub
- 

判断方法是, 使用 `crate::{same_path}::{different_path1}` 调用位于 `crate::{same_path}::{different_path2}` 的元素, 必须保证 `{different_path2}`  上的每一级都是开放的

例如上例中, 调

- 用的`fuc` 位于 `crate::mod1::func` , 需要调用路径 `crate::mod1::mod2::pub_func`
- `crate::mod1::func` 可以直接访问到同级的 `crate::mod1::mod2` , 因此有`mod2`的访问权限
- `mod2`内成员没有开放 `pub`, 例如`crate::mod1::mod2::func` , 则无法访问到此成员
- `mod2`内成员开放了 `pub`, 例如`crate::mod1::mod2::pub_func` , 则可以访问到此成员
- `mod2`内成员没有开放了 `pub`, 例如`crate::mod1::mod2::mod3` , 则可以访问到此成员, 因此, 即使 `mod3` 内的成员 `crate::mod1::mod2::mod3::pub_func` 开放了 `pub`, 也没办法在 `crate::mod1::func` 访问到

### 设置 pub 的 enum 和 struct

设置了 pub 的 enum, 所有成员都会是 pub

```rust
mod enums {
    pub enum PubEnum {}
}
```

设置了 pub 的 struct, 每个字段可以单独设置 pub, 默认私有

```rust
mod structs {
    pub struct PubStruct {
        pub pub_field: i32,
        private_field: i32,
    }
}
```

### pub in path 语法

精确控制 pub 的访问控制范围

- `pub(crate)`：在整个当前 crate 内可见。
- `pub(super)`：仅在父模块中可见（等价于 `pub(in super)`）。
- `pub(self)`：仅在当前模块中可见（等价于 `pub(in self)`，与不加 `pub` 效果相同）。
- `pub(in path)`：在指定的**祖先模块**路径中可见。

in path 语法更严格, 能把门面模式禁止掉

```rust
mod A {
    pub use B::X as x; // 异常, 由于B::X是私有的, 因此不能pub出去
    mod B {
        pub(in crate::A) fn X() {}
    }
    pub fn func() {
        x(); // 可以调用
    }
}
fn main() {
    A::x(); // 禁止通过门面来访问
    A::B::x(); // 直接访问, 禁止
}

```



## use

在一个 scope 内使用 use, 可以**避免前缀**

也就是说, use 不是引入某个 mod, 不是让当前mod使用 use 的 mod 的访问权限, 单纯只是简写了路径而已

```rust
use crate::mod1::mod2::mod3;

mod mod1 {
    use crate::mod1::mod2::mod3::func3;
    pub mod mod2 {
        pub mod mod3 {
            pub fn func3() {}
        }
    }

    fn func1() {
        crate::mod1::mod2::mod3::func3();
        mod2::mod3::func3();
        mod3::func3(); // cannot find mod3
    }
}
fn main() {
    crate::mod1::mod2::mod3::func3();
    mod3::func3();
}

```

- use 是不会被内部 mod 继承的. 只在此 mod 里生效
- use 不仅可以 use mod, 还可以 use 到 fn/struct/trait/enum/enum的成员 等
- use 即使到了内部, 例如语句 `use crate::mod1::mod2::mod3::func3;` , 也没办法让该`mod`识别到`mod3`, 即中间的路径不生效

可以使用 `as` 取别名

```rust
use crate::mod1::mod2::mod3::func3 as mod3_func;

mod mod1 {
    pub mod mod2 {
        pub mod mod3 {
            pub fn func3() {}
        }
    }
}
fn func3() {
    mod3_func();
}
```

use 也可以使用 pub 修饰, 来开放给外界

```rust
mod mod1 {
    pub use crate::mod1::mod2::mod3::func as func; // 这里能访问到 func
    mod mod2 {
        pub mod mod3 {
            pub fn func() {}
        }
    }
}
fn main() {
    crate::mod1::mod2::mod3::func; // cannot find mod2 
    crate::mod1::func; // 能访问到, 这称为"门面模式"
}

```

### 使用外部包

在`Cargo.toml` 加上

```toml
[dependencies]
rand = "0.10.5"
```

对于第三方依赖, 可以使用上面所说路径的"绝对路径"中的"以crate名作为开始", 例如

```rust
let rng = rand::rng();
let rng = crate::rand::rng(); // 错误, 找不到 rand, 因为这句话的意思是本 crate 下的 rand mod
```

- 这个路径是绝对路径 , 是从第三方 `crate` 的 `rand` 开始的
- 对于本 `crate` , 是不支持使用 `crate` 名字作为开始的.

创建随机数:

```rust
use rand::RngExt; // random_range 是 trait RngExt 的成员

fn main() {
    let secret_number = rand::rng().random_range(1..101);
}

```

标准库（`std`）对于开发的包来说也是外部 crate。因为标准库随 Rust 语言一同分发，无需修改 *Cargo.toml* 来引入 `std`，不过需要通过 `use` 将标准库中定义的项引入项目包的作用域中来引用它们。例如:

```rust
use std::collections::HashMap;
```

### 嵌套路径

在 use 上使用嵌套路径, 是多个 use 语句的简单写法

```rust
use std::{cmp::Ordering, io};
```

等价于

```rust
use std::cmp::Ordering;
use std::io;
```

使用 `self` 关键字, 表示本模块

```rust
use std::io::{self, Write};
```

等价于

```rust
use std::io;
use std::io::Write;
```

### glob 运算符

将 mod 下所有的内容 (仅一级) 全部引入

```rust
use crate::mod1::mod2::*;

mod mod1 {
    pub mod mod2 {
        pub mod mod3 {
            pub fn func3() {}
        }
    }
}

fn func() {
    mod3::func3(); // 能成功
    func3(); // 无法访问, 因此 * 是不递归的
}

```

## 模块与文件系统

在 Rust 中引入多文件, 需要在 main.rs/lib.rs 中引入这个文件, 例如下面文件结构: 

```
src\
  - main.rs
  - example.rs
```

那么就一定需要在 `main.rs` 里用 `mod <file_name>;` 来引入这个文件:

```rust
//! src/main.rs
mod example;

fn main() {
    example::func();
}
```

```rust
//! src/example.rs

pub fn func() {
    println!("invoke");
}
```

如果要引入文件夹, 就 **必须** 要有一个入口文件, 有两种写法

1. 目录同级别的一个同名文件 `<dir_name>.rs`

   ```
   src\
     - main.rs
     - example.rs
     - example\
     	- util.rs
   ```

   那么就一定需要在 `main.rs` 里用 `mod <file_name>;` 来引入这个文件:

   ```rust
   //! src/main.rs
   mod example;
   
   fn main() {
       example::util::func();
   }
   ```

   ```rust
   //! src/example.rs
   
   pub mod util; // 需要在example里引入example目录下的util文件
   // 为了让 main 也能访问到, 因此加上 pub
   // 如果 main 不能访问, 也必须引入 `mod util`, 否则此文件不会被编译
   ```

   ```rust
   //! src/example/util.rs
   
   pub fn func() {
       println!("invoke");
   }
   ```

2. 目录下一个 `mod.rs`  文件

   ```
   src\
     - main.rs
     - example\
     	- mod.rs
     	- util.rs
   ```

   那么就一定需要在 `main.rs` 里用 `mod <file_name>;` 来引入这个文件:

   ```rust
   //! src/main.rs
   mod example;
   
   fn main() {
       example::util::func();
   }
   ```

   ```rust
   //! src/example/mod.rs
   
   pub mod util;
   ```

   ```rust
   //! src/example/util.rs
   
   pub fn func() {
       println!("invoke");
   }
   ```

   

## std

一般情况下, 编译器会自动引入 std 下的模块, 因此许多东西不需要加前缀, 例如 Option 和Result, 可以直接使用其内部成员. 例如:

```rust
if ... {
    Ok(...)
} else {
    Err(...)
}
```

