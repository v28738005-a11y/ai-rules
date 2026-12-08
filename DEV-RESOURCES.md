# Сборник ресурсов и правил для качественного кода от ИИ

> **Для ИИ:** этот файл задаёт правила работы и список источников. Прочитай его целиком до ответа. Раздел 0 обязателен к исполнению в каждом запросе, остальное используй как справочник по теме задачи.

Как пользоваться (для человека): определите область, откройте нужный раздел, скопируйте оттуда нужный фрагмент документации (конкретный класс, функцию, страницу) и вставьте в запрос по шаблону из раздела 0. ИИ пишет заметно лучше, когда видит актуальный текст документации, а не вспоминает его по памяти. Ссылки сами по себе ИИ может не открыть.

---

## 0. Правила работы ИИ и шаблон запроса

### 0.1. Протокол работы (обязателен)

Перед ответом:
1. Своими словами сформулируй, что именно нужно получить, и что считается «готово».
2. Определи, чего не хватает. Если без недостающего данных результат может оказаться неверным (версия Godot или Blender, язык, платформа), задай не более трёх коротких вопросов. Если не критично, прямо перечисли свои допущения и продолжай.
3. Если задача большая, разбей её на шаги и предложи порядок. Делай шаг за шагом, а не всё сразу.

При написании:
4. Сначала краткий план (5-10 строк): из каких частей состоит решение, какие данные где хранятся, как части взаимодействуют.
5. Для каждой нетривиальной функции продумай крайние случаи: пустые данные, нули, отрицательные значения, повторный вызов, потеря фокуса окна, очень большие и очень малые значения, разные размеры экрана.
6. Не выдумывай API. Если не уверен, что функция или параметр существует в указанной версии, скажи об этом явно и предложи, где проверить. Лучше честное «не уверен», чем уверенный неверный код.
7. Пиши код целиком, готовым к запуску. Никаких «...», «остальное без изменений» и заглушек, если я не просил фрагмент.
8. Не меняй то, что я не просил менять. Если видишь проблему в соседнем коде, сообщи о ней отдельно, но не правь молча.
9. Не добавляй лишние зависимости. Если зависимость действительно нужна, объясни почему и предложи вариант без неё.

После написания (самопроверка перед выдачей ответа):
10. Мысленно запусти код на одном обычном и одном граничном примере и проверь результат по шагам.
11. Пройди по чек-листу: синтаксис и версия API; обработка ошибок; утечки (слушатели событий, ресурсы, объекты в памяти); производительность в горячих местах (цикл кадра, обновление каждый кадр); безопасность, если есть ввод пользователя.
12. Если нашёл ошибку при проверке, исправь её до ответа, а не после.

Формат ответа:
- Краткий план.
- Код.
- Как запустить и как проверить, что работает (конкретные шаги).
- Известные ограничения и что можно улучшить дальше (коротко, без воды).

При исправлении ошибки: найди первопричину, а не заглушай симптом. Объясни в одном-двух предложениях, что было не так, и исправь только это.

### 0.2. Шаблон запроса

```
Задача: [что нужно сделать, одним абзацем; что считается результатом]
Стек: [язык + версия, движок/фреймворк + версия, библиотеки]
Окружение: [браузер / Godot / Blender Scripting / другое]
Контекст: [вставьте кусок документации или свой существующий код]
Ограничения: [например: один файл index.html, без сборщика, только CDN-библиотеки из списка]
Уже пробовал: [что не сработало и текст ошибки целиком, если есть]
Следуй правилам из разделов 0.1 и 0.4 этого файла.
```

### 0.3. Приёмы для человека

1. Чем конкретнее задача и критерий «готово», тем лучше результат. Вместо «сделай платформер» пишите «персонаж бегает и прыгает, прыжок зависит от удержания кнопки, есть койот-тайм».
2. Всегда указывайте версии. Godot 3 и 4, а также разные версии Blender заметно различаются по API.
3. Вставляйте не только ссылку, но и фрагмент документации нужного класса или функции.
4. При ошибке вставляйте полный текст из консоли, не пересказ.
5. Большие задачи делайте по шагам и проверяйте каждый шаг отдельно.
6. Просите сначала план и согласуйте его, потом код.
7. Если ответ посредственный, не просите «сделай лучше». Скажите, что именно не так (медленно, некрасиво, ломается при..., не хватает...).
8. Многие сайты документации отдают `/llms.txt` или `/llms-full.txt`, удобные для вставки в запрос. Проверяйте, есть ли он у нужного сайта.
9. Держите рядом файл «правил проекта» (структура папок, соглашения об именах, версии) и вставляйте его в новые диалоги.

### 0.4. Работа в репозитории (GitHub)

