# Trait

## 基础使用

### 声明 Trait

```rust
trait <trait_identifier> {
 	[<function_statement>;]+
    [<function_statement>{
        <statement_list>
    }]+
}
```



### 多继承

```rust
trait <trait_identifier> : <trait_identifier> [+ <trait_identifier>]+ {
    [<function_statement>{
        <statement_list>
    }]+
}
```

### 实现 Trait

```rust
struct <struct_identifier>{
   <field_statement_list>
}
impl <trait_identifier> for <trait_identifier|struct_identifier>{
    [<function_statement>{
        <statement_list>
    }]+
}
```

- 必须全部实现 `trait_identifier` 中声明的函数
- impl 块里禁止实现 `trait_identifier` 中声明的函数以外的函数, 如果要实现, 就分成多个块
- 一个 `trait_identifier` **不可以**分成多个 impl 块来实现, 即使全部实现全了. 必须在一个impl块里实现全
- for 可以是 `trait_identifier` 表示用默认实现中间实现





### 示例: 实现 Debug

```rust
struct User {
    first_name: String,
    second_name: String,
}

impl Debug for User {
    fn fmt(&self, f: &mut std::fmt::Formatter<'_>) -> fmt::Result {
        f.debug_struct("Rectangle")
            .field("first_name", &self.first_name)
            .field("second_name", &self.second_name)
            .finish()
    }
}
fn main() {
    let user = User {
        first_name: String::from("A"),
        second_name: String::from("B"),
    };
    dbg!(&user);
}
```

## 作为类型使用 trait

### trait 作为参数

```rust
trait Stringable {
    fn to_string(&self) -> String;
}
pub fn show(item: impl Stringable) {
    println!("show: {}", item.to_string());
}
```

这其实是 `trait bound` 的语法糖

```rust
pub fn show<T: Stringable>(item: T) {
    println!("show: {}", item.to_string());
}
```

 `trait bound`  详见[泛型](./Day03-泛型)

### trait 作为返回值

```rust
fn get() -> impl Item {
    todo!()
}
```

## Trait 对象

由于 Trait 是DST, Rust 要求通过指定某种指针来创建 trait 对象, 例如 `&` 引用或 `Box<T>` 智能指针，还有 `dyn` keyword

任何使用 trait 对象的位置，Rust 的类型系统会在编译时其传入的类型。

在 DST 章节有言, Trait 对象作为 DST, 不能单独作为类型出现, 必须作为引用出现

### 使用在字段上

1. DST 只能以引用的形式出现, 因此 Trait 对象的类型需要标记引用
2. 引用作为字段需要标记生命周期

```rust
trait A {}

struct SA1;
impl A for SA1 {}

struct SA2;
impl A for SA2 {}

struct SB<'a> {
    value: i32,
    a: &'a dyn A, // 这里是DST的引用, 是能在编译期间确定长度的, 不是DST本身
}

fn main() {
    let sa1 = SA1 {};
    let sa2 = SA2 {};
    let sb = SB { value: 0, a: &sa1 };
    let sb = SB { value: 0, a: &sa2 };
}

```

### 使用在函数签名上

分别使用在参数和返回值上

```rust
trait A {
    fn do_a(&self);
}
struct SA1;
impl A for SA1 {
    fn do_a(&self) {
        println!("sa1 do a");
    }
}

struct SA2;
impl A for SA2 {
    fn do_a(&self) {
        println!("sa2 do a");
    }
}

fn do_a(a: &dyn A) {
    a.do_a();
}
fn do_a_with_return(a: &dyn A)->&dyn A {
    a.do_a();
    a // 当然在需要考虑生命周期的情况下需要标注生命周期
}
fn main() {
    let sa1 = SA1 {};
    let sa2 = SA2 {};
    do_a(&sa1);
    do_a_with_return(&sa2).do_a();
}
```



### 传入泛型参数列表

