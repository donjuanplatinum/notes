# 数论

## 同余Congrauence
取余运算我们定义为:

若 a * k + r = c

那么

$$
\boxed{
c \equiv r (mod a)
}
$$

也就是说: c - r可以被a整除

### 性质
同余算符的性质很重要. 

这个算符具有

- 自反性: $a \equiv a (mod m)$
- 对称性: $a \equiv b$ 那么有 $b \equiv a$
- 传递性: $a \equiv b$ 且 $b \equiv c$ 那么 $a \equiv c$

同时同余具有一些运算性质:

- : 

若 $a \equiv b (mod m) 且 $c \equiv d (mod m)$

那么 $OP(a,c) \equiv OP(b,d) (mod m)$

这里的OP可以是 加法,减法,乘法,乘方
