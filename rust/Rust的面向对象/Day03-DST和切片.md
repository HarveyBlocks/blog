# 动态尺寸类型

> **D**ynamically **S**ized **T**ype

大多数的类型都有一个在编译时就已知的固定尺寸，并实现了 trait Sized。

只有在运行时才知道尺寸的类型称为**动态尺寸类型**

例子有

- 切片 Slice
- trait 对象

此类类型只能在以下情况使用:

- 指向 DST 的指针类型尺寸是固定( Sized )的

  该指针类型是**固定尺寸类型**的指针的两倍, 因为不仅要存储地址位置, 还需要存储:

  - 指向切片的指针存储切片的元素的数量
  - 指向 trait 对象的指针存储了一个指向虚函数表的指针地址

- 当**类型参数列表**声明了 `?Sized` 类型约束时, DST 可以作为**类型实参**使用. 默认情况下, 任何**类型形参**都拥有 `Sized` 约束

- 可以为 DST 实现 trait。在 trait 定义中默认存在 `Self: ?Sized` 约束

- 结构体可以包含一个 DST 作为最后一个字段, 这使得该结构体也成为一个 DST



变量、函数参数、常量项和静态项必须是 Sized。

## 切片

数组的切片

```rust
let arr = [0, 1, 2, 3, 4, 5];
let slice: &[i32] = &arr[0..2];
println!("{}", slice.len()); // 2
println!("{}", slice[0]); // 0
println!("{}", slice[1]); // 1
```

集合的切片

```rust
let vec = vec![0, 1, 2, 3, 4, 5];
let slice: &[i32] = &vec[0..2];
println!("{}", slice.len()); // 2
println!("{}", slice[0]); // 0
println!("{}", slice[1]); // 1
```

### 字符串 str 和 字符串切片

Rust 中, 字符串字面量的类型就是 `&str`

```rust
let text: &str = "word";
```

`str` 字符串和 `String` 类型不同

`str` 是一个8-bit 无符号字节类型的切片

在 Rust 标准库中, `str` 上的方法会假定并确保其中规定数据是有效的 UTF-8, 因此建议 `str` 类型只处理 UTF-8 的文本

`str` 是一个**动态尺寸类型**, 所以它只能那个通过指针类型( `&str` )实例化

而 `&str` 可以通过切片字符串 `String` 获取

```rust
let string = String::from("012345");
let slice: &str = &string[1..3]; // 12
```

## trait 对象

由于 Trait 不能被初始化, 只能作为 struct 的实现规范. 所有的 Trait 在变量中都会落到 struct 上

而实现 Trait 的 struct 是无法确定的, 各种不同的 struct 都实现了 Trait

因此 Trait 对象是内存大小无法计算的