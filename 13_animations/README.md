# Лекция 13: Анимация кодом и Game Flow

## План

1. Анимация кодом: Lerp, easing, `AnimationCurve`
2. Game Flow: состояния игры, переходы между сценами

## 1. Анимация кодом

### 1.1 Зачем

Animator и спрайт-анимации требуют арта. Анимация кодом работает с любым объектом, даже с обычным квадратом:

- Объект пульсирует при попадании.
- Меню плавно появляется, а не возникает мгновенно.
- Персонаж сжимается при приземлении и растягивается при прыжке (squash & stretch).
- Движение объекта по кривой: ускорение, замедление, «отскок».

Это тот же Juice из лекций 9-10, только на уровне отдельного объекта.

### 1.2 Lerp

`Mathf.Lerp(a, b, t)` возвращает значение между `a` и `b`. `t` это доля от 0 до 1:

| t   | Результат |
| --- | --------- |
| 0   | `a`       |
| 0.5 | середина  |
| 1   | `b`       |

Для векторов то же самое: `Vector2.Lerp(start, end, t)`. Значение `t` вне диапазона 0-1 у `Lerp` обрезается, объект не вылетит за `end`.

Вся анимация сводится к одному: **`t` растёт от 0 до 1 за заданное время**, а мы решаем, как преобразовать `t` перед подстановкой в Lerp.

### 1.3 Базовый пример

Создаём пустой объект со спрайтом (например, квадрат) и вешаем на него скрипт:

```c#
using UnityEngine;

public class Test : MonoBehaviour
{
    [SerializeField] Vector2 startPos;
    [SerializeField] Vector2 endPos;
    [SerializeField] float duration = 5f;

    [SerializeField] AnimationCurve curve;

    float t = 0;

    void FixedUpdate()
    {
        t += Time.fixedDeltaTime;

        transform.position = Vector2.Lerp(startPos, endPos, t / duration);
    }
}
```

Что происходит:

- `t` накапливает прошедшее время в секундах.
- `t / duration` переводит его в долю от 0 до 1. Через `duration` секунд доля равна 1, и объект приходит в `endPos`.
- Движение получается **линейным**: постоянная скорость, механическое ощущение.

Что попробовать на занятии: задать `startPos` и `endPos` в инспекторе, нажать Play, затем изменить `duration` и посмотреть, как меняется скорость.

### 1.4 Easing

Easing это функция, которая меняет `t` перед подстановкой в Lerp. Движение идёт к цели не по прямой, а с ускорением или замедлением.

Самый простой пример, ease in (медленный старт, быстрый конец):

```c#
float EaseIn(float t) => t * t;

transform.position = Vector2.Lerp(startPos, endPos, EaseIn(t / duration));
```

Раскомментируйте эти строки и сравните с линейным вариантом. Объект стартует медленно и разгоняется.

| Название    | Формула                     | Эффект                            | Где использовать      |
| ----------- | --------------------------- | --------------------------------- | --------------------- |
| Ease In     | `t * t`                     | Медленный старт, быстрый конец    | Уход объекта за экран |
| Ease Out    | `1 - (1 - t) * (1 - t)`     | Быстрый старт, плавное замедление | Появление, UI         |
| Ease In-Out | `Mathf.SmoothStep(0, 1, t)` | Плавно в начале и конце           | Универсальный вариант |

### 1.5 AnimationCurve

Формулы удобны, но каждый раз писать новую неудобно. `AnimationCurve` это поле, которое в инспекторе отображается как редактор кривой:

```c#
[SerializeField] AnimationCurve curve;

transform.position = Vector2.Lerp(startPos, endPos, curve.Evaluate(t / duration));
```

`curve.Evaluate(x)` возвращает значение кривой в точке `x`. Горизонтальная ось кривой это время (0-1), вертикальная это то, что подставляется в Lerp как `t`.

Что показать студентам в инспекторе:

- Прямая из `(0, 0)` в `(1, 1)` даёт то же линейное движение.
- Загнутая вниз кривая даёт ease in, загнутая вверх даёт ease out.
- Кривая, которая поднимается выше 1 и возвращается, даёт **overshoot**: объект заходит за `endPos` и откатывается назад. Обычные формулы так не умеют, а на кривой это делается двумя кликами.
- Кривая, которая идёт вниз, даёт движение в обратную сторону.

Это основа таких эффектов, как punch scale: вместо позиции Lerp применяется к `localScale`, а кривая идёт `1 → 1.3 → 1`.

### 1.6 Ловушки

- **Пустая кривая.** Если `curve` не настроена в инспекторе, `Evaluate` возвращает 0, и объект просто стоит на месте. Кривую нужно задать (достаточно выбрать пресет из выпадающего списка).
- **`FixedUpdate` или `Update`.** В примере используется `FixedUpdate` с `Time.fixedDeltaTime`. Для объекта без физики лучше `Update` с `Time.deltaTime`: движение будет плавнее, потому что рендер идёт на частоте кадров, а `FixedUpdate` по умолчанию вызывается 50 раз в секунду. `FixedUpdate` нужен только для движения Rigidbody.
- **Незаконченная анимация.** `t` продолжает расти после `duration`. Lerp не даёт вылететь за цель, но если на кривой есть участок выше 1, то после окончания сработает последнее значение кривой. Для анимации «один раз» лучше остановить рост `t` или выключить компонент.
- **Пауза.** При `timeScale = 0` анимация на `deltaTime` замирает. Для анимаций UI на паузе нужен `Time.unscaledDeltaTime`.

### 1.7 Где это применять в своих играх

- Появление и исчезновение окон и кнопок (UI).
- Punch scale при попадании или сборе предмета.
- Плавное движение платформ и лифтов.
- Squash & stretch при прыжке и приземлении.

Для больших проектов существуют готовые библиотеки (DOTween, PrimeTween), которые делают то же самое в одну строку. Для курса достаточно знать, что они есть.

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

## Итого

- Lerp с `t` от 0 до 1 за заданное время: основа любой анимации кодом.
- Easing и `AnimationCurve` придают движению характер, а overshoot даёт эффект punch.
- Игре нужен единый менеджер состояний и проверка состояния перед вводом.
- Переходы между сценами делаем через `SceneLoader` с затемнением и `LoadSceneAsync`.
- Перед рестартом сбрасывайте `timeScale`, статические данные и подписки на события.
