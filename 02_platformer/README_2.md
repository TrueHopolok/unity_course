# Лекция 2 - 2

Продолжение 2ой лекции и написания платформера. Фокус на камере и детекте стороны коллизии (коллизия с полом).

## Темы урока

1. Ограничение прыжка игрока

2. Камера в Unity

## 1. Ограничение прыжка игрока

Возвращаемся к написанию контроллера персонажа. Главная проблема, которая у нас осталась это возможность бесконечно прыгать. Тут предлагаю студентам подумать самим, а далее предложить следующие 2 способа.

1. Добавить триггер коллайдер под игроком. В такой случае, если игрок не падает больше и коллайдер обнаружил коллизию, то мы можем сказать, что игрок находится на земле.
2. Этот способ по своей сути идентичен прошлому, но вместо дополнительного коллайдера мы можем добавить raycast-ы.
3. Добавить слой коллизии у пола и детектить именно его для проверки. Но слои физики рассмотрим на занятиях позже.

### 1.1. Решение через коллайдер

Важное примечание. Добавлять несколько одинаковых видов коллайдера одному объекту нельзя (в отличие он других движков). Для того, чтобы проверить есть ли с кем то коллизия можно манульно сделать проверку используя `Physics2D`.

Тут используется `Physics2D.OverlapBox(pos, size, angle)` в момент, когда скорость 0, чтобы понять есть ли пол под нами. Что это делает - создаёт прямоугольник, который делает проверку коллизии с объектами на экране. В случае столкновения, возвращает первый объект во время проверки.

```c#
RigidBody2D body = GetComponent<Rigidbody2D>();
BoxCollider2D hitbox = GetComponent<BoxCollider2D>();
const float checkSize = 0.02f;

void UpdateJumpStates_ColliderVariant()
{
    if (!Mathf.Approximately(body.linearVelocityY, 0f))
    {
        isGrounded = false;
        return;
    }

    Vector2 hitboxPosition = transform.position;
    hitboxPosition += hitbox.offset;
    Vector2 hitboxSize = hitbox.size;

    // 0.01f needed to avoid border collission with player hitbox
    hitboxPosition.y -= hitboxSize.y * (0.5f + checkSize / 2) + 0.01f;
    hitboxSize.y = hitboxSize.y * checkSize;
    isGrounded = Physics2D.OverlapBox(hitboxPosition, hitboxSize, 0f) != null;
}
```

### 1.2. Что такое Raycast-ы и решение с ними

Альтернативное решение это использование RayCast-ов. Боятся не надо, это не RayTraycing. RayCast создаёт луч (Ray) и делаем проверку на коллизию (Cast).

В этой ситуации ними чуть больше возни и не факт что дают буст производительности, однако часто они являются незаменимыми помошниками. Например FPS игры делают стрельбу с помощью HitScan-ов, которые как раз и являются RayCast-ами.

Создать RayCast можно с помощью `Physics2D.Raycast(pos, dir, length)`.

В нашей ситуации одного луча по центру будет мало, поэтому делаем несколько (например 5) и распределяем по периметру низа нашего персонажа.

```c#
RigidBody2D body = GetComponent<Rigidbody2D>();
BoxCollider2D hitbox = GetComponent<BoxCollider2D>();
const float checkSize = 0.02f;
const int raycastAmount = 5;

void UpdateJumpStates_RaycastVariant()
{
    if (!Mathf.Approximately(body.linearVelocityY, 0f))
    {
        isGrounded = false;
        return;
    }

    Vector2 hitboxPosition = transform.position;
    hitboxPosition += hitbox.offset;
    Vector2 hitboxSize = hitbox.size;

    // 0.01f needed to avoid border collission with player hitbox
    hitboxPosition.y -= hitboxSize.y * 0.5f + 0.01f;
    hitboxPosition.x -= hitboxSize.x / 2;

    float delta = hitboxSize.x / (raycastAmount - 1);
    for (int i = 0; i < raycastAmount; i++)
    {
        isGrounded = Physics2D.Raycast(hitboxPosition, Vector2.down, checkSize);
        if (isGrounded) break;
        hitboxPosition.x += delta;
    }
}
```

### 1.3. Улучшенный код игрока

Суммируя всё выше сказанное, вот обновлённая версия игрока. Тут также есть дополнительные улучшения в плане управления (вариативная высота прыжка). По сути самое важное это обратить внимание на `HandleVerticalMovement` метод.

