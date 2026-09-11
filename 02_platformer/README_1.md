# Лекция 2

Делаем 2D Platformer. Знакомимся с физикой движка и написанием сложного multi-state контроллера персонажа с анимациями и камерой.

## Темы Урока

1. Создаём и настраиваем проект

2. Создаём игрока

3. Unity Physics

## 1. Создаём и настраиваем проект

1. Открываем Unity Hub и создаём Universal 2D проект.
2. Такие файлы как `UniversalRP`, `InputSystem_Actions` и т.д. переносим в директорию `Settings`
3. Переименовываем файл `InputSystemActions` в `InputControls` как мы делали на прошлом занятие.
4. Генерируем класс `InputControls` для последующей работы с ним.
5. В директории `Assets` добавляем ещё 2 директории - `Prefabs` и `Scripts` для prefab-ов и исходного кода соответсвено.

## 2. Создаём игрока

### 2.1. Создание игрока и наполнение его компонентами

Всё что может быть переиспользованно много раз сохраняем как prefab.
Игрок хоть и является единственным на сцене, но его можно переиспользовать на множества сценах, поэтому тоже делаем его как prefab.

1. В `Prefabs` директории создаём `RMB -> Create -> Scenes -> Prefab`.
2. Добавляем ему `Sprite Renderer`. В нём в поле `Sprite` выбираем `Square` (если его не видно, то отметьте галочку для просмотра встроенных спрайтов).
3. Добавляем ему `RigidBody2D` и `BoxCollider2D`, а также устанавливаем `Freeze rotation Z axis` как `true` у `RigidBody2D`. Пояснения в след. секциях.

Далее добавим его на главную сцену. Если запустить сцену, то заметим что игрок появляется, но падает бесконечно. Добавим пол, чтобы предотвратить это - `Scene Hierarchy -> RMB -> 2D objects -> Physics -> Static Object`.

Если сейчас запустить игру, то игрок не будет проваливатся на сквозь, но можно заметить, что он как будто левитирует над полом. Это связано с оптимизацией, которую делает движок. Для более быстрых расчётов, движок считает значения с offset-ом.

Есть 2 варианта исправить это поведение:

1. Уменьшить offset - `Edit -> Project Settings -> Physics 2D -> Default Collision Offset`.
2. Уменьшить хитбоксы так, чтобы они были не много внутри объекта.

Я предлагаю использовать 1ый вариант. После его применения проблема разрешается и мы готовы приступать к следующему шагу.

### 2.2. Обзор на систему ввода в движке

В этой секции фокусируемся на том, как точно работает `InputSystem_Actions` или по-другому - новая система ввода Unity.

Мы переименовали эту систему как `InputControls` для удобства. Как с ней работать?
Система обновляется и получает значения каждый кадр (обычный `Update`, а не `FixedUpdate`).

Это создаёт небольший трудности, так как ввод нам надо получать из `Update`, а потом применять его к физике в `FixedUpdate`.
Решение есть и для каждого типа ввода он разный.

Есть 2 типа ввода:

- Discrete input (дискретный ввод) - одно нажатие кнопки равносильно одному действию. Например прыжок.
- Analog input (продолжительный ввод) - ввод считывается всё время. Например стик на джойстике для движение персонажа может быть от -1 до 1 значений, где -1 это лево, а 1 это право.

### 2.3. Аналоговый ввод

Аналоговый ввод не требует специальной обработки. Так как нас интересует текущее состояние ввода, мы можем ничего не делать в `Update` методе и напрямую прочитать значение.

Делается это так:

```c#
InputControls controls;
InputAction moveAction;

void Awake()
{
    controls = new InputControls();
    controls.Enable();
    moveAction = controls.Player.Move;
}

void FixedUpdate()
{
    moveAction.ReadValue<Vector2>(); // возвращает вектор для WASD ввода
}
```

В эту же категорию относится также текущее значение дискретного ввода. Проще говоря - нажата ли кнопка прыжка или нет в этот момент.

