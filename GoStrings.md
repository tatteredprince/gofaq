# Строки в Go

Составляющие структуры `string`.\
\
Что собой представляет тип данных `rune`?\
\
Что вернет `len()` с аргументом типа `string`? А `rune`?\
\
Как прочитать посимвольно строку типа `rune`?

<details open>
  <summary><h2>Что выведет код?</h2></summary>

```go
str := "Hello, world!"
fmt.Println(str[0]) 
str[0] = "R"            // в Go можно менять строки?
fmt.Println(str)
```

```go
str := "Hello, 世界"
fmt.Println(len(str))
for i, c := range str {
  fmt.Printf("index %d character %c\n", i, c)
}
```

```go
str := "Hello, 世界"
chars := make([]byte, len(str))  // chars := []byte(str)
fmt.Println(copy(chars, str))
for i, c := range chars {
  fmt.Printf("index %d character %c\n", i, c)
}
```

```go
strEn, strRu, strCn := "John", "Маша", "傑基"
fmt.Println(len(strEn), len(strRu), len(strCn))
fmt.Println(strEn[:3], strRu[:3])
for i, el := range strRu {
  fmt.Println(i, el)
}
for i := 0; i < len(strRu); i++ {
  fmt.Println(strRu[i])
}
```

</details>
