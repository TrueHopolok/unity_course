# Лекция 13: Анимация кодом и Game Flow

## План

1. Анимация кодом: Lerp, easing, `AnimationCurve`
2. Game Flow: состояния игры, переходы между сценами
3. Практика

## 1. Анимация кодом

### 1.1 Зачем

Animator и спрайт-анимации требуют арта. Анимация кодом работает с любым объектом, даже с обычным квадратом:

- Объект пульсирует при попадании.
- Кнопка плавно увеличивается при наведении.
- Меню плавно появляется, а не возникает мгновенно.
- Персонаж сжимается при приземлении и растягивается при прыжке (squash & stretch).

Это тот же Juice из лекций 9-10, только на уровне отдельного объекта.

### 1.2 Lerp

`Mathf.Lerp(a, b, t)` возвращает значение между `a` и `b`. `t` это доля от 0 до 1:

| t   | Результат |
| --- | --------- |
| 0   | `a`       |
| 0.5 | середина  |
| 1   | `b`       |

Правильное использование: `t` растёт от 0 до 1 за заданное время.

```c#
IEnumerator MoveTo(Vector3 target, float duration)
{
    Vector3 start = transform.position;
    float t = 0f;
    while (t < 1f)
    {
        t += Time.deltaTime / duration;
        transform.position = Vector3.Lerp(start, target, t);
        yield return null;
    }
    transform.position = target;
}
```

Частая ошибка новичков:

```c#
// Так тоже пишут, и оно "работает", но это не Lerp по времени
transform.position = Vector3.Lerp(transform.position, target, 0.1f);
```

Здесь `a` меняется каждый кадр, поэтому движение замедляется к концу и никогда не заканчивается точно. Скорость зависит от FPS. Это допустимо для плавного следования (например, камеры), но не для анимации с заданной длительностью.

### 1.3 Easing

Линейная интерполяция выглядит механически. Easing меняет `t` перед подстановкой в Lerp: значение идёт к цели по кривой, а не по прямой.

| Название    | Эффект                            | Где использовать      |
| ----------- | --------------------------------- | --------------------- |
| Ease In     | Медленный старт, быстрый конец    | Уход объекта за экран |
| Ease Out    | Быстрый старт, плавное замедление | Появление, UI         |
| Ease In-Out | Плавно в начале и конце           | Универсальный вариант |

Встроенный вариант в Unity: `Mathf.SmoothStep(from, to, t)` (ease in-out).

Ease Out своими руками:

```c#
float EaseOutCubic(float t) => 1f - Mathf.Pow(1f - t, 3f);
```

Использование: `Lerp(start, target, EaseOutCubic(t))`.

### 1.4 AnimationCurve

`AnimationCurve` это поле, которое в инспекторе отображается как редактор кривой. Не нужно писать формулу, достаточно нарисовать её мышкой.

```c#
[SerializeField] AnimationCurve curve;

float value = curve.Evaluate(t); // t от 0 до 1
```

Кривая позволяет делать то, что обычный easing не умеет, например выходить за пределы 1 (overshoot):

- `0 → 1.3 → 1`: объект увеличивается больше цели и возвращается.
- Это основа эффекта punch scale.

### 1.5 Пример: punch scale при попадании

```c#
using System.Collections;
using UnityEngine;

public class ScalePunch : MonoBehaviour
{
    [SerializeField] AnimationCurve curve = new AnimationCurve(
        new Keyframe(0f, 1f),
        new Keyframe(0.3f, 1.3f),
        new Keyframe(1f, 1f));
    [SerializeField] float duration = 0.25f;

    Vector3 baseScale;
    Coroutine routine;

    void Awake()
    {
        baseScale = transform.localScale;
    }

    public void Play()
    {
        // если анимация уже идёт, начинаем заново
        if (routine != null) StopCoroutine(routine);
        transform.localScale = baseScale;
        routine = StartCoroutine(Routine());
    }

    IEnumerator Routine()
    {
        float t = 0f;
        while (t < 1f)
        {
            t += Time.deltaTime / duration;
            transform.localScale = baseScale * curve.Evaluate(t);
            yield return null;
        }
        transform.localScale = baseScale;
        routine = null;
    }
}
```

Вызов: подписываемся на событие получения урона из HealthComponent и вызываем `Play()`.

