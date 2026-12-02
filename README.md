# fls76.github.io

Корневой сайт FLS76 на GitHub Pages.

Здесь лежат файлы подтверждения поисковых систем:

- `yandex_fcb6188ad8facf5f.html` — Яндекс Вебмастер;
- `google5492afff97390bce.html` — Google Search Console.

Их нельзя удалять и нельзя добавлять в `.gitignore`: поисковики периодически
перепроверяют права на сайт.

Карта сайта — `sitemap.xml` — перечисляет корень и все страницы проекта.
Генерируется скриптом `tools/gen-sitemap.js` в проекте, руками не править.
`robots.txt` указывает поисковикам на эту карту.

Основной проект: https://fls76.github.io/flowchart-guide-visual-novels.github.io/
