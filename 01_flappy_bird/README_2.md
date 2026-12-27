# Лекция 1 - 2

Продолжение 1-й лекции и написания Flappy Bird-а.

## Темы урока

1. Prefab-ы и KillArea

2. Обновляем птичку для геймовера

3. Трубы и Спавн Prefab-ов

4. Добавляем счёт

## 1. Prefab-ы и KillArea

### 1.1. Что такое Prefab-ы

- `Scene` - игровые объекты, которые содержат игру / все объекты, которые участвуют в игре.

- `GameObject` - базовая единица в движке. По сути всё что угодно, что есть в игре.

- `Prefab` - тот же самый объект, но который будут спавнить и/или то, что будет использоваться в большом кол-ве. Например враги, пули, бочки и т.д.

Как пример мы сделаем `KillArea` Prefab для потолка, пола и труб.

Почему именно `KillArea` отвечает за совпадение коллизии, а не птичка?
Если птичка будет отвечать за проверку коллизии для всех игровых объектов, то получится огромный список, который надо будет проверять.
Если каждый триггер сам за себя отвечает, то найти и изменить 1 вид триггера очень легко и быстро.

### 1.2. Создание KillArea

1. Первое, надо добавить `CircleCollider2D` для птички, чтобы её можно было задетектить.

2. Создадим директорию `Prefabs`.

3. ЛКМ по директории, `Create -> Scenes -> Prefab`.

4. Выбираем `KillArea` и добавляем ей `BoxCollider2D` и выбираем флаг `isTrigger`.

5. Создаём скрипт для `KillArea` называя его так же и открываем для редактирования.

### 1.3. Пишем Скрипт