```c#
using UnityEngine;
using UnityEngine.InputSystem;

public class PlayerMovement : MonoBehaviour
{
    [SerializeField] float checkSize = 0.02f;
    [SerializeField] int raycastAmount = 5;
    [SerializeField] bool useRaycastVariant = true;
    [SerializeField] bool drawDebugRays = true;
    InputControls controls;
    InputAction jumpAction;
    InputAction moveAction;
    Rigidbody2D body;
    BoxCollider2D hitbox;
    bool isGrounded;
    bool jumpJustPressed;
    bool jumpJustReleased;
    [SerializeField] float jumpForce = 15f;
    [SerializeField] float gravityForce = 25f;
    [SerializeField] float horizontalVelocity = 10f;

    void Awake()
    {
        controls = new InputControls();
        // can be skipped, since OnEnable() is also called right after Awake()
        // but calling it twice won't do any harm
        // controls.Enable();
        jumpAction = controls.Player.Jump;
        moveAction = controls.Player.Move;
        body = GetComponent<Rigidbody2D>();
        // disable natural gravity, since we will control it manually
        body.gravityScale = 0f;
        hitbox = GetComponent<BoxCollider2D>();
    }

    void Update()
    {
        jumpJustPressed = jumpJustPressed || jumpAction.WasPressedThisFrame();
        jumpJustReleased = jumpJustReleased || jumpAction.WasReleasedThisFrame();
    }

    void FixedUpdate()
    {
        // Can be extended to be used for wall jumping
        if (useRaycastVariant)
        {
            UpdateJumpStates_RaycastVariant();
        }
        else
        {
            UpdateJumpStates_ColliderVariant();
        }
        HandleVerticalMovement();
        HandleHorizontalMovement();
    }

    void UpdateJumpStates_ColliderVariant()
    {
        if (!Mathf.Approximately(body.linearVelocityY, 0f))
        {
            isGrounded = false;
            return;
        }

        Vector2 hitboxPosition = transform.position;
        hitboxPosition += hitbox.offset;
        Vector2 hitboxSize = hitbox.size;

        // 0.01f needed to avoid border collission with player hitbox
        hitboxPosition.y -= hitboxSize.y * (0.5f + checkSize / 2) + 0.01f;
        hitboxSize.y = hitboxSize.y * checkSize;
        isGrounded = Physics2D.OverlapBox(hitboxPosition, hitboxSize, 0f) != null;

        if (drawDebugRays)
        {
            hitboxPosition.y += checkSize / 2;
            hitboxPosition.x -= hitboxSize.x / 2;
            Debug.DrawRay(hitboxPosition, Vector2.down, Color.red);
            hitboxPosition.x += hitboxSize.x;
            Debug.DrawRay(hitboxPosition, Vector2.down, Color.red);
        }
    }

    void UpdateJumpStates_RaycastVariant()
    {
        if (!Mathf.Approximately(body.linearVelocityY, 0f))
        {
            isGrounded = false;
            return;
        }

        Vector2 hitboxPosition = transform.position;
        hitboxPosition += hitbox.offset;
        Vector2 hitboxSize = hitbox.size;

        // 0.01f needed to avoid border collission with player hitbox
        hitboxPosition.y -= hitboxSize.y * 0.5f + 0.01f;
        hitboxPosition.x -= hitboxSize.x / 2;

        float delta = hitboxSize.x / (raycastAmount - 1);
        for (int i = 0; i < raycastAmount; i++)
        {
            isGrounded = Physics2D.Raycast(hitboxPosition, Vector2.down, checkSize);
            if (drawDebugRays)
            {
                Debug.DrawRay(hitboxPosition, Vector2.down, Color.red);
            }
            if (isGrounded) break;
            hitboxPosition.x += delta;
        }
    }

    void HandleVerticalMovement()
    {
        if (isGrounded)
        {
            body.linearVelocityY = 0f;
            if (jumpJustPressed)
            {
                body.linearVelocityY = jumpForce;
            }
        }
        else
        {
            if (body.linearVelocityY > 0f && jumpJustReleased)
            {
                body.linearVelocityY *= 0.5f;
            }
            body.linearVelocityY -= gravityForce * Time.fixedDeltaTime;

            // apply extra gravity when falling for better game feel
            if (body.linearVelocityY < 0f)
            {
                body.linearVelocityY -= gravityForce * Time.fixedDeltaTime;
            }
        }

        jumpJustPressed = false;
        jumpJustReleased = false;
    }

    void HandleHorizontalMovement()
    {
        float direction = moveAction.ReadValue<Vector2>().x;
        body.linearVelocityX = direction * horizontalVelocity;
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

## 2. Камера в Unity

Если мы вдруг захотим увеличить уровень мы столкнёмся с проблемой. Места на сцене крайне мало. Поговорим о камерах и о том, как их использовать.

### 2.1. Параметры

Сама по себе Камера это такой же GameObject. Он также имеет transform и может двигаться. Но у камеры есть дополнительные параметры, которые очень нам пригодятся.

- Size - размер или зум камеры.
- Priority - если есть несколько активных камер, то камера с наивысшим приоритетом будет показываться. У MainCamera-ы по дефолту приоритет -1, а у новосозданной приоритет 0.
- Отсутствие камер показывает чёрный экран.
- Background color - если нет игрового объекта это и будет цвет который рендерится. По дефолту синий.
- AudioListener - если включен, то именно эта камера будет получать и выводить звук игроку. Если есть несколько активных камер с включёнными AudioListener-ами, то появится Warning, поэтому за этим надо обязательно следить.

### 2.2. Камера следует за игроком

Зная как камера работает и то что это обычный объект, можно придумать несколько решений.

Самое банальное и простое это прикрепить к игроку объект камеры с наивысшим приоритетом. Это автоматически заставит камеру следовать за игроком и это будет довольно эффективно (тут надо дать детям сделать это для практики).

Проблема этого решения - если это единственная камера на сцене, то при смерти игрока камера будет деспавнится и вместе с этим и картинка на всём экране. Если это не единственная камера, то тогда мы сталкиваемся с проблемой нескольких AudioListener-ов. Он может быть только один и логично его прикрепить на игрока. Но опять же при деспавне игрока, AudioListener пропадёт а вместе с ним и звук.

Сразу скажу, практически всегда стоит использовать только одну камеру на сцену. Тогда таких проблем не возникнет. Давайте просто сделаем нашу камеру как префаб и добавим ей скрипт следования за игроком если есть такой объект.

1. Удаляем `MainCamera` с нашей сцены. Мы её заменим нашей камерой.
2. `Prefabs -> RMB -> Create -> Scene -> Prefab`.
3. Добавляем `Camera` и `AudioListener` компоненты.
4. Выставляем объекту тег `MainCamera`. Нам важно это будет чуть позже.
5. Создаём и добавляем скрипт `CameraController`.

```c#
using UnityEngine;

