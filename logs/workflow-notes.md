# Workflow Notes 
## Dungeon Quest: Shadows of the Deep

### Базовые параметры (Fixed)
| Параметр | Значение | Примечание |
| :--- | :--- | :--- |
| **Checkpoint** | SDXL Base 1.0 | Основной чекпоинт |
| **VAE** | sdxl_vae.safetensors | Если доступен отдельный |
| **Sampler** | DPM++ 2M Karras | Рекомендуется для SDXL |
| **Scheduler** | Karras | Стандарт для SDXL |
| **Steps** | 30 | Баланс качество/скорость |
| **CFG Scale** | 7.0 | Среднее следование промпту |
| **Latent Size** | 1024x1024 | Native SDXL resolution |
| **Seed** | 42424242 | ФИКСИРОВАТЬ для воспроизводимости |

### Workflow Graph Structure

Load Checkpoint → CLIP Text Encode (Positive) → KSampler → VAE Decode → Save Image 
             ↘ CLIP Text Encode (Negative) ↗ 
                      ↑ Empty Latent Image


### Генерация по ассетам

#### Asset 01: Воин в Хабе (Main Menu)
| Параметр | Значение |
| :--- | :--- |
| **Prompt** | `warrior back view in dark fantasy hub room, pixel art style, dark fantasy game concept, #191c21 dark background, #ffa800 golden torch accents, dim atmospheric lighting, third person view, moody, detailed, retro 32bit` |
| **Seed** | `42424242` |
| **Variations** | CFG: `6.0 → 7.0 → 8.0` |
| **Выбранный вариант** | CFG `7.0` — лучший баланс деталей и стиля |
| **Вывод** | Спина персонажа читается хорошо, но требуется усилить золотые акценты в промпте |

#### Asset 02: Боевая сцена (Combat)
| Параметр | Значение |
| :--- | :--- |
| **Prompt** | `pixel art battle scene, warrior dodging left from goblin boss attack, motion blur trail effect, red danger flash, dark dungeon background, high contrast, action shot, dynamic angle, #191c21 dark background with #ffa800 golden hit effects` |
| **Seed** | `42424243` |
| **Variations** | Steps: `25 → 30 → 35` |
| **Выбранный вариант** | Steps `30` — достаточно деталей без перешарпа |
| **Вывод** | Динамика передана, но pixel art местами размывается из-за motion blur |

#### Asset 03: Экран смерти (UI)
| Параметр | Значение |
| :--- | :--- |
| **Prompt** | `pixel art game over screen, black background with crack effects, large text YOU DIED in red pixel font with glow, run statistics below, golden essence icon pulsing, dark souls vibe, minimal UI, #191c21 background with #ff4444 red text and #ffa800 gold accents` |
| **Seed** | `42424244` |
| **Variations** | Sampler: `Euler → DPM++ 2M Karras` |
| **Выбранный вариант** | `DPM++ 2M Karras` — чище рендерит геометрию |
| **Вывод** | SDXL плохо генерирует читаемый текст. Текст будет добавляться вручную в Aseprite/Figma |

#### Asset 04: Легендарный меч (Item Icon)
| Параметр | Значение |
| :--- | :--- |
| **Prompt** | `pixel art sword icon 64x64, legendary item, orange #ffa800 glow effect around blade, pulsing rune on steel, dark #191c21 background, purple border frame for epic rarity, detailed hilt, magical enchantment visible, item display style, game inventory icon` |
| **Seed** | `42424245` |
| **Variations** | Latent Size: `512x512 → 1024x1024` |
| **Выбранный вариант** | `1024x1024` с последующим ресайзом в редакторе |
| **Вывод** | Иконка читается отлично, свечение и ранг переданы корректно |

### Итоги и выводы
| Вопрос | Ответ |
| :--- | :--- |
| **Что получилось лучше всего?** | Item Icon (меч) — чёткий pixel art, точная палитра, готов к использованию как референс |
| **Что требует доработки?** | Текст на UI экранах — SDXL не предназначен для типографики |
| **Какой checkpoint использовать дальше?** | `SDXL Base 1.0` + тест специализированных Pixel Art моделей (PixelArt-XL, Anything V5) |
| **Что менять в следующей итерации?** | Добавить ControlNet для контроля позы персонажей и композиции |
| **Воспроизводимость** | ✅ Seed зафиксирован, workflow сохранён, параметры задокументированы |

