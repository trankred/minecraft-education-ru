# Подарок для зайчат

## Команда

Измени название блока «при команде чата» на nygift.

```blocks
player.onChat("nygift", function () {

})
```

## Инвентарь

Из раздела «Агент» добавь выбор активного слота 1. Проверь: в первом слоте Агента должен быть красный блок шерсти.

```blocks
player.onChat("nygift", function () {
    agent.setSlot(1)
})
```

## Маршрут

Добавь из раздела «Агент» перемещение вперёд на 3 бл.

```blocks
player.onChat("nygift", function () {
    agent.setSlot(1)
    agent.move(FORWARD, 3)
})
```

## Подарок

Добавь «агент: разместить вперёд».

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
