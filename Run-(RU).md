# Как запустить мод (04.08.25)

## Подготовка

Необходимо скопировать ресурсы в локальные для директорий с Forge и Fabric для этого необходимо запустить

```bash
# Подробнее в странице Script
python3 generate_resources.py
python3 merge_resources.py
python3 copy_resources.py
```
или
```bash
# Использование только сгенирированных ресурсов в моде
copy_dirs.py
```

## Запуск Fabric

Для того, чтобы запустить Fabric необходимо исполнить команду (Linux)
```bash
./gradlew fabric:runClient
```
или (в Windows)
```
gradlew fabric:runClient
```

## Запуск Forge

Так как на данный момент запуск Forge при помощи `forge:runClient` невозможно, то для быстрого запуска в IDE и в терминале был создан скрипт `run_forge_client.sh`, позволяющий сделать сборку (т.е. запуск `forge:build` и копирование собранного архива .jar в директорию /mods существующего instance MultiMC и запуск его)