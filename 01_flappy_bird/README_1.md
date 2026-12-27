# Лекция 1 - 1

Делаем Flappy Bird, знакомимся с интерфейсом движка и языком программирования C#.

Лекция имеет много потенциально не очень нужной информации (4.4. глава). Возможно стоит что-то не рассказывать или рассказать поверхностно.

## Темы урока

1. Обзор семестра

2. Установка и подготовка рабочей среды.

3. Обзор редактора.

4. C# скриптовый язык.

5. Полёт птички

## 1. Обзор семестра

Смотрите [главный README.md](../README.md) файл, где рассматривается как вся структура семестра, так и его оценивание.

## 2. Установка и подготовка рабочей среды

Для установки Unity смотрите [INSTALL.md](INSTALL.md) файл.
Его можно спокойно скинуть детям для установки дома.

## 3. Обзор редактора

Начнём с работы в 2D, поэтому проект создаём из `Universal 2D Preset`.

Цель этой и следующей лекции разобраться в движке и написать Flappy Bird.
Репа с готовой игрой есть на 2-й лекции в секции - Итоги.

### 3.1. Интерфейс Unity

Интерфейс можно разделить на 5 основных секций.

- **Hierarchy** - тут мясо вашей сцены, то из чего она сделана и какие GameObjects в себе содержит.

- **Scene** - как выглядит сцена до запуска игры.

- **Inspector** - тут можно редактировать свойства для различных сцен (например размер поворот и т.д.).

- **Project** - все файлы вашего проекта. `Assets` это корневая директория из которой строится весь проект.

- **Console** - вывод отладки, а также ошибки компиляции скриптов. Они могут различаться с ошибками в редакторе, так как Unity самостоятельно компилирует скрипты.

Layout можно кастомизировать. Я советую выбрать `window -> layouts -> 2 by 3` и после добавить окно консоли отдельно от проекта `window -> general -> console`. Далее консоль можно передвинуть как надо.

Это можно использовать как небольшое упражнение для ориентирования в движке + если случайно что закроется, дети смогут открыть окно обратно.

### 3.2. Базовые компоненты

- **GameObject** - всё что есть в сцене да и сама сцена является GameObject-ом.
  Сам по себе это просто контейнер имеющий позицию, вращение и масштаб как параметры и всё.

- **Component** - поведение GameObject-а. Например GameObject может иметь Sprite Component для отображения картинки и может иметь Physics Component для обработки физики.

- **Scene** - контейнер который содержит все GameObject-ы. Обычно уровень / меню, по сути корневой GameObject от которого строится игра.

Попробуем создать что-нибудь.

1. В `Hierarchy` нажимаем на плюсик в левом верхнем углу. Выбираем `create empty`.

2. В `Inspector` нажимаем добавить компонент. Выбираем `SpriteRenderer`.

3. Ищем картинку и добавляем объекту. Как картинку можно использовать flappy bird.

Отлично, птичка на экране есть. Можем переместить на экране для тренировки.
Теперь добавим гравитацию птичке.

1. В `Inspector` нажимаем добавить компонент. Выбираем `RigidBody2D`.

Отлично, птичка теперь имеет гравитацию. Более подробно про физику будет на следующих занятиях.

## 4. C# скрипты

Теперь мы дошли до кода. Попробуем нашу птичку модифицировать, чтобы могла летать. Заодно рассмотрим как устроены скрипты.

### 4.1. Создание и использование на объектах

Для создания скрипта есть 2 способа:

1. `ПКМ на Project вкладку -> Create -> Scripting -> MonoScriptBehavior`

2. В `Inspector` нажимаем добавить компонент. Выбираем `script`.

Как правило скрипты называются по схеме `ObjectController`.

Далее прикрепим скрипт к птичке. Нажимаем и перетягиваем скрипт на нужный нам объект.
В случае если скрипт был создан 2-м способом, то можно ничего не делать, так как скрипт уже будет прикреплён.

Теперь для открытия скрипта в редакторе есть 2 способа.

1. Дважды ЛКМ по скрипту.

2. `ПКМ на Project вкладку -> Open C# project`

### 4.2. Naming convention

