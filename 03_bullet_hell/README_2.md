# Лекция 3 - 2

Продолжение 3ей лекции и написания bullet hell-a. Фокус на ии врагов, спавнере и FSM.

## Темы Урока

1. Добавляем врагов в игру

2. Добавляем спавнер врагов

3. Добавляем больше врагов используя FSM

## 1. Добавляем врагов в игру

### 1.1. Создаём префаб врага и пули

Первым делом создадим два префаба - врага и пули для врагов.

Начнём с пули, так как она проще - нажимаем на PlayerBullet префаб в проекте, Ctrl+D.
Продублировав пулю мы меняем ей цвет на красный и PhysicsLayer на Enemy.
Также надо поменять скорость меньше чем скорость игрока, так это сделает Bullet Hell легче и интереснее, ведь можно будет уворачиваться от пуль.

Далее для создания BasicEnemy можем повторить такие же действия с дублированием. Дублируем игрока, меняем цвет и PhysicsLayer.
Также удаляем скрипты игрока, оставляя только скрипт компоненты здоровья.

Я бы также вынес бы все префабы и скрипты врагов в отдельные поддиректории названные Enemies.
Если до этого не было сделано, то также добавим директорию для всех префабов пуль (для скриптов не надо, так как у нас один скрипт для всех пуль).

### 1.2. Пишем код врагу

Начнём с того, что враг может. Он может идти и стрелять. Отлично, тогда так и напишем в скрипте врага - враг идёт на игрока и стреляет в игрока предположим раз в секунду.

Сразу уточню - `protected` и `virtual` ключевые слова нужны будут позже для наследования.

```c#
using UnityEngine;

public class BasicEnemyAI : MonoBehaviour
{
    [SerializeField] protected GameObject enemyBulletPrefab;
    [SerializeField] protected float movementSpeed = 1f;
    [SerializeField] protected float reloadDuration = 1f;
    protected GameObject player;
    protected HealthComponent playerHealth;
    protected float reloadRemaining;
    protected Rigidbody2D body;
    protected HealthComponent health;


    void Awake()
    {
        body = GetComponent<Rigidbody2D>();
        health = GetComponent<HealthComponent>();
        health.Damaged += OnDamaged;
        health.Died += OnDeath;
        reloadRemaining = reloadDuration;
    }

    void Start()
    {
        player = GameObject.FindGameObjectWithTag("Player"); // we will fix this later, but for now its here
        if (player != null) playerHealth = player.GetComponent<HealthComponent>();
    }

    void FixedUpdate()
    {
        // Stop thinking if player despawns or dies
        if (player == null || playerHealth == null || playerHealth.IsDead())
        {
            body.linearVelocity = Vector2.zero;
            return;
        }

        reloadRemaining = Mathf.Clamp(reloadRemaining - Time.fixedDeltaTime, 0f, reloadDuration);
        Think();
    }

    // Think acts as an overridable method
    // For Updating enemy behaviour
    // By default will follow the player and shoot whenever he can
    virtual protected void Think()
    {
        Move();
        Attack();
    }

    // Move by default moves towards the player
    // Can be overriden for new behaviour
    virtual protected void Move()
    {
        Vector2 dir = Vector2.Normalize(player.transform.position - transform.position);
        body.linearVelocity = dir * movementSpeed;
    }

    // Attack the player
    // By default shoots the bullet, but can be overriden
    // The reload is handled in the FixedUpdate
    virtual protected void Attack()
    {
        if (reloadRemaining <= 0f)
        {
            reloadRemaining = reloadDuration;

            Vector2 dir = Vector2.Normalize(player.transform.position - transform.position);
            GameObject obj = Instantiate(enemyBulletPrefab, transform.position, transform.rotation);
            Bullet script = obj.GetComponent<Bullet>();
            if (script == null) return;
            script.dir = dir;
        }
    }

    virtual protected void OnDamaged()
    {
        Debug.Log(string.Format("HP: {0} / {1} = {2}%", health.GetHealth(), health.GetMaxHealth(), health.GetHealth() * 100 / health.GetMaxHealth()));
    }

    virtual protected void OnDeath()
    {
        health.Damaged -= OnDamaged;
        health.Died -= OnDeath;
        Destroy(gameObject);
    }
}
```

