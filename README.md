# Spawner Icons

**Spawner Icons** — клиентский Fabric-мод для **Minecraft 1.21.10–1.21.11** (Java 21), который показывает иконку моба прямо на предмете спавнера. Больше не нужно гадать, кто внутри клетки: пустой спавнер получает значок с вопросительным знаком, а спавнер с мобом — иконку этого моба (88+ иконок).

> **Spawner Icons** is a client-side Fabric mod for **Minecraft 1.21.10–1.21.11** (Java 21) that shows the mob inside a spawner item as an icon (spawn egg art); empty spawners get a question mark. No server installation needed.

## Возможности

- **Иконка моба на спавнере:** предмет `Spawner` в инвентаре, сундуке или руке показывает иконку моба, который внутри (по данным `BlockEntityData` / `SpawnData` / `SpawnPotentials`).
- **88+ иконок мобов** из ресурсов мода (`assets/spawnericons/textures/gui/mob`), включая мобов модов, если их id совпадает с иконкой.
- **Пустой спавнер** получает значок с вопросом (`unknown.png`), повреждённые данные не рисуют ложную иконку.
- **Только клиент:** на сервере ничего устанавливать не нужно; мод не влияет на геймплей и не требует Fabric API.
- **Мульти-версионная сборка:** Minecraft **1.21.11** и **1.21.10** из одних исходников.

## Установка

1. Установите Fabric Loader для Minecraft 1.21.10 или 1.21.11.
2. Положите подходящий jar в папку `mods`.
3. Запустите игру — иконки появятся автоматически.

## Сборка

```powershell
# Все поддерживаемые версии (1.21.11, 1.21.10) -> release/
powershell -ExecutionPolicy Bypass -File .\build-all.ps1

# Одна версия
.\gradlew.bat clean build -Pmc=1.21.11
```

## English

**Spawner Icons** shows the mob inside a spawner item as an icon using spawn egg art; empty spawners get a question mark. Client-side only, no Fabric API required. Supports Minecraft 1.21.11 (`spawnericons-1.0.0.jar`) and 1.21.10 (`spawnericons-1.0.0-mc1.21.10.jar`). Drop the jar into `mods` and launch the game.

## Автор и лицензия / Author & License

- **Автор / Author:** VixoStudio
- **Лицензия / License:** [MIT](LICENSE) — Copyright (c) 2026 VixoStudio
- **Discord (баги и идеи / bugs & ideas):** https://discord.gg/ChRFmkpjKT
- **Исходники / Source:** https://github.com/VixoStudio/SpawnerIcons
