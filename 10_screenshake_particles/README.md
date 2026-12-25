# Лекция 10

Продолжение про Game Feel и Game Juice, но на практике с тряской экрана и системой частиц.

Пример можно посмотреть в [unity_visuals](https://github.com/TrueHopolok/unity_visuals).

P.S.: Можно также на этой лекции рассказать [hitstop](../extras/hitstop/) механику.

## Темы урока

1. Screen Shake

2. Particles System

## 1. Screen Shake

Продолжая тему Game Feel-а мы переходим к техникам внутри движка - начинаем с тряски экрана.

Встроенной тряски экрана не существует в Unity, однако реализуеться она крайне просто. Достаточно просто потрясти камеру и всё. Напишем это сами.

1. Генерируем `InputSystem_Actions`

2. Пишем скрипт камере, который имеет публичный метод для вызова Screenshake

3. Добавим также тряску от нажатия игрока для проверки

```c#
using UnityEngine;
using UnityEngine.InputSystem;

public class CameraController : MonoBehaviour
{
    public GameObject target; // also [SerializeField]
    Vector3 prevPos;

    float shakeDuration = 0f;
    float shakeTimeLeft = 0f;
    float shakeStrength = 1f;

    InputSystem_Actions controls;
    InputAction shake;

    void Awake()
    {
        prevPos = transform.position;
        controls = new InputSystem_Actions();
        // controls.Enable(); // can be ignored due to OnEnable method
        shake = controls.Player.Jump;
    }

    public void Shake(float duration, float strength)
    {
        shakeDuration = shakeTimeLeft = duration;
        shakeStrength = strength;
    }

    void Update()
    {
        if (shake.WasPressedThisFrame())
        {
            Debug.Log("Shake");
            Shake(1f, 1f);
        }
    }

    void LateUpdate()
    {
        Vector3 newPos = prevPos;
        if (target)
        {
            newPos = target.transform.position;
            newPos.z = transform.position.z;
        }
        transform.position = prevPos = newPos;

        if (shakeTimeLeft <= 0f)
        {
            return;
        }
        float fade = shakeTimeLeft / shakeDuration;
        Vector3 offset = Random.insideUnitCircle * shakeStrength * fade;
        transform.position += offset;
        shakeTimeLeft -= Time.deltaTime; // subtracted after shake, to not get negative values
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

## 2. Particles

### 2.1. Что такое система частиц

Particle System - компонент, который выпускает много маленьких картинок (частиц) по заданным правилам. Огонь, дым, взрывы, искры, пыль из-под ног - всё это частицы.

Сама система состоит из модулей. Каждый модуль отвечает за свою часть поведения, и включать нужно только те, что нужны. Вместо того, чтобы разбирать все модули подряд, разберём два эффекта и по пути познакомимся с главными.

Создаём: `Hierarchy -> RMB -> Effects -> Particle System`.

Важно: Unity создаёт систему с `Rotation X = -90` в Transform. Это сделано для того, чтобы конус частиц смотрел вверх. Пока не трогаем.

### 2.2. Пример 1: огонь

Назовём объект `Fire` и настроим модули по порядку.

**Main** - общие настройки системы:

- `Looping` - включено, огонь горит постоянно.
- `Start Lifetime` - `0.6`. Сколько секунд живёт одна частица.
- `Start Speed` - `1.5`.
- `Start Size` - `0.4`.
- `Start Color` - оранжевый.
- `Gravity Modifier` - `-0.1`. Отрицательная гравитация поднимает частицы вверх, как горячий воздух.
- `Max Particles` - `50`. Ограничение на количество частиц, это важно для слабых компьютеров.

**Emission** - как часто появляются новые частицы:

- `Rate over Time` - `30` частиц в секунду.

**Shape** - откуда частицы вылетают и в какую сторону:

- `Shape` - `Cone` (конус).
- `Angle` - `10`. Ширина конуса: `0` значит все летят строго вверх, `45` значит широкий веер.
- `Radius` - `0.2`. Размер области, откуда они рождаются.

Чтобы почувствовать Shape, запускаем Play и во время игры двигаем `Angle` от 0 до 60 и `Radius` от 0 до 1. Видно, как форма влияет на огонь.

**Color over Lifetime** - как меняется цвет частицы за время жизни:

1. Включаем галочку и открываем градиент.
2. Слева жёлтый, посередине оранжевый, справа красный.
3. Верхние ползунки градиента отвечают за альфу (прозрачность): слева `255`, справа `0`. Тогда огонь гаснет к концу жизни.

**Size over Lifetime** - как меняется размер:

1. Включаем галочку и в кривой ставим убывание от `1` к `0`. Частица "сгорает".

**Renderer** - как рисуется:

- `Order in Layer` - ставим выше, чем у спрайтов. Иначе огонь окажется под ними и его не будет видно.
- `Material` - для огня хорошо подходит аддитивный материал: частицы складываются по яркости и выглядят светящимися. В URP это материал с шейдером `Particles/Unlit`, у которого `Surface Type = Transparent` и `Blending Mode = Additive`. Если частицы розовые, значит, материал не подходит под URP.

Если огонь выглядит слишком ровным, включаем модуль `Noise` и поднимаем `Strength` до 0.3-0.5: огонь начинает мерцать.

### 2.3. Пример 2: взрыв

Огонь горит постоянно, а взрыв происходит один раз. Тут нужна другая настройка. Дублируем `Fire` (`Ctrl+D`) и называем `Explosion`.

Меняем:

- **Transform -> Rotation** - ставим `0, 0, 0`. Для конуса поворот -90 нужен, чтобы он смотрел вверх, а для взрыва мы будем использовать круг, и он должен лежать в плоскости экрана. Если после настройки взрыв выглядит как тонкая линия, смотрим сюда в первую очередь.
- **Main -> Play On Awake** - выключаем. Взрыв должен срабатывать не при запуске игры, а по нашей команде.
- **Main -> Looping** - выключаем. Взрыв должен произойти один раз.
- **Main -> Duration** - `0.5`.
- **Main -> Start Lifetime** - `0.4`.
- **Main -> Start Speed** - `4`, лучше `Random Between Two Constants` от 3 до 6, тогда частицы летят с разной скоростью.
- **Main -> Gravity Modifier** - возвращаем в `0`.
- **Emission -> Rate over Time** - `0`.
- **Emission -> Bursts** - нажимаем `+`, ставим `Time 0`, `Count 20`. Burst означает "выпустить сразу столько частиц и всё".
- **Shape** - меняем на `Circle`, `Radius` `0.1`. Частицы разлетаются во все стороны от центра.

Выбираем `Explosion` в Hierarchy и в Scene нажимаем `Restart` в панели Particle Effect, чтобы увидеть взрыв ещё раз.

### 2.4. Запускаем взрыв из кода

Пока взрыв можно только перезапустить руками в редакторе. Напишем скрипт, который запускает его по нажатию кнопки и заодно трясёт камеру. Для кнопки возьмём прыжок (пробел).

Скрипт добавляем на тот же объект `Explosion`, на котором лежит `Particle System`.

```c#
using UnityEngine;
using UnityEngine.InputSystem;

public class Explosion : MonoBehaviour
{
    InputSystem_Actions controls;
    InputAction explode;
    Camera cam;

    void Awake()
    {

        controls = new InputSystem_Actions();
        // controls.Enable(); // can be ignored due to OnEnable method
        explode = controls.Player.Jump;
    }

    void Start()
    {
        cam = Camera.main;
        // cam.GetComponent<CameraController>().Shake(0.2f, 0.2f);
    }

    void Update()
    {
        if (explode.WasPressedThisFrame())
        {
            Debug.Log("Explode");
            GetComponent<ParticleSystem>().Play();
            cam.GetComponent<CameraController>().Shake(0.2f, 0.2f);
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

    void OnDestroy()
    {
        controls.Dispose();
    }
}
```

Что здесь происходит:

- `GetComponent<ParticleSystem>().Play()` запускает систему с самого начала. Поэтому в 2.3 мы выключали `Play On Awake`: сама по себе она ничего не делает.
- Метод `Shake` мы писали в первой части занятия. Первое число - длительность, второе - сила тряски.
- `Camera.main` ищет камеру по тегу, поэтому мы сохраняем её один раз в `Start`, а не вызываем каждый кадр.

Запускаем игру, жмём пробел: частицы разлетаются, экран трясётся. Один эффект даёт два отклика сразу. Это и есть Game Juice из прошлой лекции.

### 2.5. Подводные камни

1. **Частицы не видны.** `Order in Layer` в `Renderer` ниже, чем у спрайтов, или `Rotation` в Transform выставлен неправильно.
2. **Взрыв срабатывает при запуске игры.** Не выключили `Play On Awake`.
3. **Взрыв работает один раз и пропадает.** В `Main` стоит `Stop Action: Destroy`. Для нашего скрипта он не подходит: система удаляется вместе с объектом, а скрипт обращается к уже уничтоженному компоненту. Оставляем `None`.
4. **Частицы розовые.** Материал не подходит под URP, выберите другой в `Renderer -> Material`.
5. **При быстром повторном нажатии взрыва нет.** Вызов `Play()` на системе, которая ещё не закончила играть (`Duration` равен 0.5 секунды), может её не перезапустить. Если студенты жмут пробел чаще, чем раз в полсекунды, это нормально: подождите завершения эффекта.
6. **Много частиц на слабых компьютерах.** Выставляйте `Max Particles` и не используйте сотни частиц без необходимости.

### 2.6. Что дальше

Мы разобрали только четыре модуля: `Main`, `Emission`, `Shape`, `Color over Lifetime`. Остальных ещё много: `Velocity over Lifetime`, `Rotation over Lifetime`, `Trails`, `Collision`, `Sub Emitters` и другие.

В своей игре взрыв обычно создают в месте события, например в позиции убитого врага: делаем эффект префабом и вызываем `Instantiate(explosionPrefab, position, Quaternion.identity)`. В таком случае у системы ставится `Stop Action: Destroy`, чтобы объекты не копились на сцене.

Самый эффективный способ изучить остальные модули - поиграться самим. Дома или на практике сделайте несколько эффектов, меняя Shape и остальные настройки, и посмотрите, что получится. Идеи:

- Дым над костром (серые частицы, большой размер, медленная скорость)
- Искры, вылетающие из-под ног при приземлении
- Эффект подбора монеты или предмета
- Пыль при беге

## Итого

По итогу дети должны были научиться:

- Делать тряску экрана через смещение камеры
- Создавать систему частиц и настраивать основные модули
- Различать постоянный эффект (огонь) и одноразовый (взрыв с Burst)
- Запускать эффект из кода
