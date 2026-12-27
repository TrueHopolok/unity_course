# Лекция 3 - 1

Делаем Top Down 2D Bullet Hell. Знакомимся с physics layers, идеей компонент и event-ами.

## Темы Урока

1. Создаём и настраиваем проект

2. Пишем скрипт игрока

3. Компонента здоровья

## 1. Создаём и настраиваем проект

1. Открываем Unity Hub и создаём Universal 2D проект.
2. Такие файлы как `UniversalRP`, `InputSystem_Actions` и т.д. переносим в директорию `Settings`
3. Переименовываем файл `InputSystem_Actions` в `InputControls` как мы делали на прошлом занятие.
4. Генерируем класс `InputControls` для последующей работы с ним.
5. В директории `Assets` добавляем ещё 2 директории - `Prefabs` и `Scripts` для prefab-ов и исходного кода соответственно.

## 2. Пишем скрипт игрока

Из чего будет состоять игрок.

**Основные скрипты игрока:**

- Передвижение
- Стрельба
- Здоровье

**Unity компоненты:**

- `SpriteRenderer` - тут я поменял бы цвет на жёлтый, и размеры 0.5 scale.
- `BoxCollider2D`
- `RigidBody2D` - тут отключаем гравитацию, блокируем Z-rotation, а далее создаём и добавляем `PhysicsMaterial2D` для отключения трения (вспоминаем прошлое занятие и столкновение со стенками).

Про здоровье стоит подумать отдельно, пока что займёмся передвижением и стрельбой.

### 2.1. Передвижение

Передвижение игрока очень просто пишется для top-down view. Считываем значения инпута, нормализуем для того, чтобы избежать увеличенной диагональной скорости (как пример можно привести Undertale в котором есть такой баг).

```c#
using UnityEngine;
using UnityEngine.InputSystem;

public class PlayerMovement : MonoBehaviour
{
    [SerializeField] float movementSpeed = 5f;
    InputControls controls;
    InputAction moveAction;
    Rigidbody2D body;

    void Awake()
    {
        controls = new InputControls();
        moveAction = controls.Player.Move;
        body = GetComponent<Rigidbody2D>();
        // body.gravityScale = 0f; // can also be disabled in the editor
    }

    void FixedUpdate()
    {
        body.linearVelocity = Vector2.Normalize(moveAction.ReadValue<Vector2>()) * movementSpeed;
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

Далее просто расставляем стенки вокруг игрока добавив Static Sprite-ы и готово. Запускаем и проверяем работает ли.

### 2.2. Добавляем игроку стрельбу

Первым делом для стрельбы надо сделать пулю. Сделаем скрипт один общий как для пуль игрока, так и для пуль врагов. А раздели где чья пуля путём создания разных префабов.

Начнём с создания префаба пули игрока.
Добавляем ему следующие компоненты:

- `SpriteRenderer` - сделаем зелёный кружок. Уменьшим scale объекта до 0.2. Также, чтобы пуля не было видна над игроком, меняем `Order in Layer` на -1.
- `CircleCollider2D`
- `RigidBody2D` - отключаем гравитацию и я также заблокировал Z-rotation.

Далее пишем 2 скрипта. Первый для полёта пули, второй для стрельбы этой пули из игрока.

```c#
using UnityEngine;
using UnityEngine.InputSystem;


public class Bullet : MonoBehaviour
{
    [SerializeField] public int dmg = 1;
    [SerializeField] public float speed = 10f;
    public Vector2 dir = Vector2.right; // will be set on creation by player

    // Awake will run too quickly, thus causing
    // Caller to miss the chance to set dir to required value
    void Start()
    {
        Rigidbody2D body = GetComponent<Rigidbody2D>();
        dir = Vector2.Normalize(dir);
        body.linearVelocity = dir * speed;
    }

    void OnCollisionEnter2D(Collision2D collision)
    {
        GameObject obj = collision.gameObject;
        // think about applying dmg
        Destroy(gameObject); // despawn self
    }
}
```

```c#
using UnityEngine;
using UnityEngine.InputSystem;

