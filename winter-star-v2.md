# Звезда для ёлки

### @explicitHints true

## Команда

Измени название команды чата на nystar.

```blocks
player.onChat("nystar", function () {

})
```

```ghost
player.onChat("nystar", function () {
    agent.setSlot(1)
    for (let i = 0; i < 3; i++) {
        agent.place(FORWARD)
        agent.move(UP, 1)
    }
})
```

## Инвентарь

Подойди к Агенту, нажми правую кнопку мыши и проверь первый слот. Если он пуст, переложи выданные материалы. Закрой инвентарь. Проверь три золотых блока в первом слоте. Добавь выбор слота 1 из раздела «Агент».

```blocks
player.onChat("nystar", function () {
    agent.setSlot(1)
})
```

## Цикл

Из раздела «Циклы» добавь повторение 3 раза.

```blocks
player.onChat("nystar", function () {
    agent.setSlot(1)
    for (let i = 0; i < 3; i++) {
    }
})
```

## Строительство

Внутри цикла добавь «агент: разместить вперёд».

```blocks
player.onChat("nystar", function () {
    agent.setSlot(1)
    for (let i = 0; i < 3; i++) {
        agent.place(FORWARD)
    }
})
```

## Подъём

После размещения внутри цикла добавь «агент: переместиться вверх» на 1 бл.

```blocks
player.onChat("nystar", function () {
    agent.setSlot(1)
    for (let i = 0; i < 3; i++) {
        agent.place(FORWARD)
        agent.move(UP, 1)
    }
})
```

## Запуск и проверка

Нажми зелёную кнопку запуска ▶ в MakeCode. Вернись в игру, открой чат клавишей T и введи nystar без косой черты. После выполнения нажми «Проверить» у персонажа.

```blocks
player.onChat("nystar", function () {
    agent.setSlot(1)
    for (let i = 0; i < 3; i++) {
        agent.place(FORWARD)
        agent.move(UP, 1)
    }
})
```
