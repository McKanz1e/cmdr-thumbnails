# Мініатюри для Cmdr 0.61.0

Патч додає перемикач **Thumbnails** до файлової панелі Cmdr. У цьому режимі панель показує сітку з мініатюрами зображень і звичайними значками для інших файлів. Сітка доступна для локальних файлів у повному режимі списку.

Патч призначений для вихідного коду Cmdr 0.61.0 (`61612c0`). Для використання потрібна окрема збірка Cmdr. [Випуск Cmdr 0.61.0](https://github.com/getcmdr/cmdr/releases/tag/v0.61.0)

- [Apparoo Labs — сайт проєктів автора патча](https://apparoolabs.pages.dev/uk/)
- [Cmdr — офіційний сайт файлового менеджера](https://getcmdr.com/)

```sh
git clone --branch v0.61.0 https://github.com/getcmdr/cmdr.git
cd cmdr
git apply --check /absolute/path/to/cmdr-v0.61.0-thumbnails.patch
git apply /absolute/path/to/cmdr-v0.61.0-thumbnails.patch
pnpm install
pnpm build
```

Системні залежності для збірки описані в документації проєкту. Патч перевірено на чистих джерелах версії 0.61.0. Для інших версій потрібна окрема перевірка. [Документація Cmdr для розробників](https://github.com/getcmdr/cmdr/blob/v0.61.0/CONTRIBUTING.md)

Вихідний код Cmdr 0.61.0 поширюється під Business Source License 1.1. Копію ліцензії додано до пакета. [LICENSE](LICENSE)