Что здесь важно:

- `baseScale` запоминаем один раз. Иначе повторные вызовы накопят ошибку.
- Старую корутину останавливаем перед запуском новой. Иначе две корутины будут одновременно менять один объект.
- Используется `Time.deltaTime`. Для анимаций UI, которые должны работать на паузе, нужен `Time.unscaledDeltaTime`.

### 1.6 Пример: плавное появление UI

```c#
IEnumerator FadeIn(CanvasGroup group, float duration)
{
    float t = 0f;
    while (t < 1f)
    {
        t += Time.unscaledDeltaTime / duration;
        group.alpha = t;
        yield return null;
    }
    group.alpha = 1f;
}
```

`CanvasGroup` управляет прозрачностью целой группы UI-элементов одним полем `alpha`. Это самый простой способ сделать fade у меню.

### 1.7 Библиотеки твинов

Ручные корутины хороши для понимания, но в больших проектах их пишут реже. Для этого есть готовые библиотеки, например DOTween и PrimeTween:

```c#
transform.DOScale(1.3f, 0.2f).SetEase(Ease.OutBack);
```

Они делают то же самое, что мы написали, в одну строку. Для курса достаточно знать, что они существуют.

## 2. Game Flow

### 2.1 Что такое Game Flow

Game Flow это путь игрока через игру:

```
Главное меню → Игра → (Пауза) → Game Over → Рестарт / Главное меню
```

Игра без чёткого flow ощущается недоделанной, даже если сам геймплей хороший. Типичные проблемы:

- После смерти игра просто замирает.
- Нельзя вернуться в меню.
- Рестарт оставляет старое состояние (`timeScale`, статические переменные).
- Переходы между сценами резкие.

### 2.2 Состояния игры

Простой вариант: перечисление и один менеджер.

```c#
using System;
using UnityEngine;

public enum GameState
{
    Playing,
    Paused,
    GameOver
}

public class GameManager : MonoBehaviour
{
    public static GameManager Instance { get; private set; }

    public event Action<GameState> StateChanged;
    public GameState State { get; private set; } = GameState.Playing;

    void Awake()
    {
        Instance = this;
    }

    public void SetState(GameState newState)
    {
        if (State == newState) return;

        State = newState;
        Time.timeScale = newState == GameState.Paused ? 0f : 1f;
        StateChanged?.Invoke(newState);
    }
}
```

Что это даёт:

- Меню паузы и Game Over подписываются на `StateChanged` и показывают нужные панели.
- Остальные системы проверяют состояние перед работой:

```c#
void Update()
{
    if (GameManager.Instance.State != GameState.Playing) return;
    // ввод, стрельба, прыжок
}
```

Эта проверка решает проблему, о которой говорили раньше: ввод в `Update` продолжает работать на паузе, и без проверки игрок может стрелять из меню.

Для `GameOver` `timeScale` специально не обнуляем. Так можно доиграть анимацию смерти и показать панель с плавным появлением.

### 2.3 Сцены

Минимальный набор: `MainMenu` и `Game`. Обе должны быть добавлены в **File → Build Profiles → Scene List**, иначе `LoadScene` не найдёт сцену.

```c#
using UnityEngine.SceneManagement;

SceneManager.LoadScene("Game");
SceneManager.LoadScene(SceneManager.GetActiveScene().name); // рестарт
```

### 2.4 SceneLoader с затемнением

Резкая смена сцены выглядит как сбой. Затемнение делает переход аккуратным. Для этого нужен объект, который переживает смену сцены.

```c#
using System.Collections;
using UnityEngine;
using UnityEngine.SceneManagement;

public class SceneLoader : MonoBehaviour
{
    public static SceneLoader Instance { get; private set; }

    [SerializeField] CanvasGroup fade;
    [SerializeField] float fadeDuration = 0.4f;

    bool isLoading;

    void Awake()
    {
        if (Instance != null)
        {
            Destroy(gameObject);
            return;
        }

        Instance = this;
        DontDestroyOnLoad(gameObject);

        fade.alpha = 0f;
        fade.blocksRaycasts = false;
    }

    public void Load(string sceneName)
    {
        if (!isLoading) StartCoroutine(LoadRoutine(sceneName));
    }

    IEnumerator LoadRoutine(string sceneName)
    {
        isLoading = true;
        fade.blocksRaycasts = true; // блокируем клики во время перехода

        yield return Fade(0f, 1f);

        Time.timeScale = 1f; // на случай, если грузим из паузы
        AsyncOperation op = SceneManager.LoadSceneAsync(sceneName);
        while (!op.isDone) yield return null;

        yield return Fade(1f, 0f);

        fade.blocksRaycasts = false;
        isLoading = false;
    }

    IEnumerator Fade(float from, float to)
    {
        float t = 0f;
        while (t < 1f)
        {
            t += Time.unscaledDeltaTime / fadeDuration;
            fade.alpha = Mathf.Lerp(from, to, t);
            yield return null;
        }
        fade.alpha = to;
    }
}
```

