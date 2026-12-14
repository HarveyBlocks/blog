# 函数

## 函数声明

```rust
fn <function_name> ([parameter [, parameter]+]) [-> result_type] {
	<function body>    
}
```



Rust 支持**前向引用**, 即不需要在使用函数之前特别声明它

```rust
fn use_fun() {
    fun();
}
fn fun() {
    println!("fun is used");
}
```

当函数有返回值时, 应当在函数签名上给出返回值类型约束

无返回值的函数相当于签名标注返回空元组 `()`



## 函数调用

```rust
<function_name>([argument [, argument]+])
```



## 参数

parameter

```rust
[mut] <parameter_name>: [&][mut]type
```

参数要求必须给出类型约束

声明一个可变的参数, 此时

```rust
fn fun(mut a: i32) {
    a += 1;
    println!("a: {}", a);
}
```

此时要填这个可变参数, **不要求**调用的实参也是可变的, 因为这是值传递的

```rust
fn fun(mut a: i32) {
    a += 1;
    println!("a: {}", a);
}
fn main() {
    fun(3);
    let x = 3;
    fun(x);
}

```

使用可变引用 `&mut` 实现通过参数修改调用方的值

```rust
fn f(u: &mut User) {
    // 需要解引用
    *u = User {
        first_name: String::from(""),
        second_name: String::from(""),
    };
}

```





## 返回语句

函数的最后一行, 不写 `;` 符, 即表示返回值, 或者使用 `return` 关键字+表达式+`;`符来表示返回语句

## 永不返回的never type

声明一个永不返回的函数, **发散函数**（*diverging functions*）

```rust
fn bar() -> ! {
    panic!("...")
}
```

不能创建 `!` 类型的值, 所以 `bar` 也不可能返回值

例如从不 `break` 的 `loop`, `panic!`, `todo!` 宏这些, 就是永不返回的例子

其他的, 例如在分支中的 continue 也是一种never type

```rust
fn func() -> u32 {
    let mut cnt = 0;
    loop {
        let x = random::<u16>();
        cnt += 1;
        let x = if x != 0 { continue } else { x };
        break;
    }
    cnt
}
```

本来两个分支应当返回一样的类型才能赋值给 `x` 但是 这里没有, 这里一边的`continue` 是`never type`, 使得这个表达式成立

## 函数指针

```rust
fn get(a: String, b: i32) -> i32 {
    b
}

fn main() {
    // 类型标注
    let fp: fn(a: String, b: i32) -> i32 = get;
    // 可以选择性给出参数名
    let fp: fn(String, b: i32) -> i32 = get;
    let fp: fn(a: String, i32) -> i32 = get;
    let fp: fn(String, i32) -> i32 = get;
    // 可以改参数名
    let fp: fn(b: String, a: i32) -> i32 = get;
    // 调用
    fp(String::from("?"), 1);
}
```

详情见函数式

