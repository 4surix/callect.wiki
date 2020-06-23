### bool__

```js
@'example' self {value} [
    self.value = value
    self.bool__ = @ self parent [return parent.value]
    return self
]

obj = example{1}

!obj == 0
!!obj == 1
```

### ega__

```js
@'example' self {value} [
    self.value = value
    self.ega__ = @ self parent {arg} [return parent.value == arg]
    return self
]

obj = example{3}

obj == 3 
```

### inf__

```js
@'example' self {value} [
    self.value = value
    self.inf__ = @ self parent {arg} [return parent.value < arg]
    return self
]

obj = example{2}

obj < 3 
```

### inf_ega__

```js
@'example' self {value} [
    self.value = value
    self.inf_ega__ = @ self parent {arg} [return parent.value <= arg]
    return self
]

obj = example{3}

obj <= 3 
```

### sup__

```js
@'example' self {value} [
    self.value = value
    self.sup__ = @ self parent {arg} [return parent.value > arg]
    return self
]

obj = example{4}

obj > 3 
```

### sup_ega__

```js
@'example' self {value} [
    self.value = value
    self.sup_ega__ = @ self parent {arg} [return parent.value >= arg]
    return self
]

obj = example{4}

obj >= 3 
```

### in__

```js
@'example' self {value} [
    self.value = value
    self.in__ = @ self parent {arg} [return parent.value in arg]
    return self
]

obj = example{4}

obj in {1, 2, 3, 4}
```

### popin__

```js
@'example' self {value} [
    self.value = value
    self.popin__ = @ self parent {arg} [return parent.value popin arg]
    return self
]

obj = example{4}

obj popin {3, 4}
```

### remin__

```js
@'example' self {value} [
    self.value = value
    self.remin__ = @ self parent {arg} [return parent.value remin arg]
    return self
]

obj = example{3}

obj remin {3, 4} 
```

### add__

```js
@'example' self {value} [
    self.value = value
    self.add__ = @ self parent {arg} [return parent.value + arg]
    return self
]

obj = example{2}

obj + 3 
```

### sub__

```js
@'example' self {value} [
    self.value = value
    self.sub__ = self parent {arg} [return parent.value - arg]
    return self
]

obj = example{2}

obj - 3 
```

### mul__

```js
@'example' self {value} [
    self.value = value
    self.mul__ = @ self parent {arg} [return parent.value * arg]
    return self
]

obj = example{2}

obj * 3 
```

### div__

```js
@'example' self {value} [
    self.value = value
    self.div__ = @ self parent {arg} [return parent.value / arg]
    return self
]

obj = example{2}

obj / 3 
```

### mod__

```js
@'example' self {value} [
    self.value = value
    self.mod__ = @ self parent {arg} [return parent.value % arg]
    return self
]

obj = example{2}

obj % 3 
```

### exp__

```js
@'example' self {value} [
    self.value = value
    self.exp__ = @ self parent {arg} [return parent.value ^ arg]
    return self
]

obj = example{2}

obj ^ 3 
```

### rac__

```js
@'example' self {value} [
    self.value = value
    self.rac__ = @ self parent {arg} [return parent.value V arg]
    return self
]

obj = example{2}

obj V 3 
```

### call__

```js
@'example' self {value} [
    self.value = value
    self.call__ = @ self parent {} [return parent.value]
    return self
]

obj = example{'pouet'}

obj{}
```