Тут мы познакомимся с message methods на примере [Collider-ов](https://docs.unity3d.com/ScriptReference/BoxCollider2D.html).

Что это такое? Это виртуальные методы, которые будут вызваны по срабатыванию сигнала. По сути это метод, который уже подписан к сигналу.

Как это использовать? Вместо того, чтобы получать компонент, искать его сигнал и привязывать свой метод, можно сразу написать подготовленный метод.

```c#
using UnityEngine;

public class KillArea : MonoBehaviour
{
    void OnTriggerEnter2D(Collider2D other)
    {
        GameObject obj = other.gameObject;
        Debug.Log("Trigger entered by: " + obj.name);

        if (other.CompareTag("Player"))
        {
            Debug.Log("This object was a player");
            // if (obj.TryGetComponent<BirdDeath>(out BirdDeath animator))
            // {
            //     animator.Die();
            // }
        }
    }
}
```

Теперь можем добавить `KillArea` куда-нибудь на сцену и проверить, детектится ли птичка.

Далее также добавим тэг `Player` для птички в инспекторе и ещё раз проверим, детектится ли птичка.

### 1.4. Отображение Коллайдера

Добавим возможность видеть коллайдер путём добавления компоненты с примитивной фигурой.

1. Выбираем `KillArea` для редактирования.

2. В верхней панели нажимаем `GameObject -> 2D Objects -> Sprites -> Square`.

3. Это добавит `Square` в иерархию объектов.

4. Центрируем и проверяем размеры. Они должны совпадать.

Тут также важен порядок рендера. Если сейчас запустить, то видно, что триггер находится поверх птички.
Это можно исправить увеличив приоритет рендера птички на значение больше чем триггер (дефолт=0, так что ставим на 1).

## 2. Обновляем птичку для геймовера

Теперь реализуем смерть птички. Так как это значительно сильно отличается от обычного управления, стоит сделать новый скрипт.
Один Объект может спокойно содержать несколько скриптов одновременно. Создаём скрипт `BirdDeath` и добавляем его к птичке.
Также думаю стоит переименовать оригинальный файл и класс `Bird` в `BirdInput` для понимания кода (как раз тренировка работы с редактором).

Идея скрипта - при вызове `Die` метода, он отключает управление и коллизию, подкидывает птичку и бесконечно роняет её вниз.

```c#
using UnityEngine;

public class BirdDeath : MonoBehaviour
{
    [SerializeField] float deathVelocity = 20f;
    [SerializeField] float extraGravityForce = -80f;
    BirdInput birdInput;
    Rigidbody2D rigidBody;
    Collider2D birdCollider;

    void Awake()
    {
        birdInput = GetComponent<BirdInput>();
        rigidBody = GetComponent<Rigidbody2D>();
        birdCollider = GetComponent<CircleCollider2D>();
    }

    public void Die()
    {
        Debug.Log("Bird died");

        // This disables all Update calls
        // This includes: Update, FixedUpdate, LateUpdate, OnGUI
        birdInput.enabled = false;                  // disable input
        birdCollider.enabled = false;               // disable further collision
        enabled = true;                             // enable this script FixedUpdate
        rigidBody.linearVelocityY = deathVelocity;  // set initial velocity
    }

    // Only called if object is enabled
    // Change this script default state to disabled
    void FixedUpdate()
    {
        // Add extra gravity so on death bird would fall faster
        rigidBody.AddForceY(extraGravityForce);
    }
}
```

Не забываем раскомментировать код в `KillArea` для вызова `Die` метода и готово. Птичка имеет Game Over.

Также можно добавить 2-й `KillArea` чтобы у нас появился как пол так и потолок.

## 3. Трубы и Спавн Prefab-ов

### 3.1. Как добавить трубы?

Вначале подумаем, что они должны делать.

1. Они состоят из двух `KillArea`, что означает, что сама труба это отдельный объект содержащий 2 `KillArea`.

2. Они двигаются влево, что можно легко реализовать с помощью скрипта.

3. Посередине они имеют триггер для добавления очков (его мы реализуем позже).

4. Они спавнятся бесконечно, что означает, что сами трубы это Prefab-ы, которые будут спавниться от `TubeSpawner` объекта.

Начнём реализацию с каждого пункта по порядку пока что пропуская 3-й пункт.

### 3.2. `Tube` prefab

В ранее созданную директорию `Prefabs` добавляем новый prefab `Tube` и открываем его.

Добавляем 2 `KillArea`. Важно, чтобы мы расширили как коллайдер так и текстуру очень далеко наверх и вниз.
Тут как раз можно поиграться с параметрами, которые можно изменить у Prefab-ов.
Также как тренировка, поменяем цвет трубы и слой рендера на -1 (чтобы был позади всех других объектов).

Не забываем добавить `Tube` на игровую сцену и протестить размеры.

### 3.3. `Tube` script

Теперь добавим скрипт который двигает трубу налево и деспавнит её, если выходит очень далеко.

```c#
using UnityEngine;

public class Tube : MonoBehaviour
{
    [SerializeField] float movementSpeed = 4f;
    [SerializeField] float outOfBounds = -20f;

    void FixedUpdate()
    {
        transform.position = transform.position + new Vector3(-movementSpeed * Time.fixedDeltaTime, 0, 0);
        if (transform.position.x < outOfBounds)
        {
            Destroy(gameObject); // destroy itself
        }
    }
}
```

`RigidBody2D` не нужен, так как трубы просто двигаются налево и не имеют сложной коллизии.

### 3.4. `TubeSpawner`

Тут надо создать таймер по окончанию которого будет спавниться труба с рандомным Offset-ом.

Вначале в игровую сцену добавляем пустой GameObject и сдвигаем направо за границу экрана.
Далее добавляем ему скрипт `TubeSpawner`.

```c#
using UnityEngine;

public class TubeSpawner : MonoBehaviour
{
    [SerializeField] GameObject tubePrefab;
    [SerializeField] float verticalSpread = 2f;
    [SerializeField] float targetSpawnTime = 2f;
    float timeSinceLastSpawn = 0f;

    void Update()
    {
        timeSinceLastSpawn += Time.deltaTime;
        if (timeSinceLastSpawn >= targetSpawnTime)
        {
            timeSinceLastSpawn = 0f;
            GameObject inst = Instantiate(tubePrefab);
            float verticalOffset = Random.Range(-verticalSpread, verticalSpread);
            inst.transform.position = transform.position + new Vector3(0, verticalOffset, 0);
        }
    }
}
```

## 4. Добавляем счёт

В этот момент игра по сути готова. Геймплей есть.
Хотелось бы ещё очки считать, чтобы была цель и игра готова.
Да без полиша, но пока что он не нужен.

Как реализовывать будем?
Нужно 2 объекта - счётчик и триггер для получения очков.

### 4.1. Счётчик

ЛКМ по иерархии сцены, добавить `UI (canvas) -> Text`.
Тут будет работа с `Canvas`.
Переименуем `Text` в `Score` для удобства, переместим его наверх.
Добавим текст как пример, для понимания как текст будет расположен `Score: %d`.
Теперь добавим скрипт, который по вызову метода увеличивает счёт.

```c#
using TMPro;
using UnityEngine;

public class Score : MonoBehaviour
{
    TMP_Text text;
    int score = 0;

    void Awake()
    {
        text = GetComponent<TMP_Text>();
        if (!text)
        {
            Debug.LogError("Text not found");
            return;
        }
        text.text = "Score: 0";
    }

    public void Increment()
    {
        score++;
        text.text = $"Score: {score}";
    }
}

```

### 4.2. Триггер прогресса

Создаём объект в трубах `WinTrigger` (можно и не делать префаб).
Добавляем ему `BoxCollider2D` (с IsTrigger=true) и скрипт `WinTrigger`.
Перед редактированием, расширяем коллайдер чтобы он заполнял от верхней трубы до нижней и опционально уменьшаем коллайдер в ширину.

```c#
using UnityEngine;

public class WinTrigger : MonoBehaviour
{
    void OnTriggerEnter2D(Collider2D other)
    {
        if (other.CompareTag("Player"))
        {
            GameObject obj = GameObject.Find("Score"); // slow, but sometimes useful
            if (!obj)
            {
                Debug.LogError("Score not found");
                return;
            }
            if (obj.TryGetComponent<Score>(out Score text))
            {
                text.Increment();
            }
        }
    }
}
```

Теперь Flappy Bird полностью играбелен.

## Итоги

На этом 2-ю часть лекции можно закончить.
По итогу дети должны были научиться:

- Работа с Prefab-ами
- Работа с Триггерами
- Работа с Рендерингом
- Спавн и удаление объектов

[Github ссылка на готовый Flappy Bird.](https://github.com/TrueHopolok/unity_flappy_bird)

## Домашние / дополнительные задания

1. Сделать так, чтобы птичка удалялась когда упала очень далеко за экран.
2. Добавить кнопку для рестарта игры.
3. Добавить новый тип трубы, которая двигается также вертикально.

[Github ветка с выполненными заданиями.](https://github.com/TrueHopolok/unity_flappy_bird/tree/hw-completed)
