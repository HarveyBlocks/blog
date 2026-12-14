# 面向对象

Rust 不是经典的面向对象语言, 而是舍弃了一部分在面向对象理论中比较有争议的特性, 有选择地支持了面向对象



## 多态和接口继承

```mermaid
classDiagram
    class A
    class B1
    class B2
    class C

    A <|-- B1
    A <|-- B2
    B1 <|-- C
```



### 定义接口

```rust
// 1. 定义接口, 从接口来继承
// C:B1:A, B2:A
pub trait A {
    // 2. 通过函数来开放字段, 而不是通过字段
    fn a_field(&self) -> i32;
    // 这里定义初始化, 但是一般来说好的面向对象初始化应该用单独的工厂,
    // 但是这里采用了简单的"静态工厂", 姑且如此
    fn new() -> Self;
    // 使用函数和枚举/模式来进行类型判断
    fn is_a_type(&self, target: AType) -> bool;
}

pub trait B1: A {
    fn b1_field(&self) -> i32;
    // 使用函数和枚举/模式来进行类型判断
    fn is_b1_type(&self, target: B1Type) -> bool;
}
pub trait B2: A {
    fn b2_field(&self) -> i32;
    fn is_b2_type(&self, target: B2Type) -> bool;
}
pub trait C: B1 {
    fn c_field(&self) -> i32;
    fn is_c_type(&self, target: CType) -> bool;
}

```

### 定义Struct

```rust
// 3. 定义struct, 私有化字段, 通过引用继承
pub struct SA {
    a_field: i32,
}
pub struct SB1 {
    base: SA, // 通过引用继承
    b1_field: i32,
}
pub struct SB2 {
    base: SA, // 通过引用
    b2_field: i32,
}
pub struct SC {
    base: SB1, // 通过引用
    c_field: i32,
}

```



### 实现Struct

```rust
// 4.1 实现父类
impl A for SA {
    fn a_field(&self) -> i32 {
        self.a_field
    }
    fn new() -> Self {
        SA { a_field: 0 }
    }
    fn is_a_type(&self, _: AType) -> bool {
        true
    }
}
// 4.2 实现子类
impl A for SB1 {
    fn a_field(&self) -> i32 {
        self.base.a_field()
    }

    fn new() -> Self {
        SB1 {
            base: A::new(), // 类似super()
            b1_field: 0,
        }
    }

    fn is_a_type(&self, target: AType) -> bool {
        if let AType::B1(_) = target {
            true
        } else {
            false
        }
    }
}
impl B1 for SB1 {
    fn b1_field(&self) -> i32 {
        self.b1_field
    }

    fn is_b1_type(&self, _: B1Type) -> bool {
        true // 对于 B1 来说, 自己一定是 B1 Type的
    }
}
impl A for SB2 {
    fn a_field(&self) -> i32 {
        self.base.a_field()
    }
    fn new() -> Self {
        SB2 {
            base: A::new(), // 类似super()
            b2_field: 0,
        }
    }

    fn is_a_type(&self, target: AType) -> bool {
        if let AType::B2(_) = target {
            true
        } else {
            false
        }
    }
}

impl B2 for SB2 {
    fn b2_field(&self) -> i32 {
        self.b2_field
    }

    fn is_b2_type(&self, _: B2Type) -> bool {
        true
    }
}
// 4.3 实现孙类
impl A for SC {
    fn a_field(&self) -> i32 {
        self.base.a_field()
    }

    fn new() -> Self {
        SC {
            base: SB1::new(), // 类似super()
            c_field: 0,
        }
    }

    fn is_a_type(&self, target: AType) -> bool {
        if let AType::B1(_) = target {
            true
        } else {
            false
        }
    }
}
impl B1 for SC {
    fn b1_field(&self) -> i32 {
        self.base.b1_field()
    }

    fn is_b1_type(&self, target: B1Type) -> bool {
        if let B1Type::C(_) = target {
            true
        } else {
            false
        }
    }
}
impl C for SC {
    fn c_field(&self) -> i32 {
        self.c_field
    }

    fn is_c_type(&self, _: CType) -> bool {
        true
    }
}

```

