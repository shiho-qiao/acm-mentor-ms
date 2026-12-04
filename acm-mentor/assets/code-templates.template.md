---
title: 代码模板库
type: code-templates
last_updated: {{YYYY-MM-DD}}
---

# 代码模板库

> 按语言分组维护；每个模板必须标注用途、复杂度与关联算法。新模板必须先通过样例验证再收录。
> 默认语言为 `rust`；切换语言时新增对应分组，不覆盖已有分组。

## Rust

### 快速输入

- 用途：一次性读入全部输入，按空白切分。
- 复杂度：时间与空间均为输入规模的线性。
- 关联算法：通用。

```rust
use std::io::{self, Read, Write};

fn main() {
    let mut input = String::new();
    io::stdin().read_to_string(&mut input).unwrap();
    let mut it = input.split_ascii_whitespace();
    let n: usize = it.next().unwrap().parse().unwrap();
    let a: Vec<i64> = (0..n).map(|_| it.next().unwrap().parse().unwrap()).collect();
    let sum: i64 = a.iter().sum();
    let mut out = io::BufWriter::new(io::stdout());
    writeln!(out, "{}", sum).unwrap();
}
```

### 最大公约数

- 用途：求两个非负整数的最大公约数。
- 复杂度：时间 O(log min(a, b))，空间 O(log min(a, b)) 的递归栈。
- 关联算法：[[最大公约数]]。

```rust
pub fn gcd(a: u64, b: u64) -> u64 {
    if b == 0 { a } else { gcd(b, a % b) }
}
```

### 快速幂取模

- 用途：求 base 的 exp 次幂对 modulus 取模；中间用 `u128` 防止溢出。
- 复杂度：时间 O(log exp)，空间 O(1)。
- 关联算法：[[快速幂]]。

```rust
pub fn mod_pow(mut base: u64, mut exp: u64, modulus: u64) -> u64 {
    let mut result = 1 % modulus;
    base %= modulus;
    while exp > 0 {
        if exp & 1 == 1 {
            result = (result as u128 * base as u128 % modulus as u128) as u64;
        }
        base = (base as u128 * base as u128 % modulus as u128) as u64;
        exp >>= 1;
    }
    result
}
```

### 并查集

- 用途：维护集合合并与连通性查询；带路径压缩与按大小合并。
- 复杂度：单次操作均摊接近 O(1)，空间 O(n)。
- 关联算法：[[并查集]]。

```rust
pub struct Dsu {
    parent: Vec<usize>,
    size: Vec<usize>,
}

impl Dsu {
    pub fn new(n: usize) -> Self {
        Dsu { parent: (0..n).collect(), size: vec![1; n] }
    }

    pub fn find(&mut self, x: usize) -> usize {
        let mut root = x;
        while self.parent[root] != root {
            root = self.parent[root];
        }
        let mut cur = x;
        while self.parent[cur] != root {
            let next = self.parent[cur];
            self.parent[cur] = root;
            cur = next;
        }
        root
    }

    pub fn union(&mut self, a: usize, b: usize) -> bool {
        let (mut a, mut b) = (self.find(a), self.find(b));
        if a == b {
            return false;
        }
        if self.size[a] < self.size[b] {
            std::mem::swap(&mut a, &mut b);
        }
        self.parent[b] = a;
        self.size[a] += self.size[b];
        true
    }
}
```

## {{其他语言}}

### {{模板名}}

- 用途：{{}}
- 复杂度：{{}}
- 关联算法：[[{{算法笔记名}}]]。
- 验证：{{已验证 / 待验证}}。

```{{language}}
{{模板代码}}
```