## Итерация 2: Корректировка под геймплейный вид
**Причина:** Первые генерации выглядели как концепт-арты/постеры, а не как скриншоты из игры. Меч выглядел пластиковым.

**Изменения в промптах:**
- Ассет 02: Добавлены `gameplay screenshot`, `over-the-shoulder perspective`, `player arm visible`. Убран `cinematic`.
- Ассет 03: Сфокусирован на `UI layout` и `semi-transparent overlay`. Текст будет добавляться вручную (стандартный пайплайн для AI-UI).
- Ассет 04: Заменены материалы на `forged steel`, `obsidian`, `sharp metallic reflections`. Добавлен negative `plastic, toy, cartoon`. CFG повышен до 8.0.

**Результат:** Композиции стали ближе к реальному интерфейсу и геймплею. Меч приобрёл вес и детализацию. Лейаут смерти готов к наложению текста.

---

## HW05 — Style A/B test (Flux, ComfyUI Cloud)

> Заполни этот блок после генерации A/B серии. Важно: **одна модель + один template + один anchor asset**.

### Контекст
- **Модель**: Flux.1 Dev
- **Workflow template**: Text to Image (Flux.1 Dev)
- **Anchor asset**: Hero portrait (half-body) — **Shiro, Lord of the Ashes**

### Фиксировали (не меняли)
- Модель
- Template
- Anchor asset
- Prompt skeleton (общий каркас)
- Aspect ratio / size
- Seed policy: fixed — **42424242**

### Что меняли
- **Direction A**: crisp pixel clusters, hard edges, limited dithering, sharp outline, sprite readability, minimal background, torch rim light, matte steel, rough cloth
- **Direction B**: softer shading, painterly pixel feel, subtle gradients, less outline, atmospheric fog, glow bloom around amber light, cinematic contrast

### Таблица серии (минимум 6 строк)

| Img | Direction | Seed | Что меняли | Что получилось | Keep/Drop | Filename (в `outputs/selected/`) |
|---|---|---:|---|---|---|---|
| 01 | A | 42424242 | A-маркеры пиксельной резкости | стабильный силуэт, ровная плотность пикселей | Keep | `01-w05-style-a-01.png` |
| 02 | A | 42424242 | A-маркеры пиксельной резкости | атмосферно, хорошо читается плащ и сутулость | Keep | `02-w05-style-a-02.png` |
| 03 | A | 42424242 | A-маркеры пиксельной резкости | лучший баланс читаемости и мрачного тона | Keep | `03-w05-style-a-03.png` |
| 04 | B | 42424242 | B-маркеры мягкого шейдинга | интересный свет, но форма менее жёсткая | Keep | `04-w05-style-b-01.png` |
| 05 | B | 42424242 | B-маркеры мягкого шейдинга | хорошая атмосфера, но меньше пиксельной чёткости | Keep | `05-w05-style-b-02.png` |
| 06 | B | 42424242 | B-маркеры мягкого шейдинга | мягкий вид, местами “постерность” | Keep | `06-w05-style-b-03.png` |
| 07 | Baseline | 42424242 | финальный отбор | референсный кадр baseline-направления | Keep | `w05-baseline` |

### Вывод
- **Baseline (A/B)**: **A**
- **Почему**: стиль A выглядит более атмосферно за счёт пиксельности; персонаж стабильно сохраняет заданную сутулость; нет скачков плотности пикселей между вариантами, поэтому серия выглядит консистентно.
- **Правила baseline (коротко)**:
  - держать жёсткий пиксельный край и читаемый outline
  - избегать “постерной” мягкости и размытого свечения
  - сохранять тёмную доминанту `#191c21` и ограниченный акцент `#ffa800`
  - проверять силуэт на уменьшенном масштабе
  - минимизировать визуальный шум фона