- Trait 对象作为 DST, 要传入泛型参数列表需要泛型参数列表上声明 `?Sized`
- trait 无法作为单独类型出现, 因此在字段标注上要加`&`
- 引用作为struct的字段, 引用需要加上生命周期

```rust
struct B<'a, T>
where
    T: A + ?Sized,
{
    t: &'a T,
}
fn main() {
    let sa1 = SA1 {};
    let sa2 = SA2 {};
    let mut b = B::<dyn A> { t: &sa1 };
    b.t.do_a();
    b.t = &sa2;
    b.t.do_a();
}

```

### 无法作为 trait bound

- `dyn` 无法使用在 trait bound 上, 因为不能保证泛型是 struct 还是 trait
- `dyn` 无法修饰泛型类型, 因为无法保证泛型类型是 struct 还是 trait

### trait 对象作为字段

区别于上述"trait 对象的引用"作为struct对象的字段, trait 对象作为DST, 直接作为struct对象的字段, 该struct也将会变成DST, 且只允许最后一个字段是 trait 对象

```rust
// 可以声明, 但是无法初始化
struct B {
    value: i32,
    t: dyn A,
}
```

可以使用泛型来达成初始化的目的

```rust
struct B<T: ?Sized> {
    value: i32,
    t: T,
}
fn main() {
    let mut b1: &B<dyn A> = &B {
        value: 10,
        t: SA1 {},
    };
    b1.t.do_a(); // 可行
}
```

但是这样的 DST, 内部DST的部分是无法进行修改的, 因为修改之后类型的长度无法保证了

```rust
let b2: &mut B<dyn A> = &mut B {
    value: 10,
    t: SA1 {},
};
b2.value = 0; // 可以
// b2.t = SA2 {}; // 编译错误
// b2.t.do_a();
```

### 对象安全

> object safe

只有**对象安全**的 trait 才能组成 trait 对象.

如果一个 trait 中所有的方法都符合下面两条规则的, 才是安全的:

- 返回值类型部位 Self, trait 对象本身就隐去了具体的可实例化的对象, 而返回的Self暴露了这一点
- 方法没有任何泛型类型参数



## 关联类型

> Associated Types

关联类型在 trait 定义中指定**占位符类型**

trait 的方法签名中就可以使用这些占位符类型, 而不需要指定具体的类型

trait 的实现者会针对特定的实现在这个类型的位置指定响应的具体类型

```rust
pub trait Iterator {
    type Item;

    fn next(&mut self) -> Option<Self::Item>;
}
struct Counter;

impl Iterator for Counter {
    type Item = u32;

    fn next(&mut self) -> Option<Self::Item> {
        todo!()
    }
}
```

要使用 trait 对象的话, 要写成以下形式:

```rust
let c: &dyn Iterator<Item=u32> = &Counter;
```

和泛型的区别在于, 泛型在编译的时候, `Iterator<u32>` 和 `Iterator<String>` 会编译成两个类型, 使用关联类型, `Iterator` 只会编译成一个类型, `Counter` 也只会编译成一个类型

由此, 可以利用 **完全限定语法** 对带有泛型的 trait 实现多次, 而不能对带有关联类型的 trait 实现多次



## 运算符重载

Rust 通过指定 trait 来实现重载运算符, 可查表[运算符](../基础语法/Day01-运算符)

```rust
struct Vector {
    x: f64,
    y: f64,
}

impl Add for Vector {
    type Output = Vector;

    fn add(self, rhs: Self) -> Self::Output {
        Vector {
            x: self.x + rhs.x,
            y: self.y + rhs.y,
        }
    }
}
```

使用:

```rust
let v = Vector { x: 1., y: 2. } + Vector { x: -2., y: -1. };
```



## 方法分派歧义

一个 struct/enum, 可以 impl 多个含有相同**函数名** (不是函数签名, Rust 不支持函数重写, 因此函数) 的trait

