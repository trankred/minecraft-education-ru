# Доставка груза

## Команда запуска

В блоке команды чата измени название на cargo.

```blocks
player.onChat("cargo", function () {

})
```

## Первый участок

Из раздела «Агент» добавь «агент: переместиться вперёд» на 4 бл.

```blocks
player.onChat("cargo", function () {
    agent.move(FORWARD, 4)
})
```

## Поворот

Из раздела «Агент» добавь поворот направо после перемещения.

```blocks
player.onChat("cargo", function () {
    agent.move(FORWARD, 4)
    agent.turn(TurnDirection.Right)
})
```

## Второй участок

Добавь перемещение вперёд на 3 бл. после поворота.

```blocks
player.onChat("cargo", function () {
    agent.move(FORWARD, 4)
    agent.turn(TurnDirection.Right)
    agent.move(FORWARD, 3)
})
```

## Разгрузка

Добавь «агент: разместить» и выбери «вперёд». 

```blocks
player.onChat("cargo", function () {
    agent.move(FORWARD, 4)
    agent.turn(TurnDirection.Right)
    agent.move(FORWARD, 3)
    agent.place(FORWARD)
})
```

## Запуск и проверка

Нажми зелёную кнопку запуска ▶ в нижней части MakeCode. Не закрывай редактор крестиком вместо запуска. Затем вернись в игру, открой чат и введи cargo без косой черты. Когда Агент доставит груз, нажми «Проверить» у капитана.

```blocks
player.onChat("cargo", function () {
    agent.move(FORWARD, 4)
    agent.turn(TurnDirection.Right)
    agent.move(FORWARD, 3)
    agent.place(FORWARD)
})
```
