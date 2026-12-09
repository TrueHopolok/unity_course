# Лекция 11

Фокус лекции - Persistence, а именно Save-файлы и настройки игры.

Также в начале лекции речь пойдёт про Playtesting и Accessibility, как заправка лекции.

## Темы урока

1. Playtesting and Accessibility

2. Persistence

## 1. Playtesting and Accessibility

### 1.1. Playtesting

Начнём лекцию с темы, которую ранее уже частично затрагивали - playtesting.

Для того, чтобы понимать, насколько хорошо получается игра, стоит давать другим людям тестить игры. Чем больше feedback-а получается собрать, тем легче увидеть потенциальные проблемы и недостатки игры.

Понятное дело, что собрать очень много человек для тестирования тяжело, однако даже одного плейтестера может хватить для выявления проблем. Продолжим рассуждать так, что у нас очень маленькая аудитория плейтестеров: как стоит проводить плейтесты и какие могут быть подводные камни?

- Подсказки извне. Для большого количества людей показывать что-то, что ты сделал, может быть приятно и волнительно, в особенности когда это могут критиковать. Хочется встать на защиту или как-то подсказать тестеру, чтобы он "лучше понял". Тут и скрывается первая ловушка - обычный игрок после релиза игры не получит подсказки от разработчика напрямую. В плейтесте необходимо делать точно так же - минимизируя количество подсказок, которые вы даёте тестеру. Уже после плейтеста можно что-то посоветовать или ответить на какие-то вопросы, а во время плейтеста стоит избегать этого.

- Наблюдайте. Эта проблема больше встречается в больших проектах, однако в маленьких она также может встретиться. Когда идёт плейтест, стоит следить за тем, как проходится игра. Неважно как - стрим в дискорде или встреча вживую, но наблюдать стоит. Мы, как разработчики, уже знаем, какие есть возможности игрока и задуманную сложность каждого отрезка игры. Тестер же нет. Если какой-то уровень слишком долго проходится, возможно, стоит его облегчить. Если видно, что у тестера не получается допрыгнуть до платформы, возможно, потолок слишком высоко или прыжок без разбега слишком короткий.

Тут или на практике можно предложить студентам поменяться компьютерами и потестить чужие игры.

### 1.2. Accessibility

Accessibility - доступность.

Я думаю, что у большинства игроков было желание поменять управление в игре или отключить бесящую функцию, например motion blur или screenshake. Ваша игра также не исключение, и какие-то функции могут раздражать тестеров, хотя вам, наоборот, нравятся. О доступности игры стоит задумываться не после плейтеста в самом конце разработки, а перед плейтестом. К доступности также относятся:

- Читаемость текста
- Достаточное количество визуальных индикаторов, а не только смена цвета или звуковой эффект

Часть из этого можно реализовать с помощью настроек игры, про которые мы как раз поговорим.

## 2. Persistence

Persistence (персистентность) означает способность сохраняться, удерживаться или оставаться доступным вопреки изменениям или внешним воздействиям.

В программировании используется для обозначения сохранения данных, например Save-файлов или настроек в игре.

### 2.1. PlayerPrefs

Самый простой способ что-либо сохранить в игре - это встроенный глобальный класс PlayerPrefs.

Он имеет крайне простой, но, правда, немного лимитированный функционал. Чаще всего его используют как способ сохранения настроек, таких как громкость или разные клавиши.

**Доступный функционал:**

