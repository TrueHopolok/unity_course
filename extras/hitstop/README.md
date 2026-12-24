# Hitstop

Hitstop-ы / impact frame-ы - техника в играх при которой игра замораживается на доли секунды.
Это позволяет добавить импакт для какого либо действия.

Примеры:

- Слабый удар проходит моментально, а вот сильный удар создаёт импакт и замораживает игру
- Взрывы, для эпичности
- Получение большого урона

Как это реализовать?

### Time.timeScale

Для этого существует глобальная переменная - `Time.timeScale`.
Принимает `float` значения от 0 до 1 и означает на сколько быстро будет идти игра.

На что это влияет:

- `Update()` всё также вызывается как можно чаще каждый кадр, поэтому сюда вставлять логику игры не стоит.
- `FixedUpdate()` уменьшает кол-во вызовов. Работает как накопление таймера, таким образом это также гарантирует, чтобы `Time.fixedDeltaTime` оставался константой.
- `Time.deltaTime` уменьшается, так как частота вызовов `Update()` в секунду увеличивается.

Hitstop получается при полной остановки времени - `Time.timeScale = 0f`.

### Реализация

```c#
using System.Collections;
using UnityEngine;

public class HitStop : MonoBehaviour
{
    public static HitStop Instance { get; private set; }

    bool isStopping;

    void Awake() => Instance = this;

    public void Stop(float duration = 0.05f)
    {
        // не вмешиваемся, если игра уже на паузе или хитстоп идёт
        if (isStopping || Time.timeScale == 0f) return;
        StartCoroutine(Routine(duration));
    }

    IEnumerator Routine(float duration)
    {
        isStopping = true;
        float previous = Time.timeScale;
        Time.timeScale = 0f;
        yield return new WaitForSecondsRealtime(duration); // обычный WaitForSeconds здесь зависнет навсегда
        Time.timeScale = previous;
        isStopping = false;
    }
}
```