Настройка в Unity:

1. Создать Canvas (Screen Space - Overlay) с большим **Sort Order**, чтобы он был поверх всего.
2. Внутри Canvas создать чёрную Image на весь экран и повесить на неё или на Canvas компонент `CanvasGroup`.
3. Повесить `SceneLoader` на **корневой** объект (с `DontDestroyOnLoad` работают только корневые объекты) и назначить `CanvasGroup` в поле `fade`.
4. Поместить объект в сцену `MainMenu`. В `Game` его класть не нужно, он переходит вместе с игроком.

Что важно знать:

- `Time.unscaledDeltaTime` нужен, потому что переход может начаться с паузы.
- Проверка `Instance != null` защищает от дубликатов, если вернуться в `MainMenu`.
- Если запустить сцену `Game` напрямую из редактора, `SceneLoader` не создастся. Для тестов запускайте с `MainMenu` или оставьте копию объекта в обеих сценах (дубликат уничтожит себя сам).
- Используется `LoadSceneAsync`, чтобы затемнение не зависало на тяжёлых сценах.

### 2.5 Кнопки меню

```c#
public void OnPlayClicked() => SceneLoader.Instance.Load("Game");
public void OnRestartClicked() => SceneLoader.Instance.Load(SceneManager.GetActiveScene().name);
public void OnMenuClicked() => SceneLoader.Instance.Load("MainMenu");
```

Кнопка выхода:

```c#
public void OnQuitClicked()
{
#if UNITY_EDITOR
    UnityEditor.EditorApplication.isPlaying = false;
#else
    Application.Quit();
#endif
}
```

В WebGL-билде `Application.Quit()` ничего не делает. Если игра пойдёт на itch.io как WebGL, кнопку «Выход» лучше скрыть:

```c#
#if UNITY_WEBGL
    quitButton.SetActive(false);
#endif
```

### 2.6 Типичные ловушки

- **Рестарт не сбрасывает `timeScale`.** После паузы игра перезапускается замороженной. Решение: сбрасывать `Time.timeScale = 1f` перед загрузкой сцены.
- **Статические переменные переживают смену сцены.** Счёт и жизни, хранящиеся в `static`, не сбросятся при рестарте. Либо сбрасывать вручную, либо не использовать `static` для данных сессии.
- **Подписки на события.** При смене сцены объекты уничтожаются, а подписка на долгоживущий объект остаётся. Всегда отписывайтесь в `OnDestroy`.
- **Сцена не добавлена в Build Settings.** Ошибка `Scene 'Game' couldn't be loaded` почти всегда это.

## 3. Практика

1. Добавить `ScalePunch` игроку или врагам и вызывать его при получении урона.
2. Добавить плавное появление меню паузы или Game Over через `CanvasGroup`.
3. Сделать сцены `MainMenu` и `Game`, добавить `SceneLoader` с затемнением и подключить кнопки.
4. Проверить цикл: меню → игра → пауза → рестарт → меню, и убедиться, что игра ведёт себя одинаково с первого раза и после пяти рестартов.

## Итого

- Lerp с `t` от 0 до 1 за заданное время: основа любой анимации кодом.
- Easing и `AnimationCurve` придают движению характер, а overshoot даёт эффект punch.
- `CanvasGroup` это самый простой способ делать fade у UI.
- Игре нужен единый менеджер состояний и проверка состояния перед вводом.
- Переходы между сценами делаем через `SceneLoader` с затемнением и `LoadSceneAsync`.
- Перед рестартом сбрасывайте `timeScale`, статические данные и подписки на события.
