### bool__

```js
@'example' self {
    value

    @'bool__' self parent [return parent.value]
} [
    self.value = value
]

obj = example{1}

!obj == 0
!!obj == 1
```

### ega__

```js
@'example' self {
    value

    @'ega__' self parent {arg} [return parent.value == arg]
} [
    self.value = value
]

obj = example{3}

obj == 3 
```

### inf__

```js
@'example' self {
    value

    @'inf__' self parent {arg} [return parent.value < arg]
} [
    self.value = value
]

obj = example{2}

obj < 3 
```

### inf_ega__

```js
@'example' self {
    value

    @'inf_ega__' self parent {arg} [return parent.value <= arg]
} [
    self.value = value
]

obj = example{3}

obj <= 3 
```

### sup__

```js
@'example' self {
    value

    @'sup__' self parent {arg} [return parent.value >= arg]
} [
    self.value = value
]

obj = example{4}

obj > 3 
```

### sup_ega__

```js
@'example' self {
    value

    @'sup_ega__' self parent {arg} [return parent.value >= arg]
} [
    self.value = value
]

obj = example{4}

obj >= 3 
```

### in__

```js
@'example' self {
    value

    @'in__' self parent {arg} [return parent.value in arg]
} [
    self.value = value
]

obj = example{4}

obj in {1, 2, 3, 4}
```

### popin__

```js
@'example' self {
    value

    @'popin__' self parent {arg} [return parent.value popin arg]
} [
    self.value = value
]

obj = example{4}

obj popin {3, 4}
```

### remin__

```js
@'example' self {
    value

    @'remin__' self parent {arg} [return parent.value remin arg]
} [
    self.value = value
]

obj = example{3}

obj remin {3, 4} 
```

### add__

```js
@'example' self {
    value

    @'add__' self parent {arg} [return parent.value + arg]
} [
    self.value = value
]

obj = example{2}

obj + 3 
```

### sub__

```js
@'example' self {
    value

    @'sub__' self parent {arg} [return parent.value - arg]
} [
    self.value = value
]

obj = example{2}

obj - 3 
```

### mul__

```js
@'example' self {
    value

    @'mul__' self parent {arg} [return parent.value * arg]
} [
    self.value = value
]

obj = example{2}

obj * 3 
```

### div__

```js
@'example' self {
    value

    @'div__' self parent {arg} [return parent.value / arg]
} [
    self.value = value
]

obj = example{2}

obj / 3 
```

### mod__

```js
@'example' self {
    value

    @'mod__' self parent {arg} [return parent.value % arg]
} [
    self.value = value
]

obj = example{2}

obj % 3 
```

### exp__

```js
@'example' self {
    value

    @'exp__' self parent {arg} [return parent.value ^ arg]
} [
    self.value = value
]

obj = example{2}

obj ^ 3 
```

### rac__

```js
@'example' self {
    value

    @'rac__' self parent {arg} [return parent.value V arg]
} [
    self.value = value
]

obj = example{2}

obj V 3 
```

### call__

```js
@'example' self {
    value

    @'call__' self parent [return parent.value]
} [
    self.value = value
]

obj = example{'pouet'}

obj{}
```