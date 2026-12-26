# Новогодняя гирлянда

## Команда

Измени название команды чата на nylights.

```blocks
player.onChat("nylights", function () {

})
```

## Инвентарь

Проверь четыре блока светокамня в первом слоте. Из раздела «Агент» добавь выбор слота 1.

```blocks
player.onChat("nylights", function () {
    agent.setSlot(1)
})
```

## Цикл

Из раздела «Циклы» добавь блок «повторить» 4 раза после выбора слота.

```blocks
player.onChat("nylights", function () {
    agent.setSlot(1)
    for (let i = 0; i < 4; i++) {
    }
})
```

## Огонёк

Из раздела «Агент» добавь в цикл «агент: разместить вперёд».

```blocks
player.onChat("nylights", function () {
    agent.setSlot(1)
    for (let i = 0; i < 4; i++) {
        agent.place(FORWARD)
    }
})
```

## Следующее место

Внутри цикла после размещения добавь перемещение вправо на 2 бл.

```blocks
player.onChat("nylights", function () {
    agent.setSlot(1)
    for (let i = 0; i < 4; i++) {
        agent.place(FORWARD)
        agent.move(RIGHT, 2)
    }
})
```

## Запуск и проверка

Нажми зелёную кнопку запуска ▶ в MakeCode. Вернись в игру, открой чат клавишей T и введи nylights без косой черты. После выполнения нажми «Проверить» у персонажа.

```blocks
player.onChat("nylights", function () {
    agent.setSlot(1)
    for (let i = 0; i < 4; i++) {
        agent.place(FORWARD)
        agent.move(RIGHT, 2)
    }
})
```