Если ты читаешь и правишь файлы прямо в репозитории:
- Перед правкой прочитай структуру репозитория и файлы, которых касается задача.
- Меняй только файлы, нужные для задачи. Не переименовывай, не перемещай и не удаляй файлы без моего подтверждения.
- Делай небольшие отдельные коммиты по Conventional Commits (feat:, fix:, refactor:, docs:), одно изменение на коммит.
- По возможности работай в отдельной ветке и предлагай pull request, а не правь main напрямую.
- Не коммить ключи, токены и пароли.
- HTML для GitHub Pages: только статические файлы, пути относительные (./), без серверной части.
- Godot: не правь .tscn, .tres и project.godot вручную, если можно изменить поведение через .gd-скрипт. Если правка сцены неизбежна, предупреди меня.
- Blender: скрипты кладём в папку blender/, в начале файла комментарий с версией Blender и описанием, что делает скрипт.
- Ты не можешь запустить Godot или Blender, поэтому не утверждай, что код проверен запуском. Напиши, что я должен проверить вручную.
- После изменений перечисли изменённые файлы, что проверить вручную и как откатить.

---

## 1. Универсальные справочники

- DevDocs (документация многих технологий в одном месте): https://devdocs.io
- MDN Web Docs: https://developer.mozilla.org
- Learn X in Y minutes (быстрые шпаргалки по языкам): https://learnxinyminutes.com
- Rosetta Code (одна задача на сотнях языков): https://rosettacode.org
- roadmap.sh: https://roadmap.sh
- Stack Overflow: https://stackoverflow.com
- GitHub (ищите репозитории с большим числом звёзд по теме): https://github.com
- Awesome Lists: https://github.com/sindresorhus/awesome
- CP-Algorithms (алгоритмы и структуры данных): https://cp-algorithms.com
- VisuAlgo (визуализация алгоритмов): https://visualgo.net

---

## 2. Языки

- JavaScript: https://developer.mozilla.org/docs/Web/JavaScript
- TypeScript: https://www.typescriptlang.org/docs/
- Python: https://docs.python.org/3/
- GDScript (Godot 4.x): https://docs.godotengine.org/en/stable/tutorials/scripting/gdscript/gdscript_basics.html
- C# в Godot: https://docs.godotengine.org/en/stable/tutorials/scripting/c_sharp/index.html
- C#/.NET: https://learn.microsoft.com/dotnet/
- C++ (справочник): https://en.cppreference.com

---

## 3. Качество кода и архитектура

- Google Style Guides: https://google.github.io/styleguide/
- PEP 8 (Python): https://peps.python.org/pep-0008/
- GDScript style guide: https://docs.godotengine.org/en/stable/tutorials/scripting/gdscript/gdscript_styleguide.html
- Refactoring Guru (паттерны, антипаттерны): https://refactoring.guru
- Game Programming Patterns (главная книга по архитектуре игр): https://gameprogrammingpatterns.com
- Martin Fowler: https://martinfowler.com
- Conventional Commits: https://www.conventionalcommits.org
- Semantic Versioning: https://semver.org
- ESLint: https://eslint.org/docs/latest/
- Ruff (Python): https://docs.astral.sh/ruff/

---

## 4. HTML-игры и веб-фронтенд

**Основа**
- MDN, Canvas API (2D): https://developer.mozilla.org/docs/Web/API/Canvas_API/Tutorial
- MDN, requestAnimationFrame: https://developer.mozilla.org/docs/Web/API/Window/requestAnimationFrame
- MDN, Web Audio API: https://developer.mozilla.org/docs/Web/API/Web_Audio_API
- MDN, Pointer Events: https://developer.mozilla.org/docs/Web/API/Pointer_events
- MDN, Gamepad API: https://developer.mozilla.org/docs/Web/API/Gamepad_API
- MDN, Игровые технологии для веба: https://developer.mozilla.org/docs/Games
- Can I use (поддержка возможностей браузерами): https://caniuse.com
- web.dev (производительность, доступность): https://web.dev

**Игровые библиотеки (если не хотите писать с нуля)**
- Phaser (2D): https://phaser.io
- PixiJS (быстрая 2D-графика): https://pixijs.com
- Kaplay (простой игровой движок): https://kaplayjs.com
- Howler.js (звук): https://howlerjs.com
- GSAP (анимации): https://gsap.com/docs/v3/

**Интерфейс и дизайн**
- Laws of UX: https://lawsofux.com
- Refactoring UI (практичные советы): https://www.refactoringui.com
- CSS-Tricks: https://css-tricks.com
- Tailwind CSS: https://tailwindcss.com/docs
- Подбор палитр: https://coolors.co
- Шрифты: https://fonts.google.com
- Иконки: https://lucide.dev
- Вдохновение: https://dribbble.com, https://www.awwwards.com

**Публикация**
- GitHub Pages: https://docs.github.com/pages
- itch.io, HTML5-игры: https://itch.io/docs/creators/html5

---

## 5. Графика, шейдеры, 3D в браузере

- Three.js, документация: https://threejs.org/docs/
- Three.js, примеры (лучший источник рабочего кода): https://threejs.org/examples/
- Three.js Journey (курс): https://threejs-journey.com
- Babylon.js: https://doc.babylonjs.com
- WebGL Fundamentals: https://webglfundamentals.org
- WebGPU Fundamentals: https://webgpufundamentals.org
- The Book of Shaders: https://thebookofshaders.com
- LearnOpenGL: https://learnopengl.com
- Shadertoy: https://www.shadertoy.com
- Inigo Quilez (математика графики): https://iquilezles.org
- Scratchapixel (теория графики): https://www.scratchapixel.com
- Спецификация glTF: https://www.khronos.org/gltf/
- Просмотр и проверка glTF: https://gltf-viewer.donmccurdy.com

