# Fractal Worlds — Gallery

Публичная статичная галерея авторских фрактальных обоев. Проект рассчитан на GitHub Pages и не требует сборки, сервера, базы данных или внешних JavaScript-библиотек.

## Структура

- `index.html` — интерфейс галереи, просмотр работ, фильтры и блок донатов.
- `data/works.json` — список опубликованных ассетов.
- `data/settings.json` — настройки ссылок и QR-кода.
- `assets/previews/` — изображения-превью для публичной галереи.
- `assets/donations/donation-qr.png` — QR-код для донатов.

## Как добавить новую работу

1. Подготовь публичное превью в JPG или WebP. Для продаваемых работ не используй здесь полноразмерный оригинал: галерея публичная.
2. Загрузи файл в `assets/previews/`, например `cosmic-depths-02.webp`.
3. Открой `data/works.json` и добавь в массив `items` новый объект:

```json
{
  "id": "cosmic-depths-02",
  "title": "Cosmic Depths 02",
  "collection": "Cosmic Depths",
  "family": "Mandelbrot",
  "palette": "Deep Space",
  "format": "phone",
  "resolution": "2160×3840",
  "preview": "assets/previews/cosmic-depths-02.webp",
  "getlyUrl": "https://www.getly.store/...",
  "description": "Краткое описание работы.",
  "tags": ["cosmic", "blue", "abstract"],
  "featured": false,
  "date": "2026-12-31"
}
```

4. Заполни ссылку `getlyUrl`, когда товар опубликован. До этого карточка покажет «Скоро на Getly».
5. Сохрани изменения. После публикации GitHub Pages обновит галерею.

### Поля карточки

- `id` — уникальный латинский идентификатор.
- `title` — название работы.
- `collection` — название коллекции.
- `family` — семейство фрактала.
- `palette` — название палитры.
- `format` — `phone`, `desktop` или `square`.
- `resolution` — разрешение файла.
- `preview` — путь к превью.
- `getlyUrl` — ссылка на товар Getly.
- `description` — описание для просмотра.
- `tags` — поисковые теги.
- `featured` — показывать выше остальных.
- `date` — дата публикации в формате YYYY-MM-DD.

## Как добавить QR-код

1. Сохрани проверенный QR-код в PNG.
2. Загрузи его как `assets/donations/donation-qr.png`.
3. При необходимости укажи ссылку в поле `donationUrl` файла `data/settings.json`.

Если QR-файл ещё не добавлен, на странице будет показана аккуратная заглушка.

## Публикация через GitHub Pages

В репозитории открой **Settings → Pages**. В разделе Build and deployment выбери **Deploy from a branch**, ветку `main` и папку `/(root)`, затем сохрани.

После первой публикации галерея будет доступна по адресу:

https://mobigametim-bit.github.io/gallery_fraktals/

## Важное о правах и продаже

Галерея публичная. Всё, что лежит в репозитории, может быть скачано посетителями. Поэтому здесь хранятся только превью, а полноразмерные коммерческие файлы размещаются в Getly.