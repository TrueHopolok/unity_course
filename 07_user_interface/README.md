# Лекция 7

Фокус лекции - User interface.

Также можно посмотреть [game_flow](../extras/game_flow/) лекцию.

## Темы урока

1. Создание главного меню

2. Добавление меню паузы

3. HUD

## 1. Создание главного меню

[Готовая репа с примером UI](https://github.com/TrueHopolok/unity_scriptables/tree/7-user-interface).

Чтобы познакомиться с User Interface-ом (кратко UI) - создадим главное меню, которое будет переносить игрока в игровую сцену.
После с этим опытом добавим меню паузы и пару элементов Heads-Up Display (кратко HUD).

Будем дополнять игру с прошлого занятия (с падающими врагами).

### 1.1. Создание сцены

Первым делом создадим сцену для главного меню.

1. По проекту (файлам проекта) нажимаем `RMB -> Create -> Scene -> Scene`.

2. Назовём `MainMenu`.

Попробуем добавить текст с названием игры.

1. По иерархии нажимаем `RMB -> UI (canvas) -> Text - TextMeshPro`.

2. Unity попросит импортировать `TMP` в проект. Соглашаемся и импортим.

Отлично, теперь на экране должна была появиться надпись `New Text`, а в иерархии три новых объекта:

- Canvas - холст, корень всех UI объектов. Нужен по дефолту.
- Text (TMP) - текстовое поле. TMP - вид текстового поля.
- EventSystem - объект для считывания событий / event-ов UI объектов. Без него, также как и без Canvas-а, UI работать не будет.

### 1.2. Что такое Canvas и с чем его едят?

**Canvas** - холст, на котором рисуется весь UI. Любой UI-элемент обязан быть ребёнком Canvas, иначе он не отобразится.

В сцене Canvas выглядит огромным прямоугольником, во много раз больше игрового мира. Это нормально: UI измеряется в пикселях, а мир в юнитах. Чтобы не потеряться, включаем кнопку `2D` в Scene и выделяем объект с клавишей `F`.

У Canvas три режима отрисовки (`Render Mode`):

- `Screen Space - Overlay` - поверх всей картинки, камера не нужна. Режим по умолчанию.
- `Screen Space - Camera` - рисуется перед указанной камерой, на него влияют шейдеры и постобработка.
- `World Space` - UI живёт в игровом мире, например полоска здоровья над головой врага.

Для главного меню нам нужен `Screen Space - Overlay`, так как UI статичный и не зависит от камер в игре.

У игроков разные мониторы, а UI должен выглядеть одинаково. Попробуем заскейлить экран. Видим, что хоть текст и остаётся на одном месте, но он не меняет размер в зависимости от маштаба экрана.

**Canvas Scaler** - определяет scale UI объектов в зависимости от экрана. На Canvas ставим:

- `UI Scale Mode`: `Scale With Screen Size` - как canvas маштабируется.
- `Reference Resolution`: `1920 x 1080` - дефолтное разрешение к которому весь canvas маштабируется.
- `Match`: `0.5` - какой фактор главный в маштабирование. `0.5` - ширина и высота одинаково важны.

Без этого на другом разрешении всё станет крошечным или огромным.

**Rect Transform.** У UI-элементов вместо обычного `Transform` стоит `Rect Transform`. Главное в нём - **Anchors** (якоря): к какой точке родителя "прикреплён" элемент.

Пример: заголовок прикреплён к верху по центру. Меняем размер экрана, и он остаётся наверху по центру. Если бы он был привязан к центру, при изменении соотношения сторон он бы уехал.

Чтобы не крутить цифры, нажимаем на квадрат с якорями в Inspector и выбираем пресет. Удерживая `Shift`, меняется ещё и `Pivot`, а с `Alt` - позиция.

### 1.3. Заголовок и кнопки

Настраиваем наш `New Text`:

1. Переименовываем в `Title`.
2. Пишем название игры, ставим `Font Size` и `Alignment: Center`.
3. Якорь: верх по центру.

Создаём кнопку: `RMB -> UI -> Button - TextMeshPro`. Внутри кнопки два компонента: `Image` (фон) и `Button` (поведение). Текст лежит внутри кнопки как ребёнок.

У `Button` есть блок `Transition`: цвета при наведении, нажатии и отключении. Для первого знакомства хватит `Color Tint`, цвета можно подправить.

Создаём две кнопки: `Play` и `Quit`. Чтобы расположить их друг под другом, не двигая руками, можно добавить родителю `Vertical Layout Group`. Но если не успеваем, ставим вручную.

### 1.4. Подключаем кнопки

Создаём пустой объект `MainMenu` и скрипт на нём:

```c#
using UnityEngine;
using UnityEngine.SceneManagement;

public class MainMenu : MonoBehaviour
{
    public void Play()
    {
        SceneManager.LoadScene("Game");
    }

    public void Quit()
    {
        Debug.Log("Quit"); // does nothing in the editor
        Application.Quit();
    }
}
```

Методы `public`, иначе кнопка их не увидит.

Подключаем в Inspector у кнопки:

1. В блоке `On Click ()` нажимаем `+`.
2. Перетаскиваем объект `MainMenu` из иерархии.
3. В выпадающем списке выбираем `MainMenu -> Play()`.

Это то же событие, что мы писали руками в 3-й лекции, только подписка делается через инспектор.

### 1.5. Добавляем сцены в билд

`SceneManager.LoadScene("Game")` работает только для сцен, добавленных в билд. Иначе получим ошибку в консоли.

`File -> Build Profiles` (в старых версиях `Build Settings`), в списке сцен нажимаем `Add Open Scenes` для каждой сцены. `MainMenu` должна быть первой в списке.

Проверяем: открываем `MainMenu`, запускаем, нажимаем `Play`, попадаем в игру.

## 2. Добавление меню паузы

### 2.1. Строим панель

Работаем в игровой сцене. Создаём новый Canvas (с теми же настройками Scaler), назовём `PauseCanvas`.

Внутри:

1. `Panel` - `RMB -> UI -> Panel`. Растягивается на весь экран. У `Image` делаем цвет тёмным с прозрачностью (`Alpha` около 150).
2. Внутри панели текст `Paused` и две кнопки: `Resume` и `Main Menu`.

Панель по умолчанию должна быть выключена, и мы будем включать её скриптом.

### 2.2. Скрипт паузы

Пауза делается через `Time.timeScale`. При значении `0` игровое время останавливается: `FixedUpdate` перестаёт вызываться, а физика замирает. `Update` продолжает работать, поэтому ввод меню читаем в нём.

```c#
using UnityEngine;
using UnityEngine.InputSystem;
using UnityEngine.SceneManagement;

public class PauseMenu : MonoBehaviour
{
    [SerializeField] GameObject pausePanel;
    InputControls controls;
    bool isPaused;

    void Awake()
    {
        controls = new InputControls();
    }

    void Start()
    {
        // timeScale survives scene reloads, so always reset it
        Time.timeScale = 1f;
        pausePanel.SetActive(false);
    }

    void Update()
    {
        if (controls.UI.Cancel.WasPressedThisFrame())
        {
            SetPaused(!isPaused);
        }
    }

    public void Resume()
    {
        SetPaused(false);
    }

    public void ToMainMenu()
    {
        Time.timeScale = 1f;
        SceneManager.LoadScene("MainMenu");
    }

    void SetPaused(bool value)
    {
        isPaused = value;
        pausePanel.SetActive(value);
        Time.timeScale = value ? 0f : 1f;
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

Вешаем на пустой объект, в поле `Pause Panel` перетаскиваем панель. Кнопки подключаем так же, как в 1.4: `Resume` -> `Resume()`, `Main Menu` -> `ToMainMenu()`.

### 2.3. Две ловушки

**1. Время остаётся нулевым.**

`Time.timeScale` не сбрасывается при смене сцены. Если выйти в меню из паузы и не вернуть `1`, новая игра запустится замороженной. Поэтому `timeScale = 1` ставим и в `ToMainMenu()`, и в `Start()`.

**2. Выстрел накапливается на паузе.**

В `PlayerAttack` ввод читается в `Update`, а стрельба обрабатывается в `FixedUpdate`. На паузе `FixedUpdate` стоит, а `attackQueued` продолжает копиться, и после снятия паузы игрок стреляет. Простой фикс: в начале `Update` в `PlayerAttack` добавляем

```c#
if (Time.timeScale == 0f) return;
```

Это хороший пример того, как одна система (пауза) неожиданно ломает другую (стрельбу). Такое будет часто, и это хорошая причина тестировать игру после каждого нового элемента.

## 3. HUD

HUD (Heads-Up Display) - всё, что игрок видит во время игры: здоровье, очки, патроны. Сделаем два элемента на демо с падающими врагами из прошлой лекции.

### 3.1. Готовим игру для HUD

Игрока в демо нет, поэтому введём **базу**: если враг долетел до низа экрана, база теряет жизнь. Тогда есть что показывать (жизни) и что пополнять (очки за убитых врагов).

Копируем в проект `HealthComponent` из 3-й лекции (с методом `IsDead`):

```c#
using System;
using UnityEngine;

public class HealthComponent : MonoBehaviour
{
    [SerializeField] int maxHealth = 3;
    int health;
    public event Action Damaged;
    public event Action Died;

    void Awake()
    {
        maxHealth = maxHealth > 0 ? maxHealth : 1;
        health = maxHealth;
    }

    public int GetHealth() { return health; }
    public int GetMaxHealth() { return maxHealth; }
    public bool IsDead() { return health <= 0; }

    public void TakeDamage(int dmg)
    {
        if (health <= 0 || dmg <= 0) return;
        health = Mathf.Max(health - dmg, 0);
        if (health > 0) Damaged?.Invoke();
        else Died?.Invoke();
    }
}
```

Вешаем на `Game` `HealthComponent`.

Теперь враг должен знать про базу и про очки. Спавнер передаёт базу в `Init`, а не ищет её по тегу:

```c#
// Enemy.cs
HealthComponent baseHealth;

public void Init(EnemyData enemyData, HealthComponent target)
{
    data = enemyData;
    baseHealth = target;
    health = data.maxHealth;
    GetComponent<SpriteRenderer>().color = data.color;
    transform.localScale = Vector3.one * data.size;
}

void FixedUpdate()
{
    if (data == null) return;
    body.linearVelocity = Vector2.down * data.speed;

    // Enemy reached the bottom: damage the base
    if (transform.position.y < -7f)
    {
        if (baseHealth != null) baseHealth.TakeDamage(1);
        Destroy(gameObject);
    }
}

public void TakeDamage(int dmg)
{
    health -= dmg;
    if (health > 0) return;

    Debug.Log("Score +" + data.scoreValue);
    // if (ScoreCounter.Instance != null) ScoreCounter.Instance.Add(data.scoreValue);
    Destroy(gameObject);
}
```

```c#
// EnemySpawner.cs
[SerializeField] HealthComponent baseHealth;

// inside FixedUpdate, instead of the old Init call
obj.GetComponent<Enemy>().Init(data, baseHealth);
```

Не забываем перетащить `HealthComponent` в поле `Base Health` у спавнера. Награда за врага берётся из `EnemyData`, то есть тот же ассет из прошлого раздела теперь доходит до экрана.

### 3.2. Полоска здоровья

Создаём отдельный Canvas `HUDCanvas` (Scaler: `Scale With Screen Size`, `1920 x 1080`).

1. `RMB -> UI -> Image`, назовём `HealthBar`. Якорь: левый верхний угол.
2. В `Source Image` назначаем любой спрайт, `Image Type: Filled`, `Fill Method: Horizontal`.
3. Рядом текст `HealthText`.

```c#
using TMPro;
using UnityEngine;
using UnityEngine.UI;

public class HealthBarUI : MonoBehaviour
{
    [SerializeField] HealthComponent target;
    [SerializeField] Image fill;
    [SerializeField] TMP_Text label;

    void Start()
    {
        target.Damaged += Refresh;
        target.Died += Refresh;
        Refresh(); // show the initial value
    }

    void Refresh()
    {
        fill.fillAmount = (float)target.GetHealth() / target.GetMaxHealth();
        label.text = "HP: " + target.GetHealth() + " / " + target.GetMaxHealth();
    }

    void OnDestroy()
    {
        if (target == null) return;
        target.Damaged -= Refresh;
        target.Died -= Refresh;
    }
}
```

Скрипт вешаем можем повесить на `HealthBar`, в поле `Target` перетаскиваем `Game`.

Здоровье не знает про UI, а UI реагирует на здоровье через события. Поэтому в `HealthComponent` ничего менять не пришлось.

### 3.3. Очки

Нужен объект, который хранит очки и сообщает об изменении:

```c#
using System;
using UnityEngine;

public class ScoreCounter : MonoBehaviour
{
    public static ScoreCounter Instance { get; private set; }
    public event Action<int> Changed;
    int score;

    void Awake()
    {
        Instance = this;
    }

    public void Add(int value)
    {
        score += value;
        Changed?.Invoke(score);
    }
}
```

`static Instance` позволяет обратиться к `ScoreCounter` из любого места без поиска по сцене. Позже тот же приём пригодится для GameManager.

```c#
using TMPro;
using UnityEngine;

public class ScoreUI : MonoBehaviour
{
    [SerializeField] TMP_Text label;

    void Start()
    {
        ScoreCounter.Instance.Changed += OnScoreChanged;
        OnScoreChanged(0);
    }

    void OnScoreChanged(int score)
    {
        label.text = "Score: " + score;
    }

    void OnDestroy()
    {
        if (ScoreCounter.Instance == null) return;
        ScoreCounter.Instance.Changed -= OnScoreChanged;
    }
}
```

Раскладка: `ScoreCounter` на пустой объект `Game`, `ScoreUI` на текст очков, текст в поле `Label`.

### 3.4. Game Over

Когда база теряет последнюю жизнь, игра должна остановиться. Это та же схема, что у полоски здоровья.

1. В `HUDCanvas` создаём панель `GameOverPanel` с текстом и кнопкой `Restart`. Панель выключена.
2. Скрипт:

```c#
using UnityEngine;
using UnityEngine.SceneManagement;

public class GameOverUI : MonoBehaviour
{
    [SerializeField] HealthComponent target;
    [SerializeField] GameObject panel;

    void Start()
    {
        panel.SetActive(false);
        target.Died += Show;
    }

    void Show()
    {
        panel.SetActive(true);
        Time.timeScale = 0f;
    }

    public void Restart()
    {
        Time.timeScale = 1f;
        SceneManager.LoadScene(SceneManager.GetActiveScene().name);
    }

    void OnDestroy()
    {
        if (target != null) target.Died -= Show;
    }
}
```

Кнопку `Restart` подключаем через `On Click ()` -> `Restart()`.

### 3.5. Практика

1. Добавьте в HUD ещё один показатель: время игры или количество убитых врагов.
2. Сделайте так, чтобы опасный враг (`TankData`) при долёте отнимал 2 жизни. Для этого добавьте поле `damageToBase` в `EnemyData`.
3. В своём проекте выведите в HUD хотя бы один показатель, если он у вас уже есть.

## Итого

По итогу дети должны были научиться:

- Создавать UI с помощью Canvas и настраивать его под разные разрешения
- Подключать кнопки к методам через `On Click` и менять сцены
- Ставить игру на паузу и не забывать вернуть `timeScale`
- Связывать UI с игрой через события
