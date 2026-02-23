# Codex Desktop Rebuild

Кроссплатформенная сборка на Electron для настольного приложения OpenAI Codex.

## Поддерживаемые платформы

| Платформа | Архитектура | Статус |
| --------- | ----------- | ------ |
| macOS     | x64, arm64  | ✅      |
| Windows   | x64         | ✅      |
| Linux     | x64, arm64  | ✅      |

## Сборка

```bash
# Установка зависимостей
npm install

# Сборка для текущей платформы
npm run build

# Сборка для конкретной платформы
npm run build:mac-x64
npm run build:mac-arm64
npm run build:win-x64
npm run build:linux-x64
npm run build:linux-arm64

# Сборка для всех платформ
npm run build:all
```

## Разработка

```bash
npm run dev
```

## Структура проекта

```
├── src/
│   ├── .vite/build/     # Основной процесс (Electron)
│   └── webview/         # Рендерер (Frontend)
├── resources/
│   ├── electron.icns    # Иконка приложения
│   └── notification.wav # Звук уведомления
├── scripts/
│   └── patch-copyright.js
├── forge.config.js      # Конфигурация Electron Forge
└── package.json
```

## CI/CD

GitHub Actions автоматически выполняет сборку при:

* Push в ветку `master`
* Создании тега `v*` → создаётся черновик релиза (draft release)

## Благодарности

**© OpenAI · Cometix Space**

* [OpenAI Codex](https://github.com/openai/codex) — оригинальный Codex CLI (лицензия Apache-2.0)
* [Cometix Space](https://github.com/Haleclipse) — кроссплатформенная переработка и бинарные файлы [@cometix/codex](https://www.npmjs.com/package/@cometix/codex)
* [Electron Forge](https://www.electronforge.io/) — инструмент для сборки

## Лицензия

Данный проект представляет собой кроссплатформенную пересборку настольного приложения Codex.

Оригинальный Codex CLI от OpenAI распространяется по лицензии Apache-2.0.
