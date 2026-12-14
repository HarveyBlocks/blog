# 枚举

```rust
enum <enum_identifier> {
    [variant_list]
}
```

成员列表

```rust
<enum_variants_identifier>[([<type_identifier>]...)]
```



```rust
enum IpAddrKind {
    V4,
    V6
}
```

使用枚举

```rust
let kind: IpAddrKind = IpAddrKind::V4;
```

## 嵌套类型

将数值附加到枚举上

```rust
enum IpAddr {
    V4(u8, u8, u8, u8),
    V6(u8, u8, u8, u8,u8, u8),
}
```

使用有数值附加的枚举

```rust
let home = IpAddr::V4(127, 0, 0, 1);
```

可以嵌套各种类型, 不一定是参数列表形式的

- 无数值附加
- 类型列表
- 匿名结构体

```rust
enum Message {
    Quit,
    Move { x: i32, y: i32 },
    Write(String),
    ChangeColor(i32, i32, i32),
}
```

使用

```rust
let m = Message::Quit;
let m = Message::Move { x: 12, y: 21 };
let m = Message::Write(String::from("hello"));
let m = Message::ChangeColor(0, 0, 0);
```

rust 的栈内存占用, 按照占用最大的那个成员决定

因此, 如上例中, 使用 `Message:Quit` 会产生浪费

## 模式匹配

指可以利用 `match` 将枚举一一处理, 同时将其携带的数据拿出来

```rust
fn print_msg(msg: Message) {
    match msg {
        Message::Quit => {
            println!("quit");
        }
        Message::Move { x, y } => {
            println!("move to ({}, {})", x, y);
        }
        Message::Write(text) => {
            println!("text: {}", text);
        }
        Message::ChangeColor(a, b, c) => {
            println!("({}, {}, {})", a, b, c);
        }
    }
}
```



## Option

利用 Option 来实现 null 的效果

rust 没有语言级别的 null 关键字, 但是能用 Option 枚举实现 null 的效果, 且能被编译级检查

```rust
fn get(noneable: Option<i32>, default: i32) -> i32 {
    match nullable {
        None => default,
        Some(v) => v,
    }
}
```

或者用 `if-let`

```rust
fn get(noneable: Option<i32>, default: i32) -> i32 {
    if let Option::Some(v) = noneable {
        v
    } else {
        default
    }
}
```

上例取默认值其实就是

```rust
noneable.unwrap_or(default)
noneable.unwrap_or_default() // 如果Option携带的值类型实现了 trait Default, 则可以调用
```

要抛出panic异常就用

```rust
noneable.unwrap(); // 直接抛出panic
noneable.expect(); // 直接带有信息的panic
```

转成Result采用

```rust
noneable.ok_or(err)
```

如果null则进入一段逻辑

```rust
opt.unwrap_or_else(|| { /* 逻辑 */; default })
```



