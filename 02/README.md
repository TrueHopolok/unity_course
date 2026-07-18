# Лекция 2

Продолжение 1ой лекции и написания Flappy Brid-a.

## Темы урока

1. Prefab-ы и KillArea

2. Обновляем птичку для геймовера

## 1. Prefab-ы и KillArea

### 1.1. Что такое Prefab-ы

- `Scene` - игровые объекты, которые содержат игру / все объекты, которые участвуют в игре.

- `GameObject` - базовая единица в движке. По сути всё что угодно, что есть в игре.

- `Prefab` - тот же самый объект, но который будут спавнить и/или то, что будет использоватся в большом кол-ве. Например враги, пули, бочки и т.д.

Как пример мы сделаем `KillArea` Prefab для потолка, пола и труб.

Почему именно `KillArea` отвечает за совпадение коллизии, а не птичка?
Если птичка будет отвечать за проверку коллизии для всех игровых объектов, то получится огромный список, который надо будет проверять.
Если каждый триггер сам за себя отвечает, то найти и изменить 1 вид триггера очень легко и быстро.

### 1.2. Создание KillArea

1. Первое, надо добавить `CircleCollider2D` для птички, чтобы её можно было задетектить.

2. Создадим директорию `Prefabs`.

3. ЛКМ по директории, `Create -> Scenes -> Prefab`.

4. Выбираем `KillArea` и добавляем ей `BoxCollider2D` и выбираем флаг `isTrigger`.

5. Создаём скрипт для `KillArea` называя его также и открываем для редактирования.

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

Теперь можем добавить `KillArea` куда нибудь на сцену и проверить, детектится ли птичка.

Далее также добавим тэг `Player` для птички в инспекторе и ещё раз проверим, детектится ли птичка.

### 1.4. Отображение Коллайдера

Добавим возможность видить коллайдер путём добавления компненты с примитивной фигурой.

1. Выбираем `KillArea` для редактирования.

2. В верхней панели нажимаем `GameObject -> 2D Objects -> Spites -> Square`.

3. Это добавит `Square` в иерархию объектов.

4. Центрируем и проверяем размеры. Они должны совпадать.

Тут также важен порядок рендера. Если сейчас запустить, то видно, что триггер находится поверх птички.
Это можно исправить увеличив приоритет рендера птички на значение больше чем триггер (дефолт=0, так что ставим на 1).

## 2. Обновляем птичку для геймовера

Теперь релизуем смерть птички. Так как это значительно сильно отличается от обычного управления, стоит сделать новый скрипт.
Один Объект может спокойно содержать несколько скриптов одноврменно. Создаём скрипт `BridDeath` и добавляем его к птичке.
Также думаю стоит переназвать оригинальный файл и класс `Bird` в `BirdInput` для понимания кода (как раз тренировка работы с редактором).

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
        birdCollider.enabled = false;               // disable futher collission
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