### 1.3. Трудности в написании врагов

Важно рассмотреть, что является главными сложностями написания врагов.
Это навигация в мире. Просто идти вперёд игнорируя препятствия и других врагов это легко, а заставить их найти игрока в лабиринте, не игнорируя препятствия и других врагов крайне сложно. Навигацию пока оставим и подумаем про следующую сложную проблему - поведение врагов.

Для примера возьмём игру Ready Or Not. В ней мы играем за спецназ выполняя миссии и спасая мирных граждан. Все NPC, будь то заложники или преступники имеют очень большое кол-во поведений. Например гражданский может быть сравнительно спокоен, напуган, паниковать или даже грубить, если мы пришли на его территорию. В зависимости от наших действий его поведение может меняться. Например много выстрелов может вызвать стресс.

Реализовывать это огромными if-else выражениями крайне сложно, но на помощь приходит Finite State Machine, сокращённо FSM.
Про него поговорим после написания спавнера врагов.

## 2. Добавляем спавнер врагов

Спавнер будет работать на интервалах. После каждых пускай будет 3ёх секундах спавним врага.
Вопрос, где спавнить. Я думаю стоит расставить несколько точек спавна с SpriteRenderer-ом для обозначения этих мест. В SpriteRenderer-е ставим Order In Layer на -2, чтобы точка спавна была позади всех врагов и пуль.

Таким образом скрипт будет состоять из таймера + выбора позиции для спавна и соответственно самого спавна. Рассмотрим код.

```c#
using UnityEngine;

public class EnemySpawner : MonoBehaviour
{
    [SerializeField] float respawnDuration = 3f;
    float respawnRemaining;
    [SerializeField] GameObject[] enemyPrefabs;
    GameObject[] spawnpoints;
    GameObject player;
    HealthComponent playerHealth;

    void Start()
    {
        spawnpoints = GameObject.FindGameObjectsWithTag("Spawnpoint");
        player = GameObject.FindGameObjectWithTag("Player");
        if (player != null) playerHealth = player.GetComponent<HealthComponent>();
        respawnRemaining = respawnDuration;
    }

    void FixedUpdate()
    {
        // Stop everything is player despawned or is dead
        if (player == null || playerHealth == null || playerHealth.IsDead()) return;

        respawnRemaining -= Time.fixedDeltaTime;
        if (respawnRemaining <= 0f)
        {
            respawnRemaining = respawnDuration;

            if (spawnpoints.Length <= 0) return;
            GameObject selectedSpawn = spawnpoints[Random.Range(0, spawnpoints.Length)];
            if (selectedSpawn == null) return;

            // Random.Range(int) -> end exclusive
            // Random.Range(float) -> end inclusive

            if (enemyPrefabs.Length <= 0) return;
            GameObject selectedEnemy = enemyPrefabs[Random.Range(0, enemyPrefabs.Length)];
            if (selectedEnemy == null) return;

            Instantiate(selectedEnemy, selectedSpawn.transform.position, selectedSpawn.transform.rotation);
        }
    }
}
```

Как мы видим, врагов он просит как массив GameObject-ов в SerializeField. Добавляем врагов оттуда и тестим.

## 3. Добавляем больше врагов используя FSM

### 3.1. Добавляем нового врага

Отлично. Теперь игра по большой части готова. Попробуем её расширить добавив ещё одного врага.

Начнём с самого простого, создадим такого же врага - снайпера. У него сильнее и быстрее пуля, но сам враг пускай будет медленней и менее живучий.

1. Дублируем пулю врага и называем `SniperEnemyBullet`. Поменяем ей цвет, увеличим урон и скорость.