### 2.4. Дискретный ввод

Дискретный ввод чуть сложнее. Мы обрабатываем и сохраняем события в `Update`, после чего читаем и обнуляем ввод в `FixedUpdate`.

Делается это так:

```c#
InputControls controls;
InputAction jumpAction;
bool jumpJustPressed = false;
bool jumpJustReleased = false;

void Awake()
{
    controls = new InputControls();
    controls.Enable();
    jumpAction = controls.Player.Jump;
}

void Update()
{
    jumpJustPressed = jumpJustPressed || jumpAction.wasPressedThisFrame();
    jumpJustReleased = jumpJustReleased || jumpAction.wasReleasedThisFrame();
}

void FixedUpdate()
{
    // use jumpJustPressed and jumpJustReleased
    jumpJustPressed = false;
    jumpJustReleased = false;
}
```

### 2.5. Простая версия кода игрока

Зная теперь как обрабатывать ввод можно написать простой контроллер игрока.

```c#
using UnityEngine;
using UnityEngine.InputSystem;

public class PlayerMovement : MonoBehaviour
{
    InputControls controls;
    InputAction jumpAction;
    InputAction moveAction;
    Rigidbody2D body;
    bool isGrounded;
    bool jumpJustPressed = false;
    bool jumpJustReleased = false;
    [SerializeField] float jumpForce = 15f;
    [SerializeField] float gravityForce = 25f;
    [SerializeField] float horizontalVelocity = 10f;

    void Awake()
    {
        controls = new InputControls();
        // can be skipped, since OnEnable() is also called right after Awake()
        // but calling it twice won't do any harm
        controls.Enable();
        jumpAction = controls.Player.Jump;
        moveAction = controls.Player.Move;
        body = GetComponent<Rigidbody2D>();
        // disable natural gravity, since we will control it manually
        body.gravityScale = 0f;
    }

    void Update()
    {
        jumpJustPressed = jumpJustPressed || jumpAction.WasPressedThisFrame();
    }

    void FixedUpdate()
    {
        HandleVerticalMovement();
        HandleHorizontalMovement();
    }

    void HandleVerticalMovement()
    {
        // Jump if button was pressed
        if (jumpJustPressed)
        {
            body.linearVelocityY = jumpForce;
        }

        // Apply gravity
        body.linearVelocityY -= gravityForce * Time.fixedDeltaTime;

        // Reset jump button in any case
        jumpJustPressed = false;
    }

    void HandleHorizontalMovement()
    {
        float direction = moveAction.ReadValue<Vector2>().x;
        body.linearVelocityX = direction * horizontalVelocity;
    }

    void OnEnable()
    {
        controls.Enable();
    }

    void OnDisable()
    {
        controls.Disable();
    }

    void OnDestroy()
    {
        controls.Dispose();
    }
}
```

Заметим, что он может прыгать постоянно, даже в воздухе.
Но перед тем, как мы попытаемся это исправить, поговорим о том, как работает физика в движке Unity.

## 3. Unity Physics

Рассматривать мы будем 2D движок, однако все правила 2D переносятся и в 3D.

Начнём с базовых компонентов движка физики:

- Collider2D - хитбоксы по простому. Фигуры, которые участвуют в расчёте коллизий.
  - BoxCollider2D and other types
  - Not trigger / Is trigger
- RigidBody2D - все объекты, которые могут двигаться - являются объектами RigidBody.
  - Dynamic
  - Kinematic
  - Static
- Physics Layers - кто с чем может контактировать и сталкиваться.
- Joints2D - используются для соединения нескольких коллайдеров вместе и для достижения связок как у людей. На этом семестре мы пропустим эту часть, так как в 2D Joints используются крайне редко.
- Physics2D.Raycast - кажется страшным понятием, однако очень полезная вещь, позволяющая искать коллизии на линии.

Теперь пройдёмся по каждому пункту отдельно и рассмотрим как он поможет в разработке платформера.

### 3.1. Collider2D

