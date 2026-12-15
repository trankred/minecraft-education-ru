# Сигналы на рулёжке

## Команда запуска

В блоке «при команде чата» измени название команды на signal.

```blocks
player.onChat("signal", function () {

})
```

## Условие

Из раздела «Логика» добавь блок «если ... то ... иначе». Из раздела «Агент» перетащи в условие блок обнаружения препятствия. Выбери блок и направление «вперёд».

```blocks
player.onChat("signal", function () {
    if (agent.detect(AgentDetection.Block, FORWARD)) {
    } else {
    }
})
```

## Если путь закрыт

Внутри ветки «то» добавь поворот вправо и перемещение вперёд на 3 блока.

```blocks
player.onChat("signal", function () {
    if (agent.detect(AgentDetection.Block, FORWARD)) {
        agent.turn(TurnDirection.Right)
        agent.move(FORWARD, 3)
    } else {
    }
})
```

## Если путь свободен

В ветку «иначе» добавь перемещение вперёд на 3 блока.

```blocks
player.onChat("signal", function () {
    if (agent.detect(AgentDetection.Block, FORWARD)) {
        agent.turn(TurnDirection.Right)
        agent.move(FORWARD, 3)
    } else {
        agent.move(FORWARD, 3)
    }
})
```

## Флажок и проверка

После всего блока условия добавь «агент: разместить вперёд». Нажми зелёную кнопку запуска, затем введи signal в чате. Проверь оба варианта у диспетчера.

```blocks
player.onChat("signal", function () {
    if (agent.detect(AgentDetection.Block, FORWARD)) {
        agent.turn(TurnDirection.Right)
        agent.move(FORWARD, 3)
    } else {
        agent.move(FORWARD, 3)
    }
    agent.place(FORWARD)
})
```
