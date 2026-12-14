# 泛型

## 声明泛型

### 泛型函数

```rust
fn largest<T>(list: &[T]) -> T {

}

```

### 带泛型的结构体

```rust
struct Entry<K,V> {
    k: K,
    v: V,
}
```

### 带泛型的枚举

```rust
pub enum Option<T> {
    /// No value.
    #[lang = "None"]
    #[stable(feature = "rust1", since = "1.0.0")]
    None,
    /// Some value of type `T`.
    #[lang = "Some"]
    #[stable(feature = "rust1", since = "1.0.0")]
    Some(#[stable(feature = "rust1", since = "1.0.0")] T),
}
```

### 带泛型的 trait

```rust
trait Entry<K,V> {
    fn key(&self)->K; 
    fn value(&self)->V;
}
```

### 带泛型的 impl

常规用法, 在impl上声明类型, 专门用于trait/struct上的泛型参数列表

```rust
impl<K, V> Entry<K, V> for MapEntry<K, V> {
    fn key(&self) -> K {
        todo!()
    }
    fn value(&self) -> V {
        todo!()
    }
}
```

可以直接在for上使用T

```rust
impl<T> ToString for T {
    // --snip--
}
```

### 带泛型的方法

可以有独立于struct/trait的泛型参数列表

```rust
trait Entry<K, V> {
    fn reset<NEW>(&self, new_value: NEW); // 例子没想好
}
```



## 泛型编译

Rust 采用 **单态化** , 即在编译时, 对于每一个泛型的使用, 都编译成一个具体的类型. 即 Rust 的泛型都是编译时的, 不会留到运行时



## 泛型使用

在类struct上的泛型使用, 包括出现, 会出现在 impl 上, 在初始化上

```rust
struct MapEntry<K, V> {
    k: K,
    v: V,
}
impl<K, V> MapEntry<K, V> { // 在 impl 上使用
    fn func(k: K, v: V) {}
    fn func2(&self, k: K, v: V) {
    }
}
fn main() {
    let en = MapEntry { k: 1, v: 2 }; // 通过类型推断
    let en = MapEntry::<i32, char> { k: 0, v: 'a' }; // 通过主动标注
    MapEntry::func(1, 2); // 静态函数, 通过类型推断
    MapEntry::<i32, char>::func(1, 'a'); // 静态函数, 主动标注. 姑且算是使用 impl 的泛型
    en.func2(1, 'a'); // 对象函数, 采用对象的泛型
}

```

在 trait 上的泛型使用类似, 往往出现在 impl 上 , 其他情况, 例如使用其中的函数, 和 struct 的泛型使用类似

在函数上的泛型列表使用

```rust
pub fn show<T>(item: T) -> T {
    todo!()
}

fn main() {
    let t = show(1); // 类型自动分析
    let t = show::<char>('a'); // 主动标注
}
```



## 泛型参数列表

### trait bound

给泛型设定范围, 以让编译器能够给这个泛型一个假定, 以及对泛型的一个类型

```rust
'<' <triat_bound> [, <triat_bound>]+ '>'
```

`triat_bound`: 

```rust
<TriatExpr>':' <TriatExpr> ['+' <TriatExpr>]+
```

- `TRAIT_EXPR` 指可以在trait上加泛型参数列表表达式

例如: 

```rust
pub fn notify<T: Summary>(item: T) {
    println!("show: {}", item.summarize());
}
```

### where 表达式

可以使用 where 表达式, 让泛型参数列表的表达更清晰

```rust
// 在函数上使用
fn some_function<T, U>(<parameter_list>) -> <result_type>
    where <triat_bound>,
          <triat_bound>
{
}
// 在trait/struct/enum 上使用
struct SomeStruct<T, U>
where <triat_bound>,
      <triat_bound>
{
    t:T,
    u:U
}
// 在 impl 上使用
impl<T, U> MapEntry<T, U>
where <triat_bound>,
      <triat_bound>
{
}
```

### 默认泛型类型参数

`trait` , `struct` , `enum`, `type` 上允许默认泛型

`impl` 和 `fn` 上不允许

```rust
<generic_identifier> [':' <trait_identifier>] ['=' <default_type>]
```

有默认的泛型类型参数, 必须在无默认的泛型类型参数之后

`fn` 不允许是一般情况下 `fn` 的泛型参数列表都通过参数和返回值类型来自动推断, 而不是手动填写. 如果实现默认泛型类型参数, 则会出现冲突

