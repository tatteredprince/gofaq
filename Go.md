# Общие вопросы Go

Знать "на зубок" модули
[`builtin`](https://pkg.go.dev/builtin)
[`cmp`](https://pkg.go.dev/cmp)
[`context`](https://pkg.go.dev/context)
[`errors`](https://pkg.go.dev/errors)
[`fmt`](https://pkg.go.dev/fmt)
[`iter`](https://pkg.go.dev/iter)
[`maps`](https://pkg.go.dev/maps)
[`math`](https://pkg.go.dev/math)
[`math/rand`](https://pkg.go.dev/math/rand)
[`net`](https://pkg.go.dev/net)
[`net/http`](https://pkg.go.dev/net/http)
[`net/url`](https://pkg.go.dev/net/url)
[`reflect`](https://pkg.go.dev/reflect)
[`regexp`](https://pkg.go.dev/regexp)
[`runtime`](https://pkg.go.dev/runtime)
[`slices`](https://pkg.go.dev/slices)
[`strconv`](https://pkg.go.dev/strconv)
[`strings`](https://pkg.go.dev/strings)
[`sync`](https://pkg.go.dev/sync)
[`sync/atomic`](https://pkg.go.dev/sync/atomic)
[`sync/errgroup`](https://pkg.go.dev/golang.org/x/sync/errgroup)
[`time`](https://pkg.go.dev/time)
[`unsafe`](https://pkg.go.dev/unsafe)\
\
Какие достоинства и недостатки `Go` знаете? Почему `Go` не подходит для встраиваемых систем?\
\
В `Go` есть поддержка ООП? Встраивание является наследованием? Использование интерфейсов обеспечивает полиморфизм? Как инкапсулировать функции, методы и переменные в модулях?\
\
На каком языке написан компилятор `Go`?\
\
`Go` интерпретируемый или компилируемый язык?\
\
`Go` императивный или декларативный язык?\
\
Какая функция в каком пакете является точкой входа программы в `Go`?\
\
В чем отличия сборки и исполнения в `Go` от, например, `C` и `Java`?\
\
Как в `Go` решаются зависимости? Как происходят статическое и динамическое связывания?\
\
Какие средства обобщенного программирования существуют в `Go`?\
\
Зачем в `Go` заключают куски кода в фигурные скобки?\
\
Как в `Go` использовать переменные, константы, функции, структуры, поля объектов и интерфейсы одного пакета в другом?\
\
Как в `Go` получить доступ к полю объекта начинающейся со строчной буквы?\
\
Что такое сериализация и когда она используется?\
\
Какие недостатки стандартного логгера знаете?\
\
Какие линтеры для `Go` знаете?\
\
Для чего используются переменные окружения `GO` и `GODEBUG`?\
\
Что такое `router` и `middleware` в `Go`?\
\
Почему создатели `Go` отказались от обработки исключений в пользу паник?\
\
Для чего нужно условие `default` в `select`?\
\
Когда итератор `range` создает копии?\
\
Переменные в `Go` передаются в функции по ссылке или по значению?\
\
Почему не рекомендуется использовать клиент по умолчанию `http.DefaultClient`? Что насчет роутера по умолчанию `http.DefaultServeMux`?\
\
Какие базовые типы данных в `Go` знаете?\
\
Можно ли в `Go` преобразовать (привести) переменную одного типа в переменную другого типа?\
\
Как в `Go` округлить переменную вещественного типа до определенного знака после запятой?\
\
Как создать литералы слайсов, `map` и структур?\
\
У каких типов данных значение по умолчанию `nil`?\
\
Преимущества и недостатки `ORM`. Какие `ORM` библиотеки в `Go` знаете?

<details open>
  <summary><h3>Что выведет код?</h3></summary>

```go
const name = "John"
f := func(v *string) string {
  if v == nil {
    return ""
  }
  return *v
}
fmt.Println(f(nil), f(&name))
```

```go
const (
  a = 1
  b = 1.0
)
fmt.Println(a == b)
```

```go
const (
  a int32   = 1
  b float64 = 1.0
)
fmt.Println(a == b)
```

```go
const (
  a int32 = 1
  b int64 = 1
)
fmt.Println(a == b)
```

```go
var (
  a int32 = 1
  b int64 = 1
)
fmt.Println(a == b)
```

</details>