public class CameraController : MonoBehaviour
{
    [SerializeField] float verticalOffset = 2f;
    public GameObject target = null;

    void LateUpdate()
    {
        // if valid target, then update position, otherwise do nothing
        if (target)
        {
            Vector3 newPos = target.transform.position;
            newPos.z = transform.position.z;
            newPos.y += verticalOffset;
            transform.position = newPos;
        }
    }
}
```

Проблема скрипта в поиске цели за которой надо следить. Если это будет делать камера когда цель становится невалидной, то это уничтожит производительность. Решение вызывать один раз и только в игроке.

Создаём и добавляем игроку скрипт `PlayerCameraConnector`.

```c#
using UnityEngine;

public class PlayerCameraConnector : MonoBehaviour
{
    void Start()
    {
        // Important that this method is called ONCE not every frame
        // Since otherwise it would EAT perfomance
        GameObject obj = GameObject.FindWithTag("MainCamera");
        CameraController control = obj.GetComponent<CameraController>();
        control.target = gameObject;
    }
}
```

P.S. На досуге можно либо скинуть статью либо рассказать про плагин [Cinemachine](https://docs.unity3d.com/Packages/com.unity.cinemachine@6.6/manual/index.html), который крайне много имеет встроенных вещей и инструментов для работы с камерами.

## Итого

На этом 2ую часть лекции можно закончить.
По итогу дети должны были научится:

- Дополнительно детектить коллизии с помощью Physics2D.
- Использование Камеры

[Github ссылка на готовый Platformer.](https://github.com/TrueHopolok/unity_platformer)

## Домашние / дополнительные задания

1. Добавить триггер, который видно и который рестартает сцену.
2. Добавить буфер прыжка.
3. Добавить Coyote Time.
4. Добавить Wall Jump.

[Github ветка с выполненными заданиями.](https://github.com/TrueHopolok/unity_platformer/tree/hw-completed)
