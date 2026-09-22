# Лекция 3 - 1

Делаем Top Down 2D Bullet Hell. Знакомимся с physics layers, идеей компонент и event-ами.

## Темы Урока

1. Создаём и настраиваем проект

2. Пишем скрипт игрока

3. Компонента здоровья

## 1. Создаём и настраиваем проект

1. Открываем Unity Hub и создаём Universal 2D проект.
2. Такие файлы как `UniversalRP`, `InputSystem_Actions` и т.д. переносим в директорию `Settings`
3. Переименовываем файл `InputSystemActions` в `InputControls` как мы делали на прошлом занятие.
4. Генерируем класс `InputControls` для последующей работы с ним.
5. В директории `Assets` добавляем ещё 2 директории - `Prefabs` и `Scripts` для prefab-ов и исходного кода соответственно.

## 2. Пишем скрипт игрока

### 2.1. Передвижение

// todo компоненты на игрока + базовое передвижение top down + стенки карты

```c#
using UnityEngine;
using UnityEngine.InputSystem;

public class PlayerController : MonoBehaviour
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

### 2.2. Добавляем игроку стрельбу

// todo пуля префаб (render layer) + спавн пули из центра спрайта игрока + диспавн пули при столкновение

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
        PlayerBullet script = obj.GetComponent<PlayerBullet>();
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

### 2.3. Physics Layers

Работают крайне просто.

1. Сверху в инспекторе каждого объекта есть параметр `Layer` - слой. Параметр означает, на каком слою находится коллайдеры объекта. Сам слой это один бит. Всего слоёв может быть 32 как битов в int-е.
2. Для добавления нового слоя - `Edit -> Project Settings -> Tags and Layers` или в инспекторе объекта при выборе слоя нажать `Add Layer...`.
3. Теперь самое важное понятие, что с чем сталкивается. Это можно настроить послойно - `Edit -> Project Settings -> Physics2D -> Layer Collision Matrix`.
4. Также можно добавить исключения в самом коллайдере.
   - `Include Layers` - какие слои точно надо рассмотреть вне зависимости от матрицы слоёв.
   - `Exclude Layers` - какие слои точно надо игнорировать вне зависимости от матрицы слоёв.
   - `Layer Override Priority` - если два объекта имеют конфликтующие `overrides`, то объект с большим приоритетом будет использоваться за основу. В случае одинакового приоритета объект будет выбран фактически случайно.

// todo фиксим деспавн пули сразу при спавне

## 3. Компонента здоровья

// todo Event-ы + компонента со здоровьем + при смерти деспавн, потому что могу

### 3.1. Почему нам нужна компонента, как её реализовывать и что такое Event-ы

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

// this part goes to both player scripts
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
