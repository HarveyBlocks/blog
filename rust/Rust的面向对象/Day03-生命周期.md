# 生命周期

## 概念

Rust 中的每一个引用都有其 **生命周期**（*lifetime*），也就是引用保持有效的作用域。

大部分时候生命周期是隐含并可以推断的，也会出现引用的生命周期以一些不同方式相关联的情况

Rust 中使用**泛型生命周期参数**来注明引用的关系，这样就能确保运行时实际使用的引用绝对是有效的。



#### 生命周期避免悬垂引用

```rust
let r; // 1

{
    let x = 5; // 2
    r = &x;    // 3 `x` does not live long enough
}			   // 4

println!("r: {}", r); // 5
```

变量 x 的在 `4` 释放资源, 而 r 引用 x 到了 `5`, 明显引用了一个被释放的资源, 引发了悬垂引用

这在 Rust 中会在编译期被检查



### 借用检查器

> borrow checker

通过**比较作用域**来确保所有的借用都是有效的

```rust
{
    let r;                // ----------+-- lc a
    {                     //           |
        let x = 5;        // -+-- lc b |
        r = &x;           //  |        |
    }                     // -+        |
    println!("r: {}", r); //           |
}                         // ----------+
```

对于可以正确编译的例子

```rust
{
    let x = 5;            // -----------+-- lc b
    let r = &x;           // --+-- lc a |
    println!("r: {}", r); //   |        |
}                         // --+--------+
```

## 声明标注

生命周期标注和label的标注类似, 在标识符之前加符号 `'` 来指明, 例如 `'a`

带有什么周期标注的引用类型

```rust
&i32        // 引用
&'a i32     // 带有显式生命周期的引用
&'a mut i32 // 带有显式生命周期的可变引用
```

通过在泛型参数里进行声明生命周期

**生命周期参数必须排在类型参数和常量参数之前**

### 在函数的签名中声明

```rust
fn longest<'a>(x: &'a str, y: &'a str) -> &'a str {
    todo!();
}
```

### 在结构体中声明

```rust
struct ImportantExcerpt<'a> {
    part: &'a str,
}
```

### 在方法中标注

```rust
impl<'a> ImportantExcerpt<'a> { // 为了 ImportantExcerpt 上的泛型参数列表而引入的生命周期标注
    fn level(&self) -> i32 {
        3
    }
}


impl<'a> ImportantExcerpt<'a> {
    fn get_part1(&self) -> &'a str {
        self.part
    }
    fn get_part1(&self) -> &str { // 'a 的生命周期这里可以省略
        self.part
    }
}

```

## 理解与使用

```rust
fn longest<'a>(x: &'a str, y: &'a str) -> &'a str {
    if x.len() > y.len() { x } else { y }
}

```

在函数签名中声明生命周期 `'a` , 并标注在两个参数上, 表明这两个函数的生命周期和标注 `'a` 是一致的

函数会返回一个同样与生命周期 `'a` 存在的一样的 `&str`

这就是需要告诉 Rust 的**约束条件**，通过这种方式指出任何不满足这个约束条件的值都将被**借用检查器**拒绝。

`longest` 函数并不需要知道 `x` 和 `y` 具体会存在多久，而只需要知道有某个可以被 `'a` 替代的作用域将会满足这个签名。



编译器编译的时候, 函数单独编译, 而参数传递和返回值返回是涉及到与外界的交互的

如果没有生命周期标注, 函数无法通过函数签名告诉外界, 这个函数**需要的**参数和返回值的生命周期, 要求达成什么**约束**, 才能被函数正确使用

如果没有生命周期标注, 函数内部无法知道这个变量如何使用才是正确, 这个返回值如何返回才是正确

- 例如上述例子 `longest` 就是要求你这个返回值的生命周期在这两个`x`和`y`的参数变量的生命周期内才能正确使用这个返回值

