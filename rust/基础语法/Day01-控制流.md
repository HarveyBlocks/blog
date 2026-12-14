# 控制流

## 顺序

代码块

```rust
{
    <statement_list>
}
```

代码块可以有返回值

在最后一行不加`;` 符号即可表示这个代码块的返回值 

```rust
let x = {
	let x = 1;
    x * 2
};
```

可以使用break+label跨越嵌套代码块

```rust
'blk: {
    {
        break 'blk;
    }
    println!("1"); // 被跳过不输出
};
println!("2");
```



可以用label跨越嵌套代码块返回

```rust
let x = 'blk: {
    if true {
        break 'blk 1;
    }
    12
};
```



## 分支

### if

```rust
if <condition> {
    <statement_list>
}
```

if-else

```rust
if <condition> {
    <statement_list>
} else {
    <statement_list>
}
```

if-elseif-else

```rust
if <condition> {
    <statement_list>
} else if <condition> {
    <statement_list>
} else {
    <statement_list>
}
```

if 分支结构的花括号不能省略

带有 else 的 if 分支都可以有返回值, 每个分支的返回值类型要求相等

```rust
let result1 = if <condition> { result1 } else { result2 };
let result2 = if <condition> { 
	statements1;
    result1 
} else { 
    statements1;
    result2 
};
```

rust 的 if 分支 condition 只支持 bool 表达式

### match

```rust
[let identifier = ] match <variable> {
    <const_value> => <expr|block>,
    [<const_value> => <expr|block>,]+
    [<variable_identifier> => <expr|block>]?
}
```



```rust
let result = match num {
    1 => 1,
    2 => 12,
    3 => 123,
    4 => {println!("print 1234"); 1234},
    5 => 12345,
    other_condition => 123456,
} * 32;
```

match 的分支选项只能是常量/枚举常量

**match 必须是穷尽的**, 否则编译不通过

可以在match的任意分支中使用某个标识符 `other_condition`, 来匹配剩下的情况

- 如果这个变量不在后面的代码块使用, 一般使用通配符 `_` 来替代这个标识符, 可以避免编译器警告变量未使用
- 一般这个通配的分支放在所有分支之后

match 在**穷尽**后可以有返回值, 即每个分支的值. 每个值的类型必须相同

match 可以是代码块, 也要求返回值类型相同(或都不使用返回值)

### if let

最后一个通配符变量为 `_` (即不使用)的 match 可以转换成 if let

```rust
[let identifier = ] match <variable> {
    <const_value> => <expr|block>,
    [<const_value> => <expr|block>,]+
    [_ => <expr|block>]?
}
```

可以转换成

```rust
[let identifier = ] if let <const_value> = <variable> {
    <statement_list>
} [ else if let <const_value> = <variable> {
	<statement_list>
}...] else {
	<statement_list>
}
```

例如

```rust
if let 1 = num {
    println!("num is 1");
} else if let 2 = num {
    println!("num is 2");
} else if let 3 = num {
    println!("num is 3");
} else if let 4 = num {
    println!("num is 4");
} else if let 5 = num {
    println!("num is 5");
} else {
    println!("num is other");
}
```





## 循环

### loop

无条件循环

```rust
loop {
    println!("print forever");
}
```

可以使用break+label跨嵌套循环退出

```rust
let mut o = 0;
'counting_up: loop {
    let mut i = 10;
    loop {
        if i == 0 {
            break;
        }
        if o == 5 {
            break 'counting_up;
        }
        i -= 1;
    }
    o += 1;
};
```

loop是唯一能够返回值的循环结构

```rust
let mut o = 0;
let result = 'counting_up: loop {
    let mut i = 10;
    loop {
        if i == 0 {
            break;
        }
        if o == 5 {
            break 'counting_up o * 10 + i;
        }
        i -= 1;
    }
    o += 1;
};
```

### while 条件循环

```rust
while <condition> {
    <statement_list>
}
```

### for-in

往往用于遍历数组或集合

元组不能被遍历, 因为一般认为元组是成员类型不同的集合

```rust
for <variable> in <iterable> {
    <statement_list>
}
```



## 模式匹配

本章节中的 `if let` 和 `match` 是模式匹配的一部分

具体详见 [模式匹配](../集合与函数式/Day03-模式匹配)