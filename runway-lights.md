# Огни взлётной полосы

## Команда запуска

Создай команду чата `lights`. Агент уже должен стоять на оранжевой отметке.

```blocks
player.onChat("lights", function () {})
```

## Цикл

Добавь цикл на шесть повторений внутрь команды.

```blocks
player.onChat("lights", function () {
    for (let i = 0; i < 6; i++) {}
})
```

## Огонь

Внутри цикла установи блок вниз.

```blocks
agent.place(DOWN)
```

## Движение

После установки огня внутри цикла добавь движение вперёд на две клетки.

```blocks
agent.move(FORWARD, 2)
```

## Проверка

Сравни программу с подсказкой. Вернись в игру, введи lights в чат и нажми Проверить у инженера.

```blocks
player.onChat("lights", function () {
    for (let i = 0; i < 6; i++) {
        agent.place(DOWN)
        agent.move(FORWARD, 2)
    }
})
```