public class PlayerAttack : MonoBehaviour
{
    [SerializeField] GameObject playerBulletPrefab;
    [SerializeField] bool attackAutomatically = false;
    InputControls controls;
    InputAction attackAction;
    bool attackQueued = false;

    void Awake()
    {
        controls = new InputControls();
        attackAction = controls.Player.Attack;
    }

    void Update()
    {
        attackQueued = attackQueued || attackAutomatically || attackAction.WasPressedThisFrame();
    }

    void FixedUpdate()
    {
        if (!attackQueued) return;
        attackQueued = false;

        GameObject obj = Instantiate(playerBulletPrefab, transform.position, transform.rotation);
        Bullet script = obj.GetComponent<Bullet>();
        if (script == null) return;

        // get mouse position on screen, but it may differ in the world
        Vector3 mouseScreenPos = Mouse.current.position.ReadValue();

        // get mouse position in the world coordinates
        Vector3 mouseWorldPos = Camera.main.ScreenToWorldPoint(
            new Vector3(mouseScreenPos.x, mouseScreenPos.y, Camera.main.nearClipPlane)
        );

        // get mouse position relative to current object
        script.dir = Vector2.Normalize(mouseWorldPos - transform.position);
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

Прицепляем скрипты к пуле и игроку соответственно и пробуем. Должно быть так, что пули не видно, хотя она спавнится. Как вариант, можно дать чуток подебагать детям и посмотреть, что не так.

### 2.3. Physics Layers

Проблема - пуля и игрока сталкиваются и далее пуля удаляется из сцены.
Решение - Physics layers.

Работают крайне просто.

1. Сверху в инспекторе каждого объекта есть параметр `Layer` - слой. Параметр означает, на каком слою находится коллайдеры объекта. Сам слой это один бит. Всего слоёв может быть 32 как битов в int-е.
2. Для добавления нового слоя - `Edit -> Project Settings -> Tags and Layers` или в инспекторе объекта при выборе слоя нажать `Add Layer...`.
3. Теперь самое важное понятие, что с чем сталкивается. Это можно настроить послойно - `Edit -> Project Settings -> Physics2D -> Layer Collision Matrix`.
4. Также можно добавить исключения в самом коллайдере.
   - `Include Layers` - какие слои точно надо рассмотреть вне зависимости от матрицы слоёв.
   - `Exclude Layers` - какие слои точно надо игнорировать вне зависимости от матрицы слоёв.
   - `Layer Override Priority` - если два объекта имеют конфликтующие `overrides`, то объект с большим приоритетом будет использоваться за основу. В случае одинакового приоритета объект будет выбран фактически случайно.

Что мы сделаем для пули и игрока. Добавим их в один слой и назовём его Player. Далее в LayerCollisionMatrix отключим коллизию между Player объектами.

На будущее также создадим слой Enemy, с точно таким же условие игнорирования объектов слоя Enemy.

Тестим пулю, теперь она должна отлично работать и лететь до стен карты.

## 3. Компонента здоровья

### 3.1. Почему нам нужна компонента, как её реализовывать и что такое Event-ы

Unity любит композицию, то есть создавать и использовать компоненты вместо наследования.
Это позволяет многократно использовать и смешивать разные компоненты при этом не заставляя добавлять лишний overhead который идёт с наследованием (пример плохого наследования Entity has health -> Entity killable / Entity invincible).

Тут как раз подходит реализация здоровья как компоненты.

Что нужно такой компоненте - макс здоровье, текущее здоровье и метод для вычета здоровья.
Тут стоит задать вопрос детям - а как по простому соединить компоненты между собой?
Зачем, например для того, чтобы отключить стрельбу на секунду при получении урона или отключить инпут при смерти, чтобы проиграть анимацию смерти, а не сразу деспавнить объект.

Для этого существуют Event-ы или по русски События. На первый взгляд очень не простая вещь, однако на самом деле это очень простой механизм позволяющий разным скриптам активно и быстро общаться между собой.

В любой момент в коде функции могут подписаться на событие. Далее функции будут выполняться каждый раз, когда событие было вызвано.

```c#
// Объявление события
public event Action OnDeath;

// Вызов события, ничего не выполнилось
OnDeath?.Invoke();

// Подписка
health.OnDeath += HandleDeath;

// Вызов события, выполнилась функция HandleDeath
OnDeath?.Invoke();

// Отписка (обязательно надо поставить перед удалением объекта,
// чтобы не было такого, что событие вызывает метод на несуществующем объекте)
health.OnDeath -= HandleDeath;

// Вызов события, ничего не выполнилось
OnDeath?.Invoke();
```

### 3.2. Пишем скрипт для компоненты и добавляем её в игрока

```c#
using System;
using UnityEngine;

public class HealthComponent : MonoBehaviour
{
    [SerializeField] int maxHealth = 2;
    int health;
    public event Action Damaged;
    public event Action Died;

    void Awake()
    {
        maxHealth = maxHealth > 0 ? maxHealth : 1;
        health = maxHealth;
    }

    public bool IsDead()
    {
        return health <= 0;
    }

    public int GetHealth()
    {
        return health;
    }

    public int GetMaxHealth()
    {
        return maxHealth;
    }

    public void TakeDamage(int dmg)
    {
        if (health <= 0 || dmg <= 0) return;
        health = Mathf.Max(health - dmg, 0);
        if (health > 0) Damaged?.Invoke();
        else Died?.Invoke();
    }
}
```

```c#
using UnityEngine;

public class PlayerMovement : MonoBehaviour
{
    void Start()
    {
        GetComponent<HealthComponent>().Died += OnDeath; // subscribe
    }

    void OnDeath()
    {
        GetComponent<HealthComponent>().Died -= OnDeath; // unsubscribe
        body.bodyType = RigidbodyType2D.Static; // disables all movements
        enabled = false;
    }
}
```

```c#
using UnityEngine;

public class PlayerAttack : MonoBehaviour
{
    void Start()
    {
        GetComponent<HealthComponent>().Died += OnDeath; // subscribe
    }

    void OnDeath()
    {
        GetComponent<HealthComponent>().Died -= OnDeath; // unsubscribe
        enabled = false;
    }
}
```

### 3.3. Тестируем компоненту на враге Dummy

Для тестирования сделаем манекен или по другому Dummy врага.

Создаём префаб, добавляем ему:

- SpriteRenderer
- BoxCollider2D
- Physics Layer set to Enemy
- HealthComponent script

И далее пишем ему ещё один скрипт.

```c#
using UnityEngine;

public class DummyController : MonoBehaviour
{
    HealthComponent health;

    void Awake()
    {
        health = GetComponent<HealthComponent>();
        health.Damaged += OnDamaged;
        health.Died += OnDeath;
    }

    void OnDamaged()
    {
        Debug.Log(string.Format("HP: {0} / {1} = {2}%", health.GetHealth(), health.GetMaxHealth(), health.GetHealth() * 100 / health.GetMaxHealth()));
    }

    void OnDeath()
    {
        health.Damaged -= OnDamaged;
        health.Died -= OnDeath;
        OnDamaged();
        Destroy(gameObject);
    }
}
```

Если запустить, то пули будут попадать во врага, но с ним ничего не будет.
Это потому что пуля всё ещё не наносит урон. Обновим у неё метод `OnCollision2D` двумя строчками.

```c#
using UnityEngine;

// finish collision handling in Bullet script
public class Bullet : MonoBehaviour
{
   void OnCollisionEnter2D(Collision2D collision)
   {
      GameObject obj = collision.gameObject;
      HealthComponent health = obj.GetComponent<HealthComponent>();
      if (health) health.TakeDamage(dmg);
      Destroy(gameObject); // despawn self
   }
}
```

## Итого

На этом 1ую часть лекции можно закончить.
По итогу дети должны были научится:

- Написать игрока
- Написать стрельбу
- Понять что такое Event-ы
- Написать компоненту здоровья