- **Следующий тест**:
  - проверить baseline A на втором ракурсе (профиль/полуоборот)
  - протестировать вариативность эмоции без потери констант
  - перенести те же правила на локацию хаба

---

## HW06 — Hero consistency + multiprompt series

### Контекст
- **Модель**: Flux.1 Dev
- **Workflow**: `workflows/w06_multiprompt.json` (Flux.1 Dev template)
- **Seed (base)**: 42424242
- **Серия**: 6 кадров одного героя (база + 5 вариаций)
- **Sampler / scheduler**: euler / simple
- **Steps**: 20
- **CFG**: 1.0
- **Aspect ratio / latent size**: 1:1, 1024×1024

### Prompt blocks (как разбивали prompt)
- **constants / identity**: силуэт + плащ + левая наплечная пластина + янтарный талисман на груди + тёмная доминанта
- **style / world**: pixel edge, outline, matte steel, rough cloth, ограниченная палитра `#191c21` + `#ffa800`
- **modifier / state**: меняем одну ось (emotion/shot/costume/light/state)
- **negative**: not photorealistic, not 3d render, no bloom fog, no cinematic dof, no glossy plastic armor

### Что фиксировали
- Модель и template/workflow
- Базовые константы героя
- Доминантную палитру и общий тон
- Основной ракурс/крупность (с контролируемыми вариациями)

### Что меняли между кадрами
- Emotion
- Shot / camera
- Costume detail
- Light
- State

### Таблица тестов (минимум 6 строк)

| Вариант | Seed | Weight / Strength | Что меняли | Что изменилось | Keep / Drop | Filename |
|---|---:|---|---|---|---|---|
| 01 | 42424242 | base | base frame | базовый кадр удачный, всё нравится | Keep | `01-w06-hero-base.png` |
| 01a (planned) | 42424242 | low | modifier strength | калибровка “вес → эффект” (план): слабый modifier, ожидаем минимальные изменения | — | (planned) |
| 01b (planned) | 42424242 | mid | modifier strength | калибровка “вес → эффект” (план): средний modifier, ожидаем управляемые изменения | — | (planned) |
| 01c (planned) | 42424242 | high | modifier strength | калибровка “вес → эффект” (план): сильный modifier, ожидаем рост drift | — | (planned) |
| 02 | 42424242 | n/a | emotion | выраженной эмоции нет, лицо закрыто | Keep | `02-w06-hero-emotion.png` |
| 03 | 42424242 | n/a | shot / camera | заметно ниже положение меча и взгляд в пол, остальное почти без изменений | Keep | `03-w06-hero-shot.png` |
| 04 | 42424242 | n/a | costume detail | изменение костюма получилось, variation считывается | Keep | `04-w06-hero-costume.png` |
| 05 | 42424242 | n/a | light | сцена стала темнее, световой тест сработал | Keep | `05-w06-hero-light.png` |
| 06 | 42424242 | n/a | state | добавились кинжал и палка, заметная смена состояния/экипировки | Keep | `06-w06-hero-state.png` |

### Вывод
- **Рабочий диапазон веса/силы**: в этом прогоне не использовался явный контроль weight/strength (n/a).
- **Что удерживает узнаваемость сильнее всего**: базовый силуэт (сутулость), плащ и общий тёмно-янтарный стиль.
- **Что ломает consistency**: самопроизвольный drift генерации (незначимо, но заметно): меч/плащ/добавочные детали могут меняться не по промпту.
- **Baseline на следующий шаг**: оставить baseline A и усилить фиксацию реквизита (меч/плащ) в prompt constants.

---

## HW07 — img2img / inpaint / outpaint (ComfyUI Cloud)

### Source
- **Source file**: `outputs/selected/01-w06-hero-base.png` (или лучший текущий кадр героя/локации)
- **Что уже работает**: тёмно-янтарная палитра, читаемый силуэт, атмосфера baseline A
- **Что нужно исправить**: локальные артефакты анатомии/реквизита и тесная композиция