2. Дублируем врага и называем `SniperEnemy`. Меняем ему цвет, меняем ему пулю на новую, уменьшаем ему скорость стрельбы и передвижения.

3. Добавляем нового врага в `EnemySpawner`.

Готово, новый враг добавлен. Однако хотелось бы у него поменять ИИ для более разнообразного геймплея.
Попробуем ранее упомянутую технику FSM.

### 3.2. FSM как способ написания ИИ врагов

Принцип FSM крайне простой. В FixedUpdate враг имеет switch-case блок. Каждый case это отдельное состояние, в котором может быть враг и которое обрабатывается отдельно. Пример - патрулирование, преследование, атака. Далее остаётся задать условия перехода из одного состояния в другие. Пример - патрулирование переходит в преследование, если цель была замечена, а преследование переходит атаку, если враг подошёл очень близко.

Подумаем теперь, как снайпер должен себя вести. Тут очень хорошо подходит нарисовать диаграмму состояний и переходов между ними.

1. Moving state - снайпер идёт до нас и не стреляет.

2. Shooting state - снайпер стреляет в нас и не передвигается.

3. Переход Moving -> Shooting - враг подошёл достаточно близко к игроку.

4. Переход Shooting -> Moving - игрок ушёл от игрока достаточно далеко (важно что расстояние хорошо бы сделать больше чем расстояние начала стрельбы).

Отлично, запрограммировать это легко, но перед этим - FSM очень часто встречается в играх и не только в ИИ врагов. Анимации, состояния игрока, состояния уровня могут часто быть реализованы с помощью FSM, поэтому очень важно запомнить эту технику на будущее.

### 3.3. FSM код врага

Тут используем наследования от врага, чтобы не копировать код атаки, получения объекта игрока и передвижения. Для этого большая часть полей и методов была `protected` и `virtual`.

Сам код простой, у нас есть `STATE`, который говорит что делать + смотрим надо ли делать переход в другое состояние.

```c#
using UnityEngine;

// Inherits everything that BasicEnemyAI has
// But can override certain methods
// We will modify `Think()` method
public class SniperEnemyAI : BasicEnemyAI
{
    enum STATE
    {
        Moving,
        Shooting,
    };

    STATE currentState = STATE.Moving;

    // When enemy transitions from Moving to Shooting state
    [SerializeField] float shootingDistance = 6f;

    // When enemy transitions from Shooting to Moving state
    [SerializeField] float movingDistance = 7f;

    override protected void Think()
    {
        float dist = Vector2.Distance(player.transform.position, transform.position);
        switch (currentState)
        {
            case STATE.Moving:
                HandleMovingState(dist);
                break;
            case STATE.Shooting:
                HandleShootingState(dist);
                break;
        }
    }

    void HandleMovingState(float dist)
    {
        Move(); // use default enemy movement method
        if (dist <= shootingDistance)
        {
            currentState = STATE.Shooting;
        }
    }

    void HandleShootingState(float dist)
    {
        body.linearVelocity = Vector2.zero;
        Attack(); // use default enemy shooting method
        if (dist >= movingDistance)
        {
            currentState = STATE.Moving;
        }
    }
}
```

## Итого

На этом 2ую часть лекции можно закончить.
По итогу дети должны были научится:

- Написать ИИ врага
- Написать спавнер
- Понять и применить FSM
- Познакомиться с наследованием на практике

[Github ссылка на готовый Bullet Hell.](https://github.com/TrueHopolok/unity_bullet_hell)

## Домашние / дополнительные задания

1. Добавить рестарт сцены по нажатию R кнопки.
2. Добавить счётчик убитых врагов.
3. Добавить таймер, сколько игрок выжил по времени.
4. Добавить врага с FSM, который убегает при получение большого кол-ва урона.
5. Добавить текст, который появляется при смерти с надписью - "Press R to restart".

[Github ветка с выполненными заданиями.](https://github.com/TrueHopolok/unity_bullet_hell/tree/hw-completed)