Коллайдер это по простому хитбокс. Это фигура которая как раз таки и участвует в расчётах коллизий.

Есть несколько типов коллайдеров, каждый из которых различается формой:

- `BoxCollider2D` - прямоугольник (наиболее используемый коллайдер)
- `CircleCollider2D` - круг (самый лёгкий коллайдер для расчётов)
- `PolygonCollider2D` - произвольный многоугольник (можно сделать любую форму, за потерю производительности)

Можно совмещать несколько коллайдеров вместе, для того, чтобы получать уникальные фигуры.

Также коллайдеры различаются тем, являются ли они триггерами или нет.
Нагляднее всего можно увидеть разницу при столкновениях:

- `Non-trigger and non-trigger` - объекты сталкиваются и вызываются в обоих объектах `OnCollissionEnter/Stay/Exit`.
- `Trigger and anything else` - объекты проходят на сквозь и вызваются в обоих объектах `OnTriggerEnter/Stay/Exit`.

### 3.2. RigidBody2D

В переводе это `Твёрдое тело`. Идея, что объекты подчинаются базовым законом физике, а именно имеют скорость и на них могут повлиять внешние силы например гравитация.

RigidBody2D различается тремя видами:

- `Dynamic` - обычное тело, которое симулирует массу, поведение под силами и гравитацию. Большая часть вещей уже встроенна и реализована за нас, что позволяет минимально задумываться о реализации каких либо поведений. Именно поэтому игрок у нас `Dynamic` - мы берём контроль над движением вручную, но оставляем движку обработку коллизий.
- `Kinematic` - минимальная база для тела. На практике используется редко. Имеет по сути только скорость. Используется для полного мануального контроля. Важно также, что коллизии с `Static` и `Dynamic` объектами изначально не работают как и движение объекты автоматически не происходит.
- `Static` - статичное тело. Не может двигаться. Важное примечание, что объекты, которые не имеют `RigidBody2D` компонента автоматически становятся `Static` типом.

### 3.3. Physics Layers

Работают крайне просто.

1. Сверху в инспекторе каждого объекта есть параметр `Layer` - слой. Параметр означает, на каком слою находится коллайдеры объекта. Сам слой это один бит. Всего слоёв может быть 32 как битов в int-е.
2. Для добавления нового слоя - `Edit -> Project Settings -> Tags and Layers` или в инспекторе объекта при выборе слоя нажать `Add Layer...`.
3. Теперь самое важное понятие, что с чем сталкивается. Это можно настроить послойно - `Edit -> Project Settings -> Physics2D -> Layer Collission Matrix`.
4. Также можно добавить исключения в самом коллайдере.
   - `Include Layers` - какие слои точно надо рассмотреть вне зависимости от матрицы слоёв.
   - `Exclude Layers` - какие слои точно надо игнорировать вне зависимости от матрицы слоёв.
   - `Layer Override Priority` - если два объекта имеют конфликтующие `overrides`, то объект с большим приоритетом будет использоваться за основу. В случае одинакового приоритета объект будет выбран фактически случайно.

### 3.4. Physics2D.Raycast

// todo

## Итого

На этом 1ую часть лекции можно закончить.
По итогу дети должны были научится:

- Использовать `InputSystem_Actions`.
- Написать базовый скрипт Игрока.
- Понять как работает движок физики в Unity.

## Небольшая практика

Тут советую дать не много времени от теории для того, чтобы студенты наспавнили разные объекты на сцене и поигрались таким образом с движком. Например:

- Создать объект триггер, который при детеке игрока выводит `Hello`.
- Понять слои у Игрока и триггера на новые слои и убедится, что их коллизия включена в матрице слоёв.
- Добавить несколько `Dynamic RigidBody2D` объектов разной формы и попробовать их подвигать с помощью игрока. Дать попробовать поменять массу у каждого из объекта.

После этого можно продолжить 2ую часть лекции с решением бесконечного прыжка, добавлением анимаций и рассмотром как работает камеры.