### 实现类型枚举

```rust
// 5. 用枚举模式来完成类型标注区分
pub enum AType {
    B1(B1Type),
    B2(B2Type),
    Placeholder,
}
// 需要实现Eq和Hash
impl PartialEq for AType {
    fn eq(&self, other: &Self) -> bool {
        other.code() == self.code()
    }
}
// Eq 实现需要 PartialEq
impl Eq for AType {}
impl Hash for AType {
    fn hash<H: Hasher>(&self, state: &mut H) {
        state.write(&self.code());
    }
}
impl AType {
    fn new_b1() -> Self {
        AType::B1(B1Type::Placeholder)
    }
    fn new_b2() -> Self {
        AType::B2(B2Type::Placeholder)
    }
    fn code(&self) -> [u8; 1] {
        [match self {
            AType::B1(_) => 0,
            AType::B2(_) => 1,
            _ => {
                panic!("Non-compliant implementation");
            }
        }]
    }
}


```

其他Type枚举, 简单写

```rust

// 实现其他的Type
pub enum B1Type {
    C(CType),
    Placeholder,
}
pub enum B2Type {
    Placeholder,
}
pub enum CType {
    Placeholder,
}
impl B1Type {
    fn new_c() -> Self {
        B1Type::C(CType::Placeholder)
    }
}
```



### 使用方式

```rust
// 6.开始使用
fn main() {
    let entity = SB1::new();
    let mut map = HashMap::new();
    map.insert(AType::new_b1(), || {
        print_which_kind_of_b1(&entity);
    });
    print_which_kind_of_a(&entity, &map);
}
fn print_which_kind_of_a<T, F>(a: &T, tasks: &HashMap<AType, F>)
where
    T: A,
    F: Fn(),
{
    // 函数仅通过参数不知道类型
    if a.is_a_type(AType::new_b1()) {
        println!("is b1!");
        if let Option::Some(fun) = tasks.get(&(AType::new_b1())) {
            fun(); // 执行给出的函数
        } // 没给出就算了
    } else if a.is_a_type(AType::new_b2()) {
        println!("is b2!");
        if let Option::Some(fun) = tasks.get(&(AType::new_b2())) {
            fun(); // 执行给出的函数
        }
    } else {
        // 不符合规范的实现
        panic!("Non-compliant implementation");
    }
}
fn print_which_kind_of_b1<T: B1>(b1: &T) {
    // 函数仅通过参数不知道类型
    if b1.is_b1_type(B1Type::new_c()) {
        println!("is c!");
    } else {
        // 不符合规范的实现
        panic!("Non-compliant implementation");
    }
}

```

### 局限性

无法downcast



## 解决Downcast

上述方案能识别类型, 但是不能downcast, 导致不得不引入回调函数, 造成各种问题, 下面的案例可以解决downcast

### 基础声明

```rust

struct SA;
struct SB1;
struct SB2;
struct SC;

trait A {
    fn do_a(&self);
}
trait B1: A {
    fn do_b1(&self);
}
trait B2: A {
    fn do_b2(&self);
}
trait C: B1 {
    fn do_c(&self);
}
impl A for SA {
    fn do_a(&self) {
        println!("Here is just a, which is doing a !");
    }
}
impl A for SB1 {
    fn do_a(&self) {
        println!("Here is b1, which is doing a !");
    }
}
impl A for SB2 {
    fn do_a(&self) {
        println!("Here is b2, which is doing a !");
    }
}
impl A for SC {
    fn do_a(&self) {
        println!("Here is c, which is doing a !");
    }
}
impl B1 for SB1 {
    fn do_b1(&self) {
        println!("Here is just b1, which is doing b1 !");
    }
}
impl B1 for SC {
    fn do_b1(&self) {
        println!("Here is c, which is doing b1 !");
    }
}
impl B2 for SB2 {
    fn do_b2(&self) {
        println!("Here is just b2, which is doing b2 !");
    }
}
impl C for SC {
    fn do_c(&self) {
        println!("Here is just c, which is doing c !");
    }
}

```

