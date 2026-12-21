# CHANGELOG — Бланк заказа 2026

## v146.4.25 — 2026-12-21

### Исправления (критичные)
- **Рассинхрон итогов и строк таблицы**
  - `addItem` / `removeItem`: порядок изменён на `recalcAll` → `renderSection`.
  - `undo` / `redo` / `restore` / `clear`: порядок изменён на `recalcAll` → `renderAll`.
  - Раньше строка могла показывать «⚠ НЕТ ЦЕНЫ», а сайдбар — уже посчитанную сумму.
- **Падение `recalcAll` на неполной структуре `items`**
  - Перед обходом секции: `if (!items[section]) items[section] = []`.
  - Итерация: `(items[section] || []).forEach(...)`.
  - Защита от старых черновиков и тестовых фикстур без `handles`.
- **Select размеров полотна (number vs string)**
  - В `renderPolSection` значения ширины/высоты приводятся через `String(item.w ?? '')` / `String(item.h ?? '')`.
  - Устраняет отображение «—» при фактических 800×2100 в state.
- **Сайдбар секции «Декор»**
  - Убрана локальная запись в `#t6` из `renderDecSection`; итог секции пишет только `recalcAll`.

### КП (коммерческое предложение)
- Под шапкой **всегда** блок изображения двери:
  - если в разделе «Изображения» есть загруженный файл — выводится он;
  - иначе — встроенная **SVG-схема двери** и подпись «Схема двери (изображение не загружено)».

### Прайс
- Кнопка **«Шаблон прайса XLS»** временно отключена (`disabled` + ранний `return` в `exportPriceTemplateXlsx`).
- Причина: стабилизация контура прайс → расчёт → тесты; выгрузка будет возвращена отдельным релизом.

### Тесты
- `setupCleanStoreWithOnePol`: добавлен ключ `handles: []`.
- Обновлены ожидания под актуальный встроенный прайс 01.11.2026:
  - AL straight H2400 chrome: **73040** (было 72200);
  - AL quarter H2700 oro_pallido (PP): **19650** (было 18310 — цена ветки OK).
- Добавлены регрессионные тесты: устойчивость `recalcAll` без `handles`, синхронизация `_price` после `addItem`, number/string размеров, схема двери в КП, флаг disabled у выгрузки XLS.
- Зафиксирован набор **10 golden-тестов цен** (см. ниже / группа `golden` в коде).

### Прочее
- Версия в UI / title / document.title: **v146.4.25**.

---

## Golden-тесты цен (не ломать никогда)

Источник истины: встроенный прайс `01.11.2026-PP-OK-matrix`.  
Допуск: ±1 ₽ для целых цен; для составных — как в коде теста.

| # | ID | Формула / кейс | Ожидание |
|---|---|---|---:|
| G1 | `golden.pol.pp_segmenti_base` | PP SEGMENTI · LACCATO · 800×2100 · straight | **46700** |
| G2 | `golden.pol.pp_segmenti_size` | PP SEGMENTI · LACCATO · 900×2400 · straight (W+10% + H+30%, аддитивно) | **65380** |
| G3 | `golden.pol.ok_nebula` | OK NEBULA · NB01V · COLOR · 800×2100 | **25950** |
| G4 | `golden.pol.pp_al_h2400` | PP SEGMENTI · LACCATO · 800×2400 · AL straight chrome | **73040** |
| G5 | `golden.al.pp_quarter_h2700` | `calcAlEdgePrice(quarter, oro_pallido, 2700, P, PP)` | **19650** |
| G6 | `golden.box.pp_zero` | PP ZERO · chrome · H2170 | **16660** |
| G7 | `golden.nal.ok_evo` | OK EVO · laccato · H2250 | **2120** |
| G8 | `golden.pol.pp_modula_59_quarter` | PP MODULA · MD3 · ROVERE · 59 мм · quarter | **61104** |
| G9 | `golden.manual.pol_base` | `calcPolPriceWithBase(50000, … 900×2400)` | **70000** |
| G10 | `golden.pol.pp_plana_mold` | PP PLANA · PL2 · FONDO · mold chrome | **24310** |

Правило изменения golden:
1. Сначала меняется прайс (JSON/встроенный) и фиксируется дата версии.
2. Затем обновляются ожидания в этом CHANGELOG и в тестах.
3. Запрещено «подгонять» расчётный код под устаревший тест без сверки с прайсом.