```rust
struct S;

trait T1 {
    fn do_a(p: u32) -> char;
    fn do_b(&self, p: u32) -> char;
}
trait T2 {
    fn do_a(p: char) -> f32;
    fn do_b(&self, p: char) -> f32;
}
trait T3 {
    fn do_a(p: f32) -> u32;
    fn do_b(&self, p: f32) -> u32;
}
impl T1 for S {
    fn do_a(p: u32) -> char {
        println!("s do a");
        'a'
    }

    fn do_b(&self, p: u32) -> char {
        println!("s do b");
        'a'
    }
}
impl T2 for S {
    fn do_a(p: char) -> f32 {
        println!("s do a");
        1.
    }

    fn do_b(&self, p: char) -> f32 {
        println!("s do b");
        1.
    }
}
impl T3 for S {
    fn do_a(p: f32) -> u32 {
        println!("s do a");
        1
    }

    fn do_b(&self, p: f32) -> u32 {
        println!("s do b");
        1
    }
}
impl S {
    fn do_a() {
        println!("s do a")
    }

    fn do_b(&self) {
        println!("s do b")
    }
}
```

但是这样调用的时候就会有歧义, 可以使用 **完全限定语法** 来 **消歧义**, 调用相同名称的方法

```rust
S::do_a();
<S as T1>::do_a(1);
<S as T2>::do_a('a');
<S as T3>::do_a(1.);
let s: S = S;
S::do_b(&s);
T1::do_b(&s, 1);
T2::do_b(&s, 'a');
T3::do_b(&s, 1.);
```

由于泛型在编译后被认为是多个类型, 因此一个trait的多个不同泛型实参可以被一个struct/enum实现

```rust
struct S;

trait Callable<P, R> {
    fn invoke(p: P) -> R;
    fn receive(&self, p: P) -> R;
}
impl Callable<u32, char> for S {
    fn invoke(p: u32) -> char {
        println!("(u32)->char invoked");
        'a'
    }
    fn receive(&self, p: u32) -> char {
        println!("(u32)->char received");
        'a'
    }
}
impl Callable<char, f32> for S {
    fn invoke(p: char) -> f32 {
        println!("(char)->f32 invoked");
        1.
    }
    fn receive(&self, p: char) -> f32 {
        println!("(char)->f32 received");
        1.
    }
}
impl Callable<f32, u32> for S {
    fn invoke(p: f32) -> u32 {
        println!("(f32)->u32 invoked");
        1
    }
    fn receive(&self, p: f32) -> u32 {
        println!("(f32)->u32 received");
        1
    }
}
impl S {
    fn invoke() {
        println!("s invoked")
    }
    fn receive(&self) {
        println!("s received");
    }
}
```



其完全限定语法是:

```rust
S::invoke();
<S as Callable<u32, char>>::invoke(1);
<S as Callable<char, f32>>::invoke('a');
<S as Callable<f32, u32>>::invoke(1.);
let s = S;
s.receive();
Callable::<u32, char>::receive(&s, 1);
Callable::<char, f32>::receive(&s, 'a');
Callable::<f32, u32>::receive(&s, 1.);
```

## 孤儿规则

由于 Rust 的 impl 块是一个一个分开的, 一个块给一个 struct/enum 实现一个 trait

孤儿规则, 就是用于禁止, 不能在 crate 外部实现 crate 外部的 trait

假设, 当前开发的 crate 称为 A, 有两个 第三方/std 的 crate B 和 C

- 若 trait 在 crate B, struct/enum 在 crate B, 禁止给这个 struct/enum 实现这个 trait
- 若 trait 在 crate B, struct/enum 在 crate C, 禁止给这个 struct/enum 实现这个 trait

例如不能实现 `Vec<T>` , 因为该 trait 定义于标准库中，它并不位于 crate 本地作用域中

这被称为 **相干性** (*coherence*) 的程序属性，或者叫做 **孤儿规则**(*orphan rule*)

相对的

- 可以给外部crate的 struct/enum, 实现本crate的trait
- 可以让本crate的 struct/enum, 实现外部crate的trait
- 不可以给外部的 crate 的 struct/enum 增加无 `for trait` 的 impl 块