### 类型节点

```rust
// A 是 B 的子类, 如果一个类是A, 那么我希望至少能够马上走B的所有的逻辑
// match 到 B 的时候难道 A 就不是 B 了吗?
trait TypeNode<T: ?Sized> {
    fn value(&self) -> &(T);
}
enum ANode {
    JustA(SA),
    B1(B1Node),
    B2(B2Node),
}

impl ANode {
    fn new_just_a(a: SA) -> Self {
        ANode::JustA(a)
    }
    fn new_b1(b1: B1Node) -> Self {
        ANode::B1(b1)
    }
    fn new_b2(b2: B2Node) -> Self {
        ANode::B2(b2)
    }
}
impl<'a> TypeNode<dyn A + 'a> for ANode {
    fn value(&self) -> &(dyn A + 'a) {
        match self {
            ANode::JustA(sa) => sa,
            ANode::B1(b1n) => b1n.value(),
            ANode::B2(b2n) => b2n.value(),
            _ => panic!("Unavailable"),
        }
    }
}

enum B1Node {
    JustB1(SB1),
    C(CNode),
}

impl B1Node {
    fn new_just_b1(b1: SB1) -> Self {
        B1Node::JustB1(b1)
    }
    fn new_c(c: CNode) -> Self {
        B1Node::C(c)
    }
}

impl<'a> TypeNode<dyn B1 + 'a> for B1Node {
    fn value(&self) -> &(dyn B1 + 'a) {
        match self {
            B1Node::JustB1(sb1) => sb1,
            B1Node::C(cn) => cn.value(),
            _ => panic!("Unavailable"),
        }
    }
}

enum B2Node {
    JustB2(SB2),
}
impl B2Node {
    fn new_just_b2(b2: SB2) -> Self {
        B2Node::JustB2(b2)
    }
}

impl<'a> TypeNode<dyn B2 + 'a> for B2Node {
    fn value(&self) -> &(dyn B2 + 'a) {
        match self {
            B2Node::JustB2(sb2) => sb2,
            _ => panic!("Unavailable"),
        }
    }
}

enum CNode {
    JustC(SC),
}

impl CNode {
    fn new_just_c(c: SC) -> Self {
        CNode::JustC(c)
    }
}

impl<'a> TypeNode<dyn C + 'a> for CNode {
    fn value(&self) -> &(dyn C + 'a) {
        match self {
            CNode::JustC(sc) => sc,
            _ => panic!("Unavailable"),
        }
    }
}

```



### 使用方式

```rust

fn demo() {
    let c = CNode::JustC(SC {});
    c.value().do_b1();
    let b = B1Node::new_c(c);
    ANode::new_b1(b).value().do_a();
}

// is 的例子
fn is_c(a: &ANode) -> bool {
    if let ANode::B1(B1Node::C(_)) = a {
        true
    } else {
        false
    }
}
// upcast 可以用封装
// downcast 的例子
fn a_downcast_c(a: ANode) -> Option<CNode> {
    if let ANode::B1(B1Node::C(nc)) = a {
        Some(nc)
    } else {
        None
    }
}

```

### 局限性

无法自动upcast, 智能手动搞, 手动封装一层层的枚举

但是这个可以封装一些Adapter和一些函数来解决

## 结构体的字段复用

结构体不能继承, 但是有字段复用的需求, 自己维护又比较困难, 为之奈何?

第三方有属性和宏可用, 可以直接简化这个过程

比如

```rust
use serde::{Deserialize, Serialize};
```

也可以自己写宏