Инфа взята и обобщена из официального [Источника](https://unity.com/how-to/naming-and-code-style-tips-c-scripting-unity#fields-and-variables).

- `PascalCase` - public fields and any methods
- `camelCase` - private fields and local variables
- `IAnimal` - prefix `I` for interfaces
- `m_field` - [optional] prefix `m_` for any non-static fields (both private and public)
- `s_field` - [optional] prefix `s_` for any static fields (both private and public)
- `k_field` - [optional] prefix `k_` for any constants (both private and public)
- `Door` - variables are generally nouns
- `isDead` - `is` and/or `has` for boolean variables
- `SetVariableToValue` - methods and functions start with a verb
- `OpeningDoor` - event starts
- `DoorOpened` - event ended
- `OnOpeningDoor` - handler for the event

### 4.3. Парадигмы

Unity обычно использует Composition с чего мы также начнём.

- **OOP** - Object Oriented Programming. Не рекомендуемый способ разработки на Unity из-за оверхеда который появляется.
  При необходимости можно использовать, однако длинные цепочки создают хрупкий код для больших проектов.
- **Composition** - обычный способ структурирования объектов в Unity. Объект имеет компоненты и скрипт который их обрабатывает.
- **ECS** - Entity Component System.
  Unity позволяет работать с ECS, а сама по себе парадигма очень эффективна за счёт кэширования и лёгкого параллелизма.
  Однако парадигма накладывает ограничения при разработке, поэтому эту парадигму мы рассмотрим на занятиях позже.
  - Entity - просто id какого-либо объекта
  - Component - инфа, которую можно прикрепить к объекту
  - System - отдельная система которая обрабатывает все компоненты.

### 4.4. Базовый синтаксис языка

В этой главе объясняется синтаксис C#, а также `MonoBehaviour` класс вкратце.

```c#
// Types:
sbyte    byte     8  bit
short    ushort   16 bit
int      uint     32 bit
long     ulong    64 bit
float             32 bit
double            64 bit
bool              8 bit
char              16 bit (UTF-16)
string            16*n bit


// Variables:
type name = value;
int a     = 10;
uint a    = 10u;
long a    = 10l;
ulong a   = 10ul;
float a   = 10.0f;
double a  = 10.0d;
int c;          // not initialized, thus will throw an error on access
int? n = null;  // variable can be initialized as null
const int d = 42;


// Strings:
string s;                         // not init
string? s = null;                 // init to null
string s = System.String.Empty;   // init to empty string and not ""

string s = "c:\\Path\\Unity.exe";   // c:\Path\Unity.exe
string s = @"c:\Path\Unity.exe";    // c:\Path\Unity.exe
string s = "Hello" + "World";
string s = """ this is multiline string """;

char[] c = { 'A', 'B', 'C' };
string s = $"{c[0]}";
string s = new string(c);
Debug.Log(s[0]); // A


// Structs:
public struct B
{
    // the same thing as class
    // but stores values directly
}


// Classes:
// MonoBehaviour is the base class for all Unity objects.
// It has Awake, Start, Update, FixedUpdate.
public class A : MonoBehaviour
{
    private double m_explicitPrivateField = 100.0d;
    float m_implicitPrivateField = 100.0f;
    [SerializeField] uint m_serializedPrivateField = 100u; // can be changed in editor

    public float m_PublicField = 100.0f; // can be changed in editor

    // Executed once before first frame when object is added, but before Start
    // Used to add references for itself
    void Awake() {}

    // Executed once before first frame when object is added, but after Awake
    // Used for initialization and referencing other objects
    void Start() {}

    // Executed each frame with various delay
    // Used for everything except physics
    // Time.deltaTime is time passed between 2nd to last and last frames
    void Update() {}

    // Executed each frame with a constant delay
    // Used for physics
    // Time.fixedDeltaTime will stay the same even if some frames are dropped
    void FixedUpdate() {}
}


// Interfaces (can be skipped on this lecture at least)
interface IResetable
{
    void Reset();
}

interface IEquatable<T>
{
    bool Equal(T obj);
}

public class IntWithReset : IResetable, IEquatable<IntWithReset>
{
    public int e = 0;

    void Reset() {
        e = 0;
    }

    bool Equal(IntWithReset obj) {
        return e == obj.e;
    }
}
```

## 5. Полёт птички

Отлично, теперь познакомившись поближе с синтаксисом, можно начать работать над кодом птички. Начнём с полёта.

Но перед этим настроем Input. Надо найти файл `InputSystem_Actions` и нажать в нём - создать C# класс. До этого можно переименовать файл как `InputControls`.

```c#
using UnityEngine;
using UnityEngine.InputSystem;

public class Bird : MonoBehaviour
{
    // Works best with gravity scale being x2
    [SerializeField] float jumpVelocity = 8.0f;
    Rigidbody2D rigidBody;
    InputControls controls;
    InputAction jumpAction;
    bool jumpRequested = false;

    void Awake()
    {
        // Connecting all components
        rigidBody = GetComponent<Rigidbody2D>();

        // Initializing controls for this GameObject
        controls = new InputControls();
        controls.Enable();

        // Assigning all input actions
        jumpAction = controls.Player.Jump;
    }

    // Everything is handled here including input,
    // with the sole exception of physics of course
    void Update()
    {
        if (jumpAction.WasPressedThisFrame())
        {
            jumpRequested = true;
        }
    }

    // Handles physics logic
    void FixedUpdate()
    {
        if (jumpRequested)
        {
            rigidBody.linearVelocityY = jumpVelocity;
            jumpRequested = false;
        }
    }

    void OnEnable()
    {
        controls.Enable();
    }

    void OnDisable()
    {
        controls.Disable();
    }

    // Destructor of the GameObject
    void OnDestroy()
    {
        // Frees memory
        controls.Dispose();
    }
}
```

## Итоги

На этом 1-ю часть лекции можно закончить.
По итогу дети должны были научиться:

- Скачать и установить Unity (если до этого не был)
- Ориентироваться в редакторе
- Понять базово синтаксис
- Написать код полёта птички и разобраться как он работает