[Источник - документация Unity](https://docs.unity.com/en-us/engine/6000.6/script-reference/unityengine/playerprefs):

| Method      | Description                                                                                                                            |
| ----------- | -------------------------------------------------------------------------------------------------------------------------------------- |
| `DeleteAll` | Removes all keys and values from the preferences. Use with caution.                                                                    |
| `DeleteKey` | Removes the given `key` from the PlayerPrefs. If the key does not exist, `PlayerPrefs.DeleteKey` has no impact.                        |
| `GetFloat`  | Returns the float value that corresponds to `key` in the player preferences.                                                           |
| `GetInt`    | Gets the int value that corresponds to `key` in the player preferences.                                                                |
| `GetString` | Gets the string that corresponds to `key` in the player preferences.                                                                   |
| `HasKey`    | Returns true if the given `key` exists in PlayerPrefs, otherwise returns false.                                                        |
| `Save`      | Saves all modified preferences.                                                                                                        |
| `SetFloat`  | Sets the float value of the preference identified by the given key. You can use `PlayerPrefs.GetFloat` to retrieve this value.         |
| `SetInt`    | Sets a single integer value for the preference identified by the given key. You can use `PlayerPrefs.GetInt` to retrieve this value.   |
| `SetString` | Sets a single string value for the preference identified by the given key. You can use `PlayerPrefs.GetString` to retrieve this value. |

**Пример:**

```c#
// save
PlayerPrefs.SetFloat("MusicVolume", 0.8f);
PlayerPrefs.Save();

// load; the second argument is returned if the key was never saved
float volume = PlayerPrefs.GetFloat("MusicVolume", 1f);
```

Как видно, главное ограничение - возможность работы только с тремя типами данных: сохранение состояний игры или больших Save-файлов будет очень проблематично, хоть и возможно.

Вторая проблема PlayerPrefs - это реализация хранения данных. PlayerPrefs на Windows хранит данные в реестре, что очень неудобно для хранения нескольких файлов сохранения и для удобного переноса файла (например, для переноса на облачное хранилище).

Для маленьких аркадных игр (набери как можно больше очков) сойдёт, для чуть более больших игр - нет.

### 2.2. JsonUtility

JsonUtility - полезный глобальный класс для перевода объекта в строку в формате JSON и обратно.

**Доступный функционал:**

[Источник - документация Unity](https://docs.unity.com/en-us/engine/6000.6/script-reference/unityengine/jsonutility)

| Method              | Description                                                          |
| ------------------- | -------------------------------------------------------------------- |
| `FromJson`          | Create an object from its JSON representation.                       |
| `FromJsonOverwrite` | Overwrite data in an object by reading from its JSON representation. |
| `ToJson`            | Generate a JSON representation of the public fields of an object.    |

**Использование:**

```c#
using UnityEngine;
using System;

[Serializable] // very important
public class SomeData
{
    public string playerName;
    [SerializeField] private int lives;
    private float health;

    public string SaveToString()
    {
        // for pretty json string use
        // return JsonUtility.ToJson(this, true);

        return JsonUtility.ToJson(this);

        /*
        Given:
        playerName = "Dr Charles"
        lives = 3
        health = 0.8f

        SaveToString returns:
        {"playerName":"Dr Charles","lives":3}
        */
    }

    public static SomeData CreateFromJson(string jsonData)
    {
        return JsonUtility.FromJson<SomeData>(jsonData);
    }

    public void Load(string jsonData)
    {
        JsonUtility.FromJsonOverwrite(jsonData, this);
    }
}
```

**JsonUtility не работает со словарями (Dictionary)!**

### 2.3. System.IO.File

Последнее, что нам осталось, - это записать JSON в файл. Специального Unity-класса для этого нет, но зато он есть в C#.

**Возьмём самый минимум из функционала:**

[Источник - документация C#](https://learn.microsoft.com/en-us/dotnet/api/system.io.file?view=net-5.0).

```c#
string Path.Combine(firstPathPart, secondPathPart); // adds OS specific delimiter
void File.WriteAllText(fullPath, stringData); // throws exception on fail
string File.ReadAllText(fullPath); // throws exception on fail
```

```c#
using System;
using System.IO;
using UnityEngine;

public static class SaveSystem
{
    const string fileName = "save_file.json";

    public static void Save(SomeData data)
    {
        // Application.persistentDataPath - default folder for save files of the game
        // Path.Combine - builds a path that works on any OS
        string fullPath = Path.Combine(Application.persistentDataPath, fileName);

        try
        {
            File.WriteAllText(fullPath, JsonUtility.ToJson(data, true));
        }
        catch (Exception e)
        {
            Debug.LogError($"Failed to write to {fullPath}: {e}");
        }
    }

    public static SomeData Load()
    {
        // Application.persistentDataPath - default folder for save files of the game
        // Path.Combine - builds a path that works on any OS
        string fullPath = Path.Combine(Application.persistentDataPath, fileName);

        if (!File.Exists(fullPath)) return null; // first launch, nothing saved yet
        try
        {
            return JsonUtility.FromJson<SomeData>(File.ReadAllText(fullPath));
        }
        catch (Exception e)
        {
            Debug.LogError($"Failed to read {fullPath}: {e}");
            return null;
        }
    }
}
```

## Итого

По итогу дети должны были научиться:

- Проводить плейтест и собирать фидбек без подсказок игроку
- Понимать, что такое accessibility и как настройки делают игру доступнее
- Использовать PlayerPrefs для настроек
- Сохранять данные в JSON
