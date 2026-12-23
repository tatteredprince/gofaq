# Функции в Go

Знать как работают "под капотом" функции `append()`, `len()`, `cap()`, `clear()`, `copy()` и `delete()`. И уметь их применять на практике.\
\
Функции в `Go` считаются типами?\
\
Функции и методы в `Go` как типы данных адресумы?\
\
Возвращаемые значения функций в `Go` адресуемы?\
\
Как в `Go` реализована поддержка замыканий?\
\
Для чего в `Go` используется инструкция `defer`?\
\
Когда отрабатывает отложенная функция?\
\
Какой порядок вызова отложенных функций?\
\
Чем чревато множественное использование отложенных функций?\
\
Может ли отложенная функция отработать после паники?\
\
В каких случаях может не отработать отложенная функция?\
\
Опишите принцип работы функций `panic()` и `recover()`.\
\
В чем отличия `panic("error")` от `log.Fatal("error")`?\
\
В каком случае для `generic` функций не нужно указывать тип?\
\
Как в `Go` создать метод к существующему типу из другого пакета?

<details open>
  <summary><h3>Что выведет код?</h3></summary>

```go
var f = func() int {
	fmt.Println("f()")
	return 0
}()

func init() {
	fmt.Println("init()")
}

func main() {
	fmt.Println("main()")
}
```

```go
f1 := time.Now
t := f1()
f2 := &t.Day
d := f2()
fmt.Println(t, d)
```

```go
f := func() [3]int {
	return [3]int{1, 2, 10}
}
f()[2] = 3
f() = [3]int{1, 2, 3}
```

```go
f := func() []int {
	return []int{1, 2, 10}
}
f()[2] = 3
f()[:] = []int{1, 2, 3}
```

```go
f1 := func() []int {
	return []int{1, 2, 3}
}
f2 := func() [3]int {
	return [3]int{1, 2, 3}
}
s1, s2 := f1()[:], f2()[:]
fmt.Println(s1, s2)
```

```go
f := func() map[string]int {
	return map[string]int{"one": 1, "two": 2, "three": 10}
}
f()["three"] = 3
f() = map[string]int{"one": 1, "two": 2, "three": 3}
```

```go
type User struct {
	Name string
}

func (u User) GetUser() User {
	return u
}

func (u *User) GetUserPtr() *User {
	return u
}
func main() {
	u1, u2 := User{"John"}, User{"Alexander"}
	u1.GetUser().Name = "Taylor"
	u2.GetUserPtr().Name = "James"
	fmt.Println(u1, u2)
}
```

```go
type Int int

func (i Int) incByVal() { i += 1 }

func (i *Int) incByAddr() { *i += 1 }

func main() {
	x := Int(1)
	y := &x
	x.incByVal()
	y.incByVal()
	fmt.Println(x)
	x.incByAddr()
	y.incByAddr()
	fmt.Println(x)
}
```

```go
var i, v int
f := func() {
  i++
  fmt.Printf("Defer #%d: %d\n", i, v)
}
v++
defer f()
v++
defer f()
v++
defer f()
```

```go
f := func(str string) { fmt.Printf("Defer %s\n", str) }
defer f("one")
defer f("two")
defer f("three")
```

```go
defer fmt.Println("Deferred one")
defer fmt.Println("Deferred two")
fmt.Println("Starting")
go func() {
  panic("golang is dead")
}()
fmt.Println("Ending")
```

```go
defer fmt.Println("Deferred one")
defer func() {
  if r := recover(); r != nil {
    fmt.Println("Recovered from panic, message:", r)
  } else {
    fmt.Println("Recovered from panic")
  }
}()
defer fmt.Println("Deferred two")
fmt.Println("Starting")
go func() {
  panic("golang is dead")
}()
fmt.Println("Ending")
```

```go
defer fmt.Println("Deferred one")
defer fmt.Println("Deferred two")
fmt.Println("Starting")
go func() {
  defer func() {
    if r := recover(); r != nil {
      fmt.Println("Recovered from panic, message:", r)
    } else {
      fmt.Println("Recovered from panic")
    }
  }()
  panic("golang is dead")
}()
fmt.Println("Ending")
```

```go
defer fmt.Println("Deferred one")
defer func() {
  if r := recover(); r != nil {
    fmt.Println("Recovered from panic, message:", r)
  } else {
    fmt.Println("Recovered from panic")
  }
}()
defer fmt.Println("Deferred two")
fmt.Println("Starting")
panic("golang is dead")
fmt.Println("Ending")
```

```go
defer fmt.Println("run defer")
fmt.Println("start")
os.Exit(1)
fmt.Println("end")
```

</details>
