# Лекция 14

Фокус лекции - Profiling и Debugging инструменты.

Пример [unity_visuals](https://github.com/TrueHopolok/unity_visuals).

## План

1. Profiling

2. Debugging

## 1. Profiling

Profiler - инструмент позволяющий посмотреть как используются ресурсы компьютера во время игры.
С его помощью можно найти главные причины малого FPS и понять есть ли Bottleneck в производительности у CPU или GPU.

### 1.1. Stats

Начнём с базы - `Stats` окно. Позволяет увидеть FPS, время кадров и разницу между загруженостью CPU и GPU.
С этого обычно стоит начинать оптимизацию и стараться держаться желаемого фпс-а в течение всей разработки игры.

Однако иногда если игра по непонятным причинам тормозит может быть мало одного `Stats` окна для дебага.

### 1.2. Flame Graph

Вначале рассмотрим один термин - `Flame Graph`.
Это техника визуализации profiling-а путём отрисовывания стека вызовов в виде горизонтальных полос по виду похожих на огонь.

**Пример:**

```c#
using System;

namespace HelloWorld
{
  class Program
  {
    static void Extra()
    {
        Console.WriteLine("Hello from Extra!");
    }

    static void Main(string[] args)
    {
        for (int i = 0; i < 10; i++)
        {
            Console.WriteLine("Hello from Main!");
            Extra();
        }
    }
  }
}
```

Граф состоит из `Main` функции из которой вызывается `Extra` функция.
Получается как будто пилообразная кривая из горизонтальных полосок.

### 1.3. Profiler

Теперь наконец-то перейдём к Profiler-у. В окне `Stats` нажимаем `Open Profiler`.

Мы увидим страшное окно с большим кол-вом чего-то непонятного. Пугаться не стоит, стоит запустить игру.
Видно график использования CPU и GPU (тут надо полистать и посмотреть, что есть что в дефолтном режиме timeline).

Выберем какой-либо кадр на графике использования и нажмём `F`. У нас он выровняется.
Самое важное что необходимо знать:

- Main Thread: главный поток где вся игра и выполняется. Запуская в редакторе можно увидеть 2 главные полоски вызова:
  - PlayerLoop - время на обновления внутри игры - Update, FixedUpdate, LateUpdate.
  - EditorLoop - время на обновления редактора. Это время полностью убирается при запуске игры вне редактора (тут надо показать как подключить profiler к тест-билду).

- Render Thread: поток, который говорит видеокарте что надо ей делать.

По этим двум потокам можно понимать какой из компонент в игре больше загружается.
Если CPU - то Render Thread будет ждать. Если GPU - то наоборот.

| Marker                                 | Thread | Usually means                                                                   |
| -------------------------------------- | ------ | ------------------------------------------------------------------------------- |
| `Gfx.WaitForPresentOnGfxThread`        | Main   | Main is waiting for the render thread, so check what the render thread is doing |
| `Gfx.WaitForGfxCommandsFromMainThread` | Render | The render thread has nothing to do, so you're likely main thread bound         |
| `Gfx.PresentFrame`                     | Render | Waiting for the GPU to finish, or for VSync                                     |
| `WaitForTargetFPS`                     | Main   | Waiting for VSync or the `targetFrameRate` cap, so not a problem                |
| `WaitForJobGroupID`                    | Main   | Waiting for jobs on worker threads                                              |

---

Также отображать производительность можно и другими вариантами - `Hierarchy` например вместо Flame Graph-а показывает процентуально потраченное время в функциях в виде дерева вызовов.

## 2. Debugging

Profiling это по сути подвид дебага, только в сфере оптимизации. Иногда тяжело найти проблему / причину бага без дополнительных инструментов / методов.

### 2.1. Logs

Есть больше видов Log-ов чем просто `Debug.Log`.

- `Debug.Log`
- `Debug.LogWarning` и `Debug.LogError` - выводят лог, но другого цвета
- В `Console` кнопка `Error Pause` - останавливает игру при любой ошибке или вызове `Debug.LogError`
- В `Console` кнопка `Collapse` - объединяет одинаковые логи вместе

### 2.2. Drawings

Лучи `Raycast`, радиусы атак и зоны проверок не видны в игре. Их можно нарисовать в окне `Scene`:

```c#
// линия на 0.5 секунды, направление умножаем на длину
Debug.DrawRay(transform.position, Vector2.down * checkDistance, Color.red, 0.5f);

// фигура объекта, рисуется только когда он выбран
void OnDrawGizmosSelected()
{
    Gizmos.color = Color.yellow;
    Gizmos.DrawWireSphere(transform.position, attackRadius);
}
```

- `Debug.DrawRay` рисует линию, последний параметр - сколько она живёт (по умолчанию один кадр).
- `OnDrawGizmos` и `OnDrawGizmosSelected` рисуют фигуры и работают без запуска игры.
- В окне `Game` всё это видно только при включённой кнопке `Gizmos`, а в билде не отображается.

### 2.3. Inspector

Нажав на объект в окне `Scene` во время игры можно поменять значения `SerializeField` в объектах (изменения не сохранятся после остановки игры).

Можно также поменять Time.timeScale, либо с помощью скрипта (что было бы удобней если менять значение надо часто), либо через:

- `Edit -> Project Settings -> Time -> Time Scale`

## Итого

По итогу дети должны были научиться:

- Что такое Flame Graph
- Как пользоваться Profiler-ом
- Узнать несколько полезных техник для дебага
