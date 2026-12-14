# 结构体

## 基础使用

### 声明

```rust
struct <struct_identifier> {
    <field_identifier> : <type>, 
    [<field_identifier> : <type>, ...]
}
```



### 初始化

```rust
let <variable_identifier> : [<struct_type>] = <struct_type> {
    <field_identifier> : <value>, 
    [<field_identifier> : <value>, ...]
}
```

当存在局部变量和字段同名时, 可以使用简写

```rust
let <variable_identifier> : [<struct_type>] = <struct_type> {
    <field_identifier> : <value> | <variable>, 
    [<field_identifier> : <value> | <variable>, ...]
}
```

结构体内的字段是无序的, 内部的赋值顺序可以调转顺序

### 更新语法

```rust
let <variable_identifier> : [<struct_type>] = <struct_type> {
    <field_identifier> : <value>, 
    [<field_identifier> : <value>, ...],
    ..<struct_variable>
}
```

### 从元组构建

```rust
struct Color(i32, i32, i32);
struct Point(i32, i32, i32);

fn main() {
    let black = Color(0, 0, 0);
    let origin = Point(0, 0, 0);
    println!(
        "black.0: {}, black.1: {}, black.2: {}",
        black.0, black.1, black.2
    );
}

```

## 类单元结构体

> Unit-like sturcts

没有任何字段的结构体, 创建方式如下:

```rust
struct UnitLike;

fn main() {
    let unitLike = UnitLike;
}
```



## 字段的所有权

将变量赋值直接给结构体的字段, 会发生所有权的移动

将结构体字段赋值到变量, 只有这个字段的所有权会转移, 只转移一部分

```rust
struct User {
    first_name: String,
    second_name: String,
}

fn main() {
    let first_name: String = String::from("A");
    let second_name: String = String::from("B");
    let user = User {
        first_name,
        second_name,
    };
    // println!("{}", first_name); 编译错误
    let first_name = user.first_name;
    println!("{}", first_name); 
    // println!("{}", user.first_name); 编译错误
    println!("{}", user.second_name);
}

```

结构体的字段不能直接声明为引用

如果想要声明字段类型为**引用**, 需要涉及到生命周期, 可详见[生命周期](./Day03-生命周期)

## 方法

```rust
impl <struct_identifier> {
    <fn_list>
}
```

- `struct_identifier` 必须存在, 即使是 `Unit-Like`

- 方法可以有多组, 例如

  ```rust
  impl <struct_identifier> {
      <fn_list>
  }
  impl <struct_identifier> {
      <fn_list>
  }
  impl <struct_identifier> {
      <fn_list>
  }
  ```

对象方法语法

```rust
/// 就是把结构体对象本身作为第一个参数传入
fn <method_identifier>(&[mut] self, [<parameter_list>])[-><result_type>]{
    <statement_list>
}
```

如果要把对象本身作为返回值, 返回值类型写作`Self`

```rust
fn <method_identifier>(&[mut] self, [<parameter_list>]) -> Self {
    <statement_list>
}
```

静态方法语法

```rust
// 就是不把结构体对象本身作为第一个参数传入
fn <method_identifier>([<parameter_list>]) [-><result_type>] {
    <statement_list>
}
```



Rust 中常用静态工厂方法作为结构体的初始化方法