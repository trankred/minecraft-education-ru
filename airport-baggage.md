# Багажная служба

## Команда запуска

Измени название команды чата на bags.

```blocks
player.onChat("bags", function () {

})
```

## Цикл

Из раздела «Циклы» добавь повторение 3 раза.

```blocks
player.onChat("bags", function () {
    for (let i = 0; i < 3; i++) {
    }
})
```

## Багаж

Из раздела «Агент» добавь внутрь цикла «агент: разместить», выбери «влево».

```blocks
player.onChat("bags", function () {
    for (let i = 0; i < 3; i++) {
        agent.place(LEFT)
    }
})
```

## Следующее место

После размещения внутри цикла добавь перемещение вперёд на 1 бл.

```blocks
player.onChat("bags", function () {
    for (let i = 0; i < 3; i++) {
        agent.place(LEFT)
        agent.move(FORWARD, 1)
    }
})
```

## Проверка

Нажми зелёную кнопку запуска ▶ в нижней части MakeCode. Затем вернись в игру и введи bags в чате без косой черты. Проверь багаж у диспетчера.

```blocks
player.onChat("bags", function () {
    for (let i = 0; i < 3; i++) {
        agent.place(LEFT)
        agent.move(FORWARD, 1)
    }
})
```
