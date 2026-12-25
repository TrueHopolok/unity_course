# Game Flow: смерть, Game Over и рестарт

Game Flow - это путь игрока через игру. Минимальный цикл есть в любой игре, даже без меню:

```
Игра → Смерть → Game Over → Рестарт
```

Без него игра ощущается недоделанной, даже если геймплей хороший. Типичные проблемы:

- После смерти игра просто замирает или продолжает идти.
- Нельзя начать заново без перезапуска Unity.
- Рестарт оставляет старое состояние (`timeScale`, счёт, подписки).
- Рестарт происходит мгновенно и выглядит как сбой.

### Состояния игры

Вместо набора флагов в разных скриптах делаем один менеджер и перечисление состояний.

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

    void Awake() => Instance = this;

    public void SetState(GameState newState)
    {
        if (State == newState) return;

        State = newState;
        Time.timeScale = newState == GameState.Paused ? 0f : 1f;
        StateChanged?.Invoke(newState);
    }
}
```

- Для `GameOver` `timeScale` специально не обнуляем: можно доиграть анимацию смерти и плавно показать панель.
- Остальные системы подписываются на `StateChanged` и реагируют сами.
- Скрипты игрока и стрельбы проверяют состояние перед вводом. `Update()` вызывается и на паузе, поэтому без проверки игрок может стрелять из меню паузы:

```c#
void Update()
{
    if (GameManager.Instance.State != GameState.Playing) return;
    // ввод, стрельба, прыжок
}
```

Смерть игрока переводит игру в `GameOver`. Подписываемся на событие смерти из HealthComponent (название зависит от вашей реализации):

```c#
health.Died += () => GameManager.Instance.SetState(GameState.GameOver);
```

Паузу, если она нужна, включаем так (например, по Escape):

```c#
if (GameManager.Instance.State == GameState.GameOver) return;
GameManager.Instance.SetState(
    GameManager.Instance.State == GameState.Playing ? GameState.Paused : GameState.Playing);
```

### Панель Game Over

```c#
using UnityEngine;

public class GameOverUI : MonoBehaviour
{
    [SerializeField] GameObject panel;
    [SerializeField] ScreenFader fader;

    void Start()
    {
        panel.SetActive(false);
        GameManager.Instance.StateChanged += OnStateChanged;
    }

    void OnDestroy()
    {
        // при смене сцены менеджер может быть уничтожен раньше
        if (GameManager.Instance != null)
            GameManager.Instance.StateChanged -= OnStateChanged;
    }

    void OnStateChanged(GameState state)
    {
        panel.SetActive(state == GameState.GameOver);
    }

    // вешается на кнопку "Играть снова"
    public void Restart() => fader.Restart();
}
```

### Рестарт с затемнением

Резкая перезагрузка сцены выглядит как сбой. Затемнение делает её аккуратной. Достаточно положить в сцену Canvas с чёрной `Image` на весь экран и `CanvasGroup`. `DontDestroyOnLoad` не нужен: при старте сцена плавно проявляется, а перед рестартом плавно затемняется.

```c#
using System.Collections;
using UnityEngine;
using UnityEngine.SceneManagement;

public class ScreenFader : MonoBehaviour
{
    [SerializeField] CanvasGroup fade;
    [SerializeField] float duration = 0.4f;

    void Awake() => fade.alpha = 1f;

    IEnumerator Start()
    {
        yield return Fade(1f, 0f);
        fade.blocksRaycasts = false;
    }

    public void Restart() => StartCoroutine(RestartRoutine());

    IEnumerator RestartRoutine()
    {
        fade.blocksRaycasts = true; // блокируем повторные клики
        yield return Fade(0f, 1f);

        Time.timeScale = 1f;
        SceneManager.LoadScene(SceneManager.GetActiveScene().name);
    }

    IEnumerator Fade(float from, float to)
    {
        float t = 0f;
        while (t < 1f)
        {
            t += Time.unscaledDeltaTime / duration;
            fade.alpha = Mathf.Lerp(from, to, t);
            yield return null;
        }
        fade.alpha = to;
    }
}
```

Настройка в Unity:

1. Canvas (Screen Space - Overlay) с большим **Sort Order**, чтобы затемнение было поверх остального UI.
2. Внутри чёрная `Image` на весь экран (Anchor: stretch) и `CanvasGroup` на ней или на Canvas.
3. `ScreenFader` вешаем на любой объект в сцене и назначаем `CanvasGroup`.
4. Кнопка «Играть снова» вызывает `GameOverUI.Restart`.

`Time.unscaledDeltaTime` используем, потому что рестарт может начаться с паузы, где обычный `deltaTime` равен нулю.

### Ловушки рестарта

- **Рестарт не сбрасывает `timeScale`.** Если рестартовать из паузы, новая сцена загрузится замороженной. Поэтому сбрасываем `Time.timeScale = 1f` перед `LoadScene`.
- **`static` переживает смену сцены.** Счёт и жизни, лежащие в `static`, при рестарте не сбросятся. Либо сбрасывать вручную, либо не хранить данные сессии в `static`.
- **Подписки на события.** Подписывайтесь на `StateChanged` и события здоровья в `Start` или `OnEnable`, а отписывайтесь в `OnDestroy` или `OnDisable`.
- **Запуск не со своей сцены.** `LoadScene` по имени работает только для сцен из **File → Build Profiles → Scene List**. Если сцена не добавлена, будет ошибка `Scene couldn't be loaded`.

### Если есть меню

Если в игре есть главное меню в отдельной сцене, то переход из него в игру делается тем же способом: затемнение и `SceneManager.LoadScene("Game")`. Для переходов между разными сценами `ScreenFader` придётся расширить: принимать имя сцены в `Load(string sceneName)`. А в WebGL-билде кнопку «Выход» скрываем, потому что `Application.Quit()` в браузере ничего не делает:

```c#
#if UNITY_WEBGL
    quitButton.SetActive(false);
#endif
```