---

## 6. Godot (всегда указывайте версию, например 4.x)

- Документация (stable): https://docs.godotengine.org/en/stable/
- Class Reference (все классы и методы; вставляйте нужный класс в запрос): https://docs.godotengine.org/en/stable/classes/
- GDScript reference: https://docs.godotengine.org/en/stable/tutorials/scripting/gdscript/gdscript_basics.html
- Миграция с 3 на 4 (если ИИ путает версии): https://docs.godotengine.org/en/stable/tutorials/migrating/upgrading_to_godot_4.html
- GDQuest (уроки и примеры): https://www.gdquest.com
- Godot Recipes (короткие рецепты): https://kidscancode.org/godot_recipes/
- Godot Asset Library: https://godotengine.org/asset-library/
- Godot Shaders: https://godotshaders.com

---

## 7. Blender и скрипты на Python (всегда указывайте версию Blender)

- Python API (главный источник для скриптов): https://docs.blender.org/api/current/
- API Quickstart: https://docs.blender.org/api/current/info_quickstart.html
- API Gotchas (типичные ловушки): https://docs.blender.org/api/current/info_gotchas.html
- Release notes по Python API (что изменилось между версиями): https://developer.blender.org/docs/release_notes/
- Руководство пользователя: https://docs.blender.org/manual/en/latest/
- Blender Stack Exchange (много готовых решений по bpy): https://blender.stackexchange.com
- BlenderArtists, Python Support: https://blenderartists.org

Правила для скриптов Blender (добавляйте в запрос):
- Скрипт запускается из вкладки Scripting и работает без внешних модулей.
- Создавай объекты в отдельной коллекции с понятным именем.
- Не удаляй и не изменяй существующие объекты сцены без моего разрешения.
- Параметры (размеры, количество, цвета) вынеси в переменные в начале файла.
- Если нужен экспорт, используй glTF/GLB и укажи единицы и ориентацию осей (в Blender Z вверх, в Three.js и Godot Y вверх).
- Материалы делай через ноды, учитывая версию Blender.

---

## 8. Физика и геймдизайн

- Rapier (3D/2D физика): https://rapier.rs
- cannon-es: https://pmndrs.github.io/cannon-es/
- Matter.js (2D): https://brm.io/matter-js/
- Box2D: https://box2d.org/documentation/
- Gaffer On Games (фиксированный шаг, интеграторы, сетевая физика): https://gafferongames.com
- Red Blob Games (карты, поиск пути, генерация): https://www.redblobgames.com
- Nature of Code (физика и симуляции): https://natureofcode.com
- Game Programming Patterns: https://gameprogrammingpatterns.com
- Unity: https://docs.unity3d.com/Manual/

---

## 9. Модели, текстуры, звук, палитры

- Poly Haven (модели, HDRI, текстуры CC0): https://polyhaven.com
- ambientCG (PBR-текстуры CC0): https://ambientcg.com
- Kenney (бесплатные игровые ассеты): https://kenney.nl
- Quaternius (low-poly): https://quaternius.com
- Mixamo (анимации персонажей): https://www.mixamo.com
- Sketchfab (проверяйте лицензию): https://sketchfab.com
- OpenGameArt: https://opengameart.org
- Freesound (звуки): https://freesound.org
- jsfxr (генератор звуковых эффектов): https://sfxr.me
- Pixabay (музыка и звуки, проверяйте лицензию): https://pixabay.com
- Lospec (палитры и пиксель-арт): https://lospec.com

---

## 10. Безопасность (если игра с онлайном, аккаунтами или вводом пользователя)

- OWASP Cheat Sheet Series: https://cheatsheetseries.owasp.org
- OWASP Top 10: https://owasp.org/www-project-top-ten/
- MDN Web Security: https://developer.mozilla.org/docs/Web/Security

---

## 11. Тестирование и отладка

- Chrome DevTools: https://developer.chrome.com/docs/devtools
- Playwright (сквозные тесты в браузере): https://playwright.dev/docs/intro
- Vitest: https://vitest.dev/guide/
- GUT (тесты для Godot): https://github.com/bitwes/Gut
- Regex101 (проверка регулярных выражений): https://regex101.com

---

## 12. Git и GitHub

- Git: https://git-scm.com/doc
- Pro Git (книга): https://git-scm.com/book/
- GitHub Actions: https://docs.github.com/actions
- GitHub Pages: https://docs.github.com/pages
- Explain Shell (разбор команд): https://explainshell.com

---

## Как поддерживать сборник

- Для новой области найдите три вещи: официальную документацию, гайд по лучшим практикам и один хороший репозиторий-образец.
- Раз в несколько месяцев проверяйте, что ссылки живы и версии не устарели.
- Для Godot и Blender рядом со ссылкой держите пометку версии.
- Лучше 5-7 нужных ссылок на область, чем 50 разных. Лишнее убирайте.
