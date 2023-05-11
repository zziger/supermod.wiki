Ивенты позволяют выполнять нужный код при выполнении какого-либо события

# Ивент `_unload`

Выполняется перед выгрузкой текущего мода

<details>
<summary><b>Пример</b></summary><br/><blockquote>

```lua
local events = require("events")

events.on("_unload", function()
    print("Мод выгружен!")
end)
```
</blockquote></details>

# Ивент `gameLoaded`

Ивент выполняется в момент когда игра завершает загрузку

<details>
<summary><b>Пример</b></summary><br/><blockquote>

```lua
local events = require("events")

events.on("gameLoaded", function()
    print("Игра загружена!")
end)
```
</blockquote></details>

# Ивент `soundsLoaded`

Ивент выполняется в момент когда завершает загрузку музыки и звуков

<details>
<summary><b>Пример</b></summary><br/><blockquote>

```lua
local events = require("events")

events.on("soundsLoaded", function()
    print("Звуки загружены!")
end)
```
</blockquote></details>

# Ивент `beforeTick`

Ивент выполняется перед отрисовкой каждого кадра

<details>
<summary><b>Пример</b></summary><br/><blockquote>

```lua
local events = require("events")

events.on("beforeTick", function()
    print("Сейчас будет кадр!")
end)
```
</blockquote></details>

# Ивент `afterTick`

Ивент выполняется после отрисовки каждого кадра

<details>
<summary><b>Пример</b></summary><br/><blockquote>

```lua
local events = require("events")

events.on("afterTick", function()
    print("Кадр был отрисован!")
end)
```
</blockquote></details>

# Ивент `modLoad`

Ивент выполняется каждый раз когда загружается какой-либо мод

## Параметры

| Название | Тип | Описание |
| --- | --- | --- |
| modInfo | Обьект [ModInfo](Lua-API#modinfo) | Информация о загруженном моде |

<details>
<summary><b>Пример</b></summary><br/><blockquote>

```lua
local events = require("events")

events.on("modLoad", function(event)
    print("Мод " .. event.modInfo.title .. " был загружен")
end)
```
</blockquote></details>

# Ивент `modUnload`

Ивент выполняется каждый раз когда выгружается какой-либо мод

## Параметры

| Название | Тип | Описание |
| --- | --- | --- |
| modInfo | Обьект [ModInfo](Lua-API#modinfo) | Информация о выгруженном моде |

<details>
<summary><b>Пример</b></summary><br/><blockquote>

```lua
local events = require("events")

events.on("modUnload", function(event)
    print("Мод " .. event.modInfo.title .. " был выгружен")
end)
```
</blockquote></details>

# Ивент `windowEvent`

Ивент выполняется когда вызывается событие окна

## Параметры

| Название | Тип | Описание |
| --- | --- | --- |
| hWnd | Число | Адрес окна |
| msg | Число | Идентификатор ивента |
| lParam | Число | Параметр L ивента (зависит от ивента) |
| wParam | Число | Параметр W ивента (зависит от ивента) |

<details>
<summary><b>Пример</b></summary><br/><blockquote>

```lua
local events = require("events")

events.on("windowEvent", function(event)
    if event.msg == 0x6 then
        print("Окно игры было активировано")
    end
end)
```
</blockquote></details>