### Фиксированные условия
- **Model family**: Flux.1 Dev
- **Workflow**: `workflows/w07_img2img_inpaint_outpaint.json`
- **Seed policy**: фиксированный seed для сравнимости тестов
- **Style anchors**: pixel edge, matte materials, limited palette `#191c21` + `#ffa800`

### img2img test (меняем только denoise)
| variant | denoise | что сохранилось | что улучшилось | что сломалось | keep/drop | filename |
|---|---:|---|---|---|---|---|
| low | 0.25 | композиция и силуэт почти без сдвига | лёгкая очистка шума | правки слабые | Drop | `w07-test-img2img-low.png` |
| medium | 0.45 | стиль и поза сохранены | лучше читаемость форм и материалов | минимальный drift реквизита | Keep | `02-w07-img2img-after.png` |
| high | 0.65 | только общий тон сцены | сильная перерисовка, добавлены детали | уводит персонажа off-model | Drop | `w07-test-img2img-high.png` |

### Chosen img2img
- **Выбранный вариант**: `medium (0.45)`
- **Почему**: даёт заметное улучшение без развала базовой идентичности
- **Пара в selected**:
  - `01-w07-img2img-before.png`
  - `02-w07-img2img-after.png`

### Inpaint
- **Зона**: правая кисть / край плаща / проблемный элемент экипировки
- **Prompt (локально)**: `repair right hand and cloth edge, natural anatomy, same pixel style, same lighting, same material language, seamless blend`
- **Что исправлял**: локальная анатомическая ошибка и рваный контур
- **Что получилось**: форма стала чище, контур лучше вписан в сцену
- **Пара в selected**:
  - `03-w07-inpaint-before.png`
  - `04-w07-inpaint-after.png`

### Outpaint
- **Куда расширял**: вправо (или вверх) для добавления воздуха в кадре
- **Prompt**: `continue environment to the right, same perspective, same lighting, same palette, same material language, no seam`
- **Что добавил**: пространство сцены под будущий скринген и UI-safe зону
- **Результат в selected**:
  - `05-w07-outpaint-after.png`

### Conclusions
- **Какая проблема лучше решается через img2img**: глобальная рыхлость и недостаток читаемости
- **Какая проблема лучше решается через inpaint**: локальные дефекты формы/анатомии/края
- **Зачем outpaint**: улучшить композицию и подготовить кадр под будущий shot-list
- **Следующий шаг (HW08 prep)**: использовать ControlNet для удержания позы и композиции

---

## HW08 — ControlNet Depth / Canny

### Цель
- **Какие будущие скрингены готовлю**: (укажи 1–2 шота из `shots/shot-list.md`)
- **Что хочу контролировать**: глубину сцены (Depth) и контур/силуэт (Canny)
- **Почему Depth/Canny**: Depth держит перспективу и планы; Canny держит форму и линии при переносе в стиль проекта

### Использованный workflow
- **Tool**: SeaArt (Comfy-like) / ComfyUI Cloud / local
- **Workflow**: `workflows/w08_controlnet_depth_canny.json` (или `w08_depth.json` + `w08_canny.json`)
- **Model / checkpoint**: (выбери то, что реально доступно в твоём окружении)
- **Control modes**: Depth + Canny
- **Inputs**:
  - Depth input: `05-w07-outpaint-after.png` (или другой кадр с явной перспективой)
  - Canny input: `04-w07-inpaint-after.png` (или другой кадр с чистыми контурами)

### Результаты

| File | Mode | Input | Что сработало | Что сломалось | Решение |
|---|---|---|---|---|---|
| `08-depth-scene-01.png` | Depth | `05-w07-outpaint-after.png` | перспектива/планы удержаны | стиль/детали могут «плыть» | selected |
| `08-canny-scene-01.png` | Canny | `04-w07-inpaint-after.png` | форма/контур удержаны | может стать шумно при грязном input | selected |

### Вывод (3–5 предложений)
- Что лучше держит композицию (Depth или Canny) и почему именно для твоих шотов.
- Что лучше сохраняет стиль baseline A (pixel edge / limited palette).
- Какие два результата реально годятся как основа для скрингена.
- Какие ошибки/риски остались (шумные контуры, потеря читаемости, конфликт света/материалов).

