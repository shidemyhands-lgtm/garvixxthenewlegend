# PepeUpz

Сервер раздаёт `public/index.html` и держит комнаты для режима Battle.

## Структура (всё кладётся в КОРЕНЬ репозитория)

```
Dockerfile
render.yaml
package.json
server.js
.dockerignore
.gitignore
public/
  index.html      <- твой 67.html
```

## Деплой на Render

1. Удали старый пустой `Dockerfile` из репозитория и залей эти файлы в корень ветки `main`.
2. Render -> New -> Web Service -> репозиторий -> Runtime: Docker
   (Dockerfile Path: `./Dockerfile`, Root Directory оставь пустым).
   Либо New -> Blueprint, он сам прочитает `render.yaml`.
3. Health Check Path: `/healthz`. Переменные окружения не нужны (PORT ставит Render).

## Локально

```
node server.js     # http://localhost:10000
```

## Заметки

- Комнаты живут в памяти: после рестарта/сна сервиса (free-план засыпает) они пропадают. Инстанс должен быть один.
- Баланс и инвентарь хранятся на клиенте, сервер только синхронизирует матчи (кто что выбил).
