# 所有权

## 所有权

所有权是Rust管理内存的方式

Rust既不采用GC回收内存, 也不会让程序员从零管理内存

**编译器**通过所有权规则的检查, 正确回收内存, 保证Rust的内存安全

### 所有权规则

- Rust 中的每一个值都有一个被称为其 **所有者**（*owner*）的变量。
- 值在任一时刻有且只有一个所有者。
- 当所有者（变量）离开**作用域**，这个值将被释放。



### String 类型

String 类型是同时使用了栈和堆的内存, 因此适合用来思考所有权是如何发挥作用的

String类型中, 有三个部分存储在栈中

- 字符串在堆上的指针/引用
- 字符串长度
- 字符串容量

这三个部分长度是已知的, 也就是说 String 类型**在栈上分配的长度是已知**的

String 对象可以通过 **字符串字面量** 创建

```rust
let s: String = String::from("value");
```

就字符串字面量来说，我们在编译时就知道其内容. 但是, 字符串的长度是在字符串创建时分配的, 而不是通过类型确定的. 

而且字符串长度还可以在运行时变化.

```rust
s.push_str("!!!");
```

也就是说, 这个长度是在运行期决定的. 

### 内存分配

以 String 类型为例, 当调用 `String::from` 时，它请求其所需的内存。

如果忘记回收了会浪费内存。如果过早回收了，将会出现无效变量。如果重复回收，这片内存上已经不是你预期中的数据了, 可能导致错误的清除。

因此需要精确地为一个 allocate 配对一个 free。

Rust 让内存在拥有它的变量离开作用域后就被自动释放。

```rust
{
    let s = String:from("hello");
}// 此作用域结束, s 不再有效
```

当变量离开作用域，Rust 为调用 `drop` 函数。在这里 String 放置释放内存的代码。

多个变量, 先创建的后释放

```rust
{
    let s = String:from("hello");
    let t = String:from("world");
} // 先释放 t, 再释放 s
```



### 内存移动

多个变量能够以不同的方式与同一数据交互。

```rust
let x: i32 = 5; // 将 5 赋值给 x
let y: i32 = x; // 将 x 上的值赋值到 y 上
// x 的使用权没有转移, 就是简单的复制
println!("x = {}", x); // 此处 x 依旧拥有这块内存上的使用权
// 此处释放 x, y
```

这是因为 i32 在rust中是**标量类型**, rust 对于这种简单的标量类型会采用直接复制, 而不是转移所有权

对于比较复杂的类型, 例如String

```rust
let x: String = String::from("text"); // 在 x 上初始化了字符串
let y: String = x; // 此处赋值
```

此时如果变量 `x` 和 `y` 都持有这篇堆内存(如下突), 在作用域结束时, 对这片堆内存就会存在两次释放