- 例如下面的例子, 要求你的参数 `from` 的生命周期必须比参数 `to` 的生命周期长(至少一样久), 否则, 就会出现悬垂指针

  ```rust
  fn overwrite<'a, 'b: 'a>(to: &mut &'a str, from: &'b str) {
      *to = from;
  }
  ```

  语句 `'b: 'a` 就是约束: `'b` 标注的变量的生命周期必须比 `'a` 标注的变量的生命周期更长(至少一样)

- 例如返回值只可能是参数列表中的某一部分参数, 那么就不需要**约束**成所有的参数都要和返回值同生命周期

  ```rust
  fn longest<'a>(x: &'a str, y: &str) -> &'a str {
      x // 返回值只涉及到 x
  }
  ```

- 返回值的生命周期可能和参数都无关, 那么就应该认为之和这个函数的生命周期有关. 但是函数的生命周期是在函数调用结束之后的, 因此即使标注了生命周期依旧会编译失败

  ```rust
  fn longest<'a>(x: &str, y: &str) -> &'a str {// 编译依旧失败
      let result = String::from("really long string");
      result.as_str()
  }
  ```

  

这个约束, 就好像泛型 `trait bound` 一样, 利于函数内部使用参数/提供返回值, 也利于调用方提供参数/正确使用返回值

这样在使用的时候, 外界只需要拿到对生命周期的约束, 就可以方便地对变量的作用域进行检查了

```rust
fn func1(){ // 生命周期正确
    let string1 = String::from("long string is long");

    {
        let string2 = String::from("xyz");
        let result = longest(string1.as_str(), string2.as_str());
        println!("The longest string is {}", result);
    }
}
fn func2() { // 生命周期正确
    let string1 = String::from("long string is long");
    let result;
    {
        let string2 = String::from("xyz");
        result = longest(string1.as_str(), string2.as_str());
        println!("The longest string is {}", result);
    }
}
fn func3(){ // 生命周期错误
    let string1 = String::from("long string is long");
    let result;
    {
        let string2 = String::from("xyz");
        result = longest(string1.as_str(), string2.as_str());
    }
    println!("The longest string is {}", result);
}
```





## 静态生命周期

一种特殊的生命周期, 可以存活于整个程序期间

所有的字符串字面量都拥有 `'static` 生命周期

```rust
let s: &'static str = "I have a static lifetime.";
```

不建议去声明一个静态生命周期的变量, 有些问题往往可以通过避免悬垂指针来解决, 而不是通过声明一个今天生命周期的变量



## 生命周期省略

编译错误

```rust
fn fun2(s: &String) -> &String {
    s // 可行
}

fn fun3(x: &i32, y: &i32) -> &i32 { // 返回值类型标注上标错
    x // 不可行
}
fn fun4(x: &i32, y: &i32) -> (&i32, &i32) { // 不可行
    (x, y) 
}
```

当函数只有一个类型相同的引用参数和返回值引用类型相同, 那么编译器及聚会自动省略生命周期标注

```rust
fn fun1<'a>(s: &'a String) -> &'a String {
    s // 未被省略的写法
}
```

函数或方法的参数的生命周期被称为 **输入生命周期**（*input lifetimes*）

返回值的生命周期被称为 **输出生命周期**（*output lifetimes*）。



编译器采用三条规则来判断引用何时不需要明确的标注。如果编译器检查完这三条规则后仍然存在没有计算出生命周期的引用，编译器将会停止并生成错误。这些规则适用于 `fn` 定义，以及 `impl` 块。

- 每一个是引用的参数都有它自己的生命周期参数。换句话说就是，有一个引用参数的函数有一个生命周期参数：`fn foo<'a>(x: &'a i32)`，有两个引用参数的函数有两个不同的生命周期参数，`fn foo<'a, 'b>(x: &'a i32, y: &'b i32)`，依此类推。
- 如果只有一个**输入生命周期**参数，那么它被赋予所有**输出生命周期参数**：`fn foo<'a>(x: &'a i32) -> &'a i32`。
- 如果方法有多个**输入生命周期**参数并且其中一个参数是 `&self` 或 `&mut self`，说明是个对象的方法(method), 那么所有输出生命周期参数被赋予 `self` 的生命周期。