---

## W09 — IP-Adapter / Flux 2 / Flux 2 Klein / Simple Upscale

### 1) Цель занятия для моего проекта
- Понять, **как безопасно использовать референсы**: что переносить (палитра/свет/композиция), а что запрещено (узнаваемые персонажи/символика/лица).
- Выбрать **2 кадра-кандидата** на доведение (upscale) под будущий midterm/final screengen.
- Зафиксировать ограничения окружения (что реально запускаю сам, а что было demo).

### 2) Сравнение подходов (применительно к моему проекту)

| Подход | Что делает | Где полезен в моём проекте | Ограничения | Нужен ли мне сейчас |
|---|---|---|---|---|
| **IP-Adapter** | Подмешивает изображение-реф как визуальную подсказку (стиль/цвет/композиция) в legacy пайплайнах | Быстро “подтягивать” кадры под baseline A, если будет доступен IP-Adapter узел | Может быть недоступен в cloud/SeaArt; риск “слишком похоже на реф” | **Скорее позже** (когда появится доступ/ноды) |
| **Flux 2 / image editing** | Современное редактирование картинки по тексту + multi-reference | Переработка локаций под разные биомы/варианты, сохраняя композицию | Часто demo-only/недоступно в cloud; требует конкретных workflow | **Позже** (как следующий уровень пайплайна) |
| **Flux 2 Klein** | Быстрые локальные итерации (компактный Flux 2) | Черновые быстрые прогоны для новых шотов/локаций | Требует локального GPU/сервер преподавателя и правильных компонентов | **Нет** (если нет доступа к серверу/локальному запуску) |
| **Simple upscale** | Повышение разрешения уже удачного кадра (без исправления смысла/ошибок) | Доведение сильных selected кадров к презентационному качеству | Не чинит композицию/анатомию; может усилить артефакты | **Да** (как реальный шаг сейчас) |

### 3) Reference rules (кратко)
- **Переносим**: палитру, свет, настроение, уровень контраста, общую композиционную логику, материалы.
- **Не копируем**: узнаваемых персонажей/символику чужого IP, бренды/логотипы, лица реальных людей, композицию “один в один”.
- **Проверяем**: кадр совпадает со `style-bible.md`, объясняет шот из `shot-list.md`, не выглядит копией рефа.

### 4) Upscale candidates

| Файл / ассет | Роль в проекте | Почему кандидат | Что исправить до upscale | Решение |
|---|---|---|---|---|
| `05-w07-outpaint-after.png` | базовый герой-кадр + UI-safe композиция | хороший якорь героя + пригодно для будущего скрингена | если есть шов/шум по краям — подчистить img2img/inpaint | ready |
| `08-depth-scene-01.png` | сцена/пространство под скринген | удержана перспектива/планы, можно развивать в сцену хаба/коридора | убрать шумные детали, усилить читаемость цели в глубине | fix first |

### 4a) Upscale note для pixel art (важно)
- Diffusion-upscale (latent + `KSampler`) **ухудшает pixel edge**: делает “мыло” и шумные псевдо‑пиксели.
- Для ассетов проекта корректный апскейл — **`nearest-exact` без диффузии**.
- Workflow для этого: `workflows/w09_pixel_upscale_nearest.json`.

### 5) Environment limitations
- **Основной контур**: SeaArt (Comfy-like) + локальное хранение файлов в репозитории.
- **Что доступно стабильно**: базовые SDXL/ControlNet Depth/Canny, простые workflow.
- **Что было demo/может быть недоступно**: IP-Adapter, Flux 2 Klein, Flux 2 image editing.
- **Fallback**: делаю аналитическую часть W09 + simple upscale workflow + план кандидатов.

### 6) Вывод
- Основной рабочий путь сейчас: **prompt + style-bible + ControlNet + аккуратный img2img/inpaint + simple upscale**.
- IP-Adapter/Flux2 — это следующий уровень, когда появится доступ к нодам/серверу.