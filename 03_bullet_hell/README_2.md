# Лекция 3 - 2

Продолжение 3ей лекции и написания bullet hell-a. Фокус на // todo

## Темы Урока

// todo

## 1. Добавляем врагов в игру

### 1.1. Создаём префаб врага и пули

Первым делом создадим два префаба - врага и пули для врагов.

Начнём с пули, так как она проще - нажимаем на PlayerBullet префаб в проекте, Ctrl+D.
Продублировав пулю мы меняем ей цвет на красный и PhysicsLayer на Enemy.
Также надо поменять скорость меньше чем скорость игрока, так это сделает Bullet Hell легче и интереснее, ведь можно будет уворачиватся от пуль.

Далее для создания BasicEnemy можем повторить такие же действия с дублированием. Дублируем игрока, меняем цвет и PhysicsLayer.
Также удаляем скрипты игрока, оставляя только скрипт компоненты здоровья.

Я бы также вынес бы все префабы и скрипты врагов в отдельные поддиректории названные Enemies.

### 1.2. Пишем код врагу

// todo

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

### 1.3. Рассмотрим FSM как способ написания врагов

// todo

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
