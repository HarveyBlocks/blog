# HelloWorld

## 安装环境

1. 安装 rustup, 管理 rust 版本和 rust 依赖
2. 使用cargo管理rust包, 工具链等
3. 在环境变量中添加`RUSTUP_HOME`和`CARGO_HOME` , 在Path中添加路径 `%RUSTUP_HOME%/bin` 即可指定Rustup和Cargo的安装目录



## HelloWorld

创建 `main.rs` 文件, 在文件中编写:

```rust
/*
  主函数
*/
fn main(){
    // 输出 Hello World
	println!("Hello World!"); // 每个语句需要 ; 分割
}
```



## 主函数

整个项目必须有且仅有一个 `main` 命名的函数



## 注释

支持行注释 `// 行注释` 和块注释 `/* 注释内容 */`



## 宏

`println!` 是宏, 与函数的区别在于最后有一个 `~`. 这是调用宏的标识



## 编译项目

使用 `rustc` 命令进行编译

```bash
rustc main.rs
```

执行后, 同目录下会出现可执行文件`main.exe`



## 使用Cargo

### 创建项目

Rustup安装一般自带Cargo

```bash
cargo --version
```

验证cargo是否安装成功

使用cargo创建新项目

```bash
cargo new <project_name>
cd <project_name>
ll
```

可以看见有如下文件

- 目录 `src`

  - 目录下文件 `main.rs`

    ```rust
    fn main() {
        println!("Hello, world!");
    }
    
    ```

- 目录 `.git`

- 文件 `Cargo.toml`

  ```toml
  [package]
  name = "hello_cargo"
  version = "0.1.0"
  edition = "2021"
  
  [dependencies]
  ```



### 构建

在项目目录下执行命令

```bash
cargo build
```

在项目目录下就会生成 `target` 目录, 用于存放二进制文件

可执行文件在 `target/debug/<project_name>.exe`

同时还会生成一个文件 `Cargo.lock`, 记录项目依赖的实际版本

如果要构建 `release` 版本, 使用命令

```bash
cargo build --release
```

### 运行

```bash
cargo run
```

会自动进行编译并运行结果

### 语法检查

用于检查语法是否可编译

```bash
cargo check
```



