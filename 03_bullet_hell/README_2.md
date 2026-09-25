# Лекция 3 - 2

Продолжение 3ей лекции и написания bullet hell-a. Фокус на // todo

## Темы Урока

// todo

## 1. Добавляем врагов в игру

### 1.1. Создаём префаб врага и пули

Первым делом создадим два префаба - врага и пули для врагов.

Начнём с пули, так как она проще - нажимаем на PlayerBullet префаб в проекте, Ctrl+D.
Продублировав пулю мы меняем ей цвет на красный и PhysicsLayer на Enemy.
Также надо поменять скорость меньше чем скорость игрока, так это сделает Bullet Hell легче и интереснее, ведь можно будет уворачиваться от пуль.

Далее для создания BasicEnemy можем повторить такие же действия с дублированием. Дублируем игрока, меняем цвет и PhysicsLayer.
Также удаляем скрипты игрока, оставляя только скрипт компоненты здоровья.

Я бы также вынес бы все префабы и скрипты врагов в отдельные поддиректории названные Enemies.

### 1.2. Пишем код врагу

Начнём с того, что враг может. Он может идти и стрелять. Отлично, тогда так и напишем в скрипте врага - враг идёт на игрока и стреляет в игрока предположим раз в секунду.

```c#
using UnityEngine;

public class BasicEnemyAI : MonoBehaviour
{
    [SerializeField] GameObject enemyBulletPrefab;
    [SerializeField] float movementSpeed = 1f;
    [SerializeField] float reloadDuration = 1f;
    GameObject player;
    HealthComponent playerHealth;
    float reloadRemaining;
    Rigidbody2D body;
    HealthComponent health;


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
        if (player == null || playerHealth == null || playerHealth.IsDead())
        {
            body.linearVelocity = Vector2.zero;
            return;
        }

        Vector2 dir = Vector2.Normalize(player.transform.position - transform.position);
        body.linearVelocity = dir * movementSpeed;

        reloadRemaining -= Time.fixedDeltaTime;
        if (reloadRemaining <= 0f)
        {
            reloadRemaining = reloadDuration;

            GameObject obj = Instantiate(enemyBulletPrefab, transform.position, transform.rotation);
            Bullet script = obj.GetComponent<Bullet>();
            if (script == null) return;
            script.dir = dir;
        }
    }

    void OnDamaged()
    {
        Debug.Log(string.Format("HP: {0} / {1} = {2}%", health.GetHealth(), health.GetMaxHealth(), health.GetHealth() * 100 / health.GetMaxHealth()));
    }

    void OnDeath()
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

Для примера возьмём игру Ready Or Not. В ней мы играем за спецназ выполняя миссии и спасая мирных граждан. Все NPC, будь то заложники или преступники имеют очень большое кол-во поведений. Например гражданский может быть сравнительно спокоен, напуган, паниковать или даже грубить, если мы пришли у нему на территорию. В зависимости от наших действий его поведение может меняться. Например много выстрелов может вызвать стресс.

Реализовывать это огромными if-else выражениями крайне сложно, но на помощь приходит Finite State Machine, сокращённо FSM.

### 1.4. Рассмотрим FSM как способ написания врагов

Принцип FSM крайне простой. В FixedUpdate враг имеет switch-case блок. Каждый case это отдельное состояние, в котором может быть враг и которое обрабатывается отдельно. Пример - патрулирование, преследование, атака. Далее остаётся задать условия перехода из одного состояния в другие. Пример - патрулирование переходит в преследование, если цель была замечена, а преследование переходит атаку, если враг подошёл очень близко.

Код мы рассматривать не будем, но задание на практику будет написать очень простую FSM-ку.

## 2. Добавляем спавнер врагов

// todo расскажем про то как код сделан + как мы реализуем спавнеры
// todo Random.Range for float -> inclusive, for int -> exclusive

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
        playerHealth = player.GetComponent<HealthComponent>();
        respawnRemaining = respawnDuration;
    }

    void FixedUpdate()
    {
        if (player == null || playerHealth == null || playerHealth.IsDead()) return;

        respawnRemaining -= Time.fixedDeltaTime;
        if (respawnRemaining <= 0f)
        {
            respawnRemaining = respawnDuration;

            if (spawnpoints.Length <= 0) return;
            GameObject selectedSpawn = spawnpoints[Random.Range(0, spawnpoints.Length)];
            if (selectedSpawn == null) return;

            if (enemyPrefabs.Length <= 0) return;
            GameObject selectedEnemy = enemyPrefabs[Random.Range(0, enemyPrefabs.Length)];
            if (selectedEnemy == null) return;

            Instantiate(selectedEnemy, selectedSpawn.transform.position, selectedSpawn.transform.rotation);
        }
    }
}
```

## 3. Добавляем анимации игроку и врагам

// todo

Тут добавим максимально простые анимации:

- Подсветка при получении урона
- Анимация смерти == постоянное свечение красным
- При выстреле можно добавить или sprite sheet для этого либо даже просто небольшое увеличение яркости

## Итого

На этом 2ую часть лекции можно закончить.
По итогу дети должны были научится:

// todo

[Github ссылка на готовый Bullet Hell.](https://github.com/TrueHopolok/unity_bullet_hell)

## Домашние / дополнительные задания

// todo

[Github ветка с выполненными заданиями.](https://github.com/TrueHopolok/unity_bullet_hell/tree/hw-completed)
