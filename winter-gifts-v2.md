# Подарок для зайчат

### @explicitHints true

## Команда

Измени название блока «при команде чата» на nygift.

```blocks
player.onChat("nygift", function () {

})
```

```ghost
player.onChat("nygift", function () {
    agent.setSlot(1)
    agent.move(FORWARD, 3)
    agent.place(FORWARD)
})
```

## Инвентарь

Подойди к Агенту, нажми правую кнопку мыши и проверь первый слот. Если он пуст, переложи выданные материалы. Закрой инвентарь. Из раздела «Агент» добавь выбор активного слота 1. Проверь: в первом слоте Агента должен быть красный блок шерсти.

```blocks
player.onChat("nygift", function () {
    agent.setSlot(1)
})
```

## Маршрут

После выбора слота добавь из раздела «Агент» перемещение вперёд на 3 бл.

```blocks
player.onChat("nygift", function () {
    agent.setSlot(1)
    agent.move(FORWARD, 3)
})
```

## Подарок

После предыдущих блоков добавь из раздела «Агент» «агент: разместить вперёд».

```blocks
player.onChat("nygift", function () {
    agent.setSlot(1)
    agent.move(FORWARD, 3)
    agent.place(FORWARD)
})
```

## Запуск и проверка

Нажми зелёную кнопку запуска ▶ в MakeCode. Вернись в игру, открой чат клавишей T и введи nygift без косой черты. После выполнения нажми «Проверить» у персонажа.

```blocks
player.onChat("nygift", function () {
    agent.setSlot(1)
    agent.move(FORWARD, 3)
    agent.place(FORWARD)
})
```
