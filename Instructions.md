
# Boucle

## for

L'instruction for est utilisée pour récupérer chaque élément d'un objet.  
L'élément récupérer change suivant le type de l'objet :  

### txt

Si le type est un [txt]() alors la boucle va récupérer chaque caractère de l'objet. Les éléments seront de type [txt]().

```
for caractère in "patatie" [
    print{caractère}
]
```

### table

Si le type est un [table]() alors la boucle va récupérer chaque caractère de l'objet. Les éléments seront de type [txt]().

```
for caractère in "patatie" [
    print{caractère}
]
```

### interval

Si le type est un [inteval]() alors la boucle va récupérer chaque caractère de l'objet. Les éléments seront de type [txt]().

```
for caractère in "patatie" [
    print{caractère}
]
```

## repeat

Répète plusieurs fois le code.

```
repeat 20 [
    print{"a"}
]
```

## while

Répète le code tant que la condition est vrai.

```
while 3 == 3 [
    print{"a"}
]
```

## break

Interrompt une boucle.

```
for a in {4, 2, 7, 5} [
    if a == 7 [
        break
    ]
]
```

# Condition

## if

```
if 5 == 5 [
    print{'oui'}
] 
```

## elif 
```
if 5 == 5 [
    print{'oui'}
] 
elif 4 > 3 [
    print{"pouf"}
]
```

## else

```
if 5 == 5 [
    print{'oui'}
]
elif 4 > 3 [
    print{"pouf"}
]
else [
    print{"paf"}
]
```

# Autre

## local

```
a = 5

@'cuik' [a = 234]

cuik{}

print{'a:', a} // a: 234 //
```
```
a = 5

@'cuik' [local a = 234]

cuik{}

print{'a:', a} // a: 5 //
```

## return

```
@'cuik' [765]

print{cuik{}} // <objet cuik> //
```
```
@'cuik' [return 765]

print{cuik{}} // 765 //
```

## try/except

```
try pomme = "3" + 4
except [
    pomme = 6
]
```