![s1 and s2 pointing to the same value](https://rustwiki.org/zh-CN/book/img/trpl04-02.svg)

当然也可以直接拷贝一份堆内存, 但是这样浪费内存, 拷贝也消耗时间

Rust 的做法是转移所有权, 在赋值之后, Rust 认为旧的变量 ( `x` ) 不再有效, Rust 不需要在 `x` 离开作用域时释放内存

```rust
let x: String = String::from("text"); // 在 x 上初始化了字符串
let y: String = x; // 将 x 上的字符串转移到 y 上
// x 的使用权发生了转移, 转移到了 y 上
println!("x = {}", x); // 此处 x 不再拥有这块内存上的使用权, 此处报错
// 此处释放 y, 不需要释放 x
```

如果不转移所有权, 而是复制字符串的三个字段, 那么就会出现多个变量指向同一片堆内存的情况

Rust 的这种操作, 让旧的变量失效, 将值和所有权都转移到新的变量, 因此被称为**移动** ( move )

同时不发生拷贝, 也不会有任何性能的损耗

#### 对于较复杂的作用域

```rust
let x: String = String::from("text"); // 在 x 上初始化了字符串
{
    let y: String = x; // 将 x 上的字符串转移到 y 上
    // x 的使用权发生了转移, 转移到了 y 上
    println!("x = {}", x); // 此处 x 不再拥有这块内存上的使用权, 此处报错
}// 此时释放 y
// 此作用域下, x 的使用权在代码块里发生转移, x 依旧没有所有权
println!("x = {}", x); // 此处也报错
// 此时无需释放 x
```

#### 对于函数传参

函数传参也会导致所有权转移

但是与一般同一函数块中的转移的不同, 会发生一次复制. 

调用函数会创建栈, 而发起调用的函数和被调用的函数的栈不同, 因此会发生一次拷贝(拷贝栈)

```rust
fn fun(s: String) {
    println!("s = {}", s);
} // 释放 s 的栈内存和堆内存
fn main() {
    let x: String = String::from("text");
    fun(x);// 发生转移, 函数传参, 栈上的浅拷贝(三个word)
    println!("x = {}", x); // 此处报错
} // 释放 x 的栈内存, 不释放 x 的堆内存
```

### 克隆

使用一个 `clone` 的通用函数

```rust
let s1 = String::from("hello");
let s2 = s1.clone();

println!("s1 = {}, s2 = {}", s1, s2); // 不会报错
```

实现Clone

```rust
struct User {
    score: u32,
    age: u32,
}
impl Clone for User {
    fn clone(&self) -> Self {
        User {
            score: self.score.clone(),
            age: self.age.clone(),
        }
    }
}

```

需要每个字段都clone, 否则编译报错

事实上的clone, 例如标量不需要调用clone函数, 或者调用一个 Clone::clone(value) 函数

### Copy trait

Rust 可以用 `Copy` 的 trait , 可以让变量像类似于 `i32` 这样的标量类型一样直接存储在栈上, 且在赋值时进行复制, 而不是所有权移动

```rust
struct User {
    score: u32,
    age: u32,
}

fn main() {
    let a: User = User {
        score: 100,
        age: 30,
    };
    let b = a;
    println!("a = {}, b = {}", a.score, b.score); // 此处报错, a已经被移动了, 不能再使用
}

```

如果实现 Copy, 需要先实现Clone

```rust
struct User {
    score: u32,
    age: u32,
}
impl Clone for User {
    fn clone(&self) -> Self {
        User {
            score: Clone::clone(&self.score),
            age: Clone::clone(&self.age),
        }
    }
}

impl Copy for User {}

fn main() {
    let a: User = User {
        score: 100,
        age: 30,
    };
    let b = a;
    println!("a = {}, b = {}", a.score, b.score); // 此处不再报错, a到b是复制, 可以再使用
}
```

下面是一些实现了 `Copy` 的类型：

- 所有整数类型，比如 `u32`。
- 布尔类型，`bool`，它的值是 `true` 和 `false`。
- 所有浮点数类型，比如 `f64`。
- 字符类型，`char`。
- 元组，当且仅当其包含的类型也都实现 `Copy` 的时候。比如，`(i32, i32)` 实现了 `Copy`，但 `(i32, String)` 就没有。

### 返回值与作用域

```rust
fn main() {
    let s1 = gives_ownership(); // gives_ownership 将返回值移给 s1

    let s2 = String::from("hello"); // s2 进入作用域

    let s3 = takes_and_gives_back(s2); // s2 被移动到 takes_and_gives_back 中, 它也将返回值移给 s3
} // s3 移出作用域并被丢弃。
  // s2 也移出作用域，但已被移走，所以什么也不会发生。
  // s1 移出作用域并被丢弃。

fn gives_ownership() -> String {
    // 将返回值移动给调用它的函数
    let some_string = String::from("yours");
    some_string // 返回 some_string 并移出给调用的函数
}

// 将传入字符串并返回该值
fn takes_and_gives_back(a_string: String) -> String {
    // a_string 进入作用域
    a_string // 返回 a_string 并移出给调用的函数
}

```



## 引用

### 借用

借用指使用引用操作符 `&` 来获取目标对象的引用 

借用可以避免所有权的转移, 同时, 引用也不掌握目标对象的释放全, 其只拥有本身的释放权力

```rust
let s1: String = String::from("Hello, world!");
let s: &String = &s1;
println!("{} {}", s1, s); // 能成功编译
```

其实就是创建了一个 "引用对象", 而这个引用对象的变量只管理这个引用对象的使用权, 而不管理其指向的对象的使用权

![&String s pointing at String s1](https://rustwiki.org/zh-CN/book/img/trpl04-05.svg)

当然, 标量类型也可以使用引用

可以用在函数参数中

```rust
fn fun(s: &String) -> usize {
    s.len()
}

fn main() {
    let a: String = String::from("Hello, world!");
    let l: usize = fun(&a);
    print!("{} {}", a, l); 
}
```

引用不属于函数的时候, 才能被函数返回

```rust
fn fun1(s: &String) -> &usize {
    let l = s.len();
    // 编译错误:
    // cannot return reference to local variable `l`
    // returns a reference to data owned by the current function
    // 不能返回引用的局部变量 `l`
    // 返回的这个引用属于当前函数
    &l
}

```

上述错误的返回的行为, 被称为**悬垂引用**, 变量会在作用域结束时释放, 因此返回这个变量的引用就是在返回一个指向已经被会释放的资源的引用, 会被编译器拒绝

```rust
fn fun2(s: &String) -> &String {
    s // 可行
}

fn fun3(x: &i32, y: &i32) -> &i32 { // 返回值类型标注上标错
    x // 不可行
}
fn fun4(x: &i32, y: &i32) -> (&i32, &i32) {
    (x, y) // 不可行
}
```

上述例子编译错误就是因为缺少标注生命周期

Rust 认为函数签名必须自洽, 即使没有编译函数体, 也要能分辨出函数签名的对错. 也就是说:

1. 只要涉及了**引用变量返回值**
2. 如果这个返回值类型, 在参数列表中存在, 那么编译器就会认为, 存在一种可能, 能让参数里的引用作为返回值进行返回, 那么返回值就**存在**能够正确的可能. 否则绝无可能直接报错
3. 如果**存在**, 也**不一定**返回值一定是这个局部变量, 可能是返回一个函数内局部变量(这一定会编译错误), 但是由于 Rust 要求编译时返回值类型自洽, 因此不会去看函数体
4. 为了保证函数签名自洽, 必须在函数上标注**生命周期**
5. 当参数列表中只存在一个类型符合的参数时, 编译器会自动帮助开发者, **默认** 匹配这一个参数和这个返回值的生命周期, 因此就省去了一个参数时的生命周期**必须标注**的要求, 但是并没有避开生命周期的概念. 因此不应该理解成"一个参数就不需要标注生命周期", 而应当正确理解成: "需要标注生命周期, 但是这个生命周期的标注被编译器隐去了"
6. 当然涉及元组, 本质上是"单个返回值"的重复逻辑, 没有太大的区别

具体分析涉及到生命周期, 详见[生命周期](Day03-生命周期.md)

### 嵌套引用

引用可以嵌套

```rust
let a: String = String::from("Hello, world!");
let b: &String = &a; // 正常使用引用
let c1: &&String = &b; // 正确的类型标注
let c3: &&String = &&a; // 直接制作引用的引用
println!("{} {} {} {} {}", a, b, c1, c2, c3);
```

### 解引用

将引用转换成被引用前的原始类型, 并用拷贝复制到新变量上

```rust
fn main() {
    let a = 1;
    let x = &a;
    let y = *x; // 发生解引用和拷贝赋值
    println!("{} {} {}", a, x, y);
}
```

如果是struct对象, 需要实现Copy trait之后才能使用解引用赋值到新变量上

```rust
struct User {
    age: u32,
    score: u32,
}

fn main() {
    let a = User { age: 30, score: 100 };
    let x = &a;
    let y = *x; // 编译错误
    // 一个引用发生了所有权的转移, 不能用 `*x` 解引用
    // 因为变量 `*x` 的类型是User, 但 User 没有实现 `Copy` trait
}

```

实现Copy后成功

```rust
struct User {
    age: u32,
    score: u32,
}
impl Copy for User {}
impl Clone for User {
    fn clone(&self) -> Self {
        User {
            age: self.age,
            score: self.score,
        }
    }
}
fn main() {
    let a = User {
        age: 30,
        score: 100,
    };
    let x = &a;
    let y = *x; // 编译通过, 发生Copy
}
```

也可以用解引用修改这个引用指向的指, 参考章节 [修改引用目标的值](#修改引用目标的值)



### 引用的类型转换

对于层层嵌套的引用, 编译器可以帮助类型转换, 解引用

```rust
let a: String = String::from("Hello, world!");
let b: &String = &a; // 正常使用引用
let c1: &String = &&a; // 自动转换, 解引用
let c2: &String = &b; // 自动转换, 解引用
let d1: &String = &&&a; // 自动转换, 一次解多个引用
let d2: &String = &&b; // 自动转换, 一次解多个引用
let d3: &String = &c2; // 自动转换, 一次解多个引用
println!("{} {} {} {} {} {} {}", a, b, c1, c2, d3, d1, d2);
```

多层次引用最多可以解引用到一层, 不能解引用到不引用的对象



## 修改引用目标的值

- 被引用对象的值能不能修改
- 引用本身能不能重新绑定

重新绑定引用

```rust
let a: User = User { age: 4, score: 2 };
let b: User = User { age: 3, score: 5 };
let mut c: &User = &a;
println!("c.age: {}, c.score: {}", c.age, c.score); // 4, 2
c = &b;
println!("c.age: {}, c.score: {}", c.age, c.score); // 3, 5
```

修改被引用对象的值

标量

```rust
// 1. 在原数据上标注 mut
let mut a: i32 = 0;
// 2. 声明一个可变引用
let b: &mut i32;
// 3. 在引用上标注 mut
b = &mut a;
// 2, 3 步可以合并成一步, 不标注类型, 让编译器自动推算类型
// let b = &mut a;
println!("a : {}, b : {}", a, b); // 0, 0
// 4. 解引用, 并修改引用的值
*b += 1;
println!("a : {}, b : {}", a, b); // 1, 1
```

struct 对象

```rust
// 1. 在原数据上标注 mut
let mut a: User = User { age: 4, score: 2 };
// 2. 声明一个可变引用
let b: &mut User;
// 3. 在引用上标注 mut
b = &mut a;
// 2, 3 步可以合并成一步, 让编译器自动推算类型
// let b = &mut a;
// 4. 修改引用的值
b.age += 1;
println!("a.age: {}, a.score: {}", a.age, a.score); // 5, 2
```

#### 数据竞争

在同一时间，只能有**一个**对某一特定数据的可变引用。尝试创建两个可变引用的代码将会失败

```rust
let mut x = 0;

let a = &mut x;
// 不能将 `x` 作为可变引用借用多于一次
let b = &mut x; // 此处编译错误

println!("{} {}", a, b);
```

读和写混合的情况下也是如此(读和读不会产生编译错误)

```rust
let mut x = 0;

let a = &x;
let b = &mut x; // 编译错误
println!("a: {}, b: {}", a, b);
```

这个"同一时间"的判定如下:

变量 a 从声明开始到最后一次使用之间的区间, 设为区间 $R_a$, 同理变量 b 此区间设为 $R_b$ , 如果两个区间没有重叠, 则不会被判定错误

例如, 变量 a 和 变量 b 如果只声明不使用(读写),  则不会被判定错误

```rust
fn main() {
    let mut x = 0;

    let a = &mut x;
    let b = &mut x;
    
    // println!("{} {}", a, b);
}
```

又比如两个区间完全错开, 也不会报错: 

```rust
fn main() {
    let mut x = 0;
    println!("before invoke x: {}", x); // 0

    let a = &mut x;
    *a += 1;

    let b = &mut x;
    *b += 1;
}

```

#### 参数的可变引用

在**函数**中使用可变引用, 可以让被引用参数的值改变

```rust
fn fun(a: &mut i32) {
    println!("before a: {}", a); //0
    *a = 1;
    println!("after a: {}", a); //0
}

fn main() {
    let mut x = 0;
    println!("before invoke x: {}", x); // 0
    fun(&mut x);
    println!("after invoke x: {}", x); // 1
}
```

当然, 参数作为函数内部的局部变量, 其声明在函数的参数列表, 其使用一定在函数块内, 因此**两个函数**之间绝对不会产生数据竞争

## 悬垂引用

> Dangling Reference

```rust
fn dangle() -> &String {
    let s = String::from("hello");

    &s
}
```

将一个函数内的变量的引用返回

函数释放之后, 这个变量一定会释放, 那么返回的这个引用, 一定会指向一个已经释放的内存

