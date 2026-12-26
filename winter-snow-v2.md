# Снежные сугробы

### @explicitHints true

## Команда

Измени название команды чата на nysnow.

```blocks
player.onChat("nysnow", function () {

})
```

```ghost
player.onChat("nysnow", function () {
    agent.setSlot(1)
    for (let i = 0; i < 5; i++) {
        if (agent.detect(AgentDetection.Block, FORWARD)) {
            agent.destroy(FORWARD)
        }
        agent.move(FORWARD, 1)
    }
    agent.place(FORWARD)
})
```

## Подготовка

Подойди к Агенту, нажми правую кнопку мыши и проверь первый слот. Если он пуст, переложи выданные материалы. Закрой инвентарь. Проверь синий блок шерсти в первом слоте Агента. Добавь выбор слота 1.

```blocks
player.onChat("nysnow", function () {
    agent.setSlot(1)
})
```

## Цикл

Из раздела «Циклы» добавь повторение 5 раз.

```blocks
player.onChat("nysnow", function () {
    agent.setSlot(1)
    for (let i = 0; i < 5; i++) {
    }
})
```

## Условие

Внутрь цикла добавь из раздела «Логика» блок «если ... то». В условие вставь из раздела «Агент» обнаружение блока впереди.

```blocks
player.onChat("nysnow", function () {
    agent.setSlot(1)
    for (let i = 0; i < 5; i++) {
        if (agent.detect(AgentDetection.Block, FORWARD)) {
        }
    }
})
```

## Убери сугроб

Внутри условия добавь «агент: разрушить вперёд».

```blocks
player.onChat("nysnow", function () {
    agent.setSlot(1)
    for (let i = 0; i < 5; i++) {
        if (agent.detect(AgentDetection.Block, FORWARD)) {
            agent.destroy(FORWARD)
        }
    }
})
```

## Пройди дальше

После условия, но внутри цикла, добавь перемещение вперёд на 1 бл.

```blocks
player.onChat("nysnow", function () {
    agent.setSlot(1)
    for (let i = 0; i < 5; i++) {
        if (agent.detect(AgentDetection.Block, FORWARD)) {
            agent.destroy(FORWARD)
        }
        agent.move(FORWARD, 1)
    }
})
```

## Финиш

После всего цикла добавь «агент: разместить вперёд».

```blocks
player.onChat("nysnow", function () {
    agent.setSlot(1)
    for (let i = 0; i < 5; i++) {
        if (agent.detect(AgentDetection.Block, FORWARD)) {
            agent.destroy(FORWARD)
        }
        agent.move(FORWARD, 1)
    }
    agent.place(FORWARD)
})
```

## Запуск и проверка

Нажми зелёную кнопку запуска ▶ в MakeCode. Вернись в игру, открой чат клавишей T и введи nysnow без косой черты. После выполнения нажми «Проверить» у персонажа.

```blocks
player.onChat("nysnow", function () {
    agent.setSlot(1)
    for (let i = 0; i < 5; i++) {
        if (agent.detect(AgentDetection.Block, FORWARD)) {
            agent.destroy(FORWARD)
        }
        agent.move(FORWARD, 1)
    }
    agent.place(FORWARD)
})
```
