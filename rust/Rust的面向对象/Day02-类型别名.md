# 类型别名

仅仅是一个别名

## 声明

```rust
// 标量类型/struct/enum
type T1 = i32;
// 不允许加修饰
// type T1 = &i32;
// type T1 = mut i32;
trait Trait0 {}
trait Trait1 {}
// trait 必须加 dyn
type T2 = dyn Trait0;
// 不允许复合
// type T2 = Trait0 + Trait1;
// type T2 = dyn Trait0 + dyn Trait1;
// type T2 = dyn (Trait0 + Trait1);
// 可以附带生命周期
type T3 = dyn Trait0 + 'static;
trait Trait2<T1,T2>{}
// 可以附带泛型参数列表
type T4 = dyn Trait2<i32,u32>;
// 可以自带泛型参数列表
type T5<T> = dyn Trait2<i32,T>;
```

## 使用

```rust
type T1 = i32;

// 用在泛型上(不能用在trait bound上)
trait Trait<T = T1> {}
struct Struct;
type S = Struct;
// 可以作为 impl 的 for
impl Trait for S {

}
```





## new type 设计模式

new type 不同于类型别名, 不依赖任何新语法, 只是一种设计模式, 但真的创建一个类型

new type 可以用来解决**孤儿规则**, 新类可以实现外部trait, 例如:

```rust
use std::fmt;

// 用本地结构体 Wrapper 包装外部类型 Vec<String>
struct Wrapper(Vec<String>);

// 为本地类型 Wrapper 实现外部 trait Display
impl fmt::Display for Wrapper {
    fn fmt(&self, f: &mut fmt::Formatter) -> fmt::Result {
        // 通过 self.0 访问内部的 Vec
        write!(f, "[{}]", self.0.join(", "))
    }
}
```

new type 可以用来静态防止数值/单位混淆

```rust
struct Millimeters(u32);
struct Meters(u32);

// 该函数严格只接收“毫米”
fn print_mm(length: Millimeters) {
    println!("长度是 {} 毫米", length.0);
}
```

限制暴露的API, 隐藏内部细节, 例如可以拿来做容器适配器

```rust
// 默认底层容器用 Vec<T>，也可以替换成其他支持对应操作的类型
pub struct Stack<T, Container = Vec<T>> {
    inner: Container,
    _marker: std::marker::PhantomData<T>,
}

// 专门针对底层是 Vec<T> 的适配器实现
impl<T> Stack<T, Vec<T>> {
    pub fn new() -> Self {
        Stack {
            inner: Vec::new(),
            _marker: std::marker::PhantomData,
        }
    }

    // 只暴露栈的接口，Vec 的 remove(0) 等随机访问方法被完全屏蔽
    pub fn push(&mut self, item: T) {
        self.inner.push(item);
    }

    pub fn pop(&mut self) -> Option<T> {
        self.inner.pop()
    }

    pub fn top(&self) -> Option<&T> {
        self.inner.last()
    }
}

```

