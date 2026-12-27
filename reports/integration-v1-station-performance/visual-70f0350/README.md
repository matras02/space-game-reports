# Независимые нативные сравнения 70f0350

**PASS по этим 25 ракурсам; приёмка владельцем ещё не проведена.** Все изображения — оригиналы 1920×1080 из игрового процесса на RTX 3070. Никаких совмещений, ресайза, маскирования, дорисовки. A1, A-old и A2 — три контрольных запуска с отключёнными оптимизациями, B — штатный кандидат, C — дополнительная диагностика. Ссылка A/B ведёт на один и тот же файл, если совпадает полный PNG; это проверено SHA-256 исходных копий. Для несовпадающих кадров приводится свежий A2, а для кольца — ещё ранний контроль A1.

17/25 совпадений PNG хотя бы с одним A, ещё 6/25 без новых отклонений >12/255; только 7 пикселей из 51 840 000 вне диапазона всех трёх A выше 12, ни одного выше 32. Порог описывает разницу в RGB, а не универсальный критерий заметности. Полный независимый анализ приведён ниже.

| Ракурс | До (контроль) | После (B) | Выход за диапазон A >12/255 |
|---|---|---|---:|
| Кресло | [1920×1080](png/01-seat-B.png) | [1920×1080](png/01-seat-B.png) | 0 |
| Корабль состыкован | [1920×1080](png/03-docked-B.png) | [1920×1080](png/03-docked-B.png) | 0 |
| Шлюз корабля | [1920×1080](png/05-airlock-B.png) | [1920×1080](png/05-airlock-B.png) | 0 |
| Порог к станции | [1920×1080](png/sill-into-station-B.png) | [1920×1080](png/sill-into-station-B.png) | 0 |
| Порог к кораблю | [1920×1080](png/sill-into-ship-A2.png) | [1920×1080](png/sill-into-ship-B.png) | 6 |
| Галерея вперёд | [1920×1080](png/gallery-ahead-B.png) | [1920×1080](png/gallery-ahead-B.png) | 0 |
| Галерея назад | [1920×1080](png/gallery-back-A2.png) | [1920×1080](png/gallery-back-B.png) | 1 |
| Развилка прямо | [1920×1080](png/junction-ahead-B.png) | [1920×1080](png/junction-ahead-B.png) | 0 |
| Развилка направо | [1920×1080](png/junction-right-B.png) | [1920×1080](png/junction-right-B.png) | 0 |
| Развилка налево | [1920×1080](png/junction-left-B.png) | [1920×1080](png/junction-left-B.png) | 0 |
| Каюта | [1920×1080](png/cabin-inside-B.png) | [1920×1080](png/cabin-inside-B.png) | 0 |
| Дверь каюты | [1920×1080](png/cabin-door-B.png) | [1920×1080](png/cabin-door-B.png) | 0 |
| Окно обзорной | [1920×1080](png/lookout-window-B.png) | [1920×1080](png/lookout-window-B.png) | 0 |
| Светильник обзорной | [1920×1080](png/lookout-lamp-B.png) | [1920×1080](png/lookout-lamp-B.png) | 0 |
| Кольцо, косой поворот | [1920×1080](png/ring-turn-oblique-A2.png) · [ранний A1](png/ring-turn-oblique-A1.png) | [1920×1080](png/ring-turn-oblique-B.png) | 0 |
| Кольцо, обратный поворот | [1920×1080](png/ring-turn-return-A2.png) · [ранний A1](png/ring-turn-return-A1.png) | [1920×1080](png/ring-turn-return-B.png) | 0 |
| Склад, терминал | [1920×1080](png/warehouse-terminal-A2.png) | [1920×1080](png/warehouse-terminal-B.png) | 0 |
| Склад, выход | [1920×1080](png/warehouse-away-A2.png) | [1920×1080](png/warehouse-away-B.png) | 0 |
| Склад, детали | [1920×1080](png/warehouse-fixture-A2.png) | [1920×1080](png/warehouse-fixture-B.png) | 0 |
| Выданный кейс | [1920×1080](png/09-real-issued-case-A2.png) | [1920×1080](png/09-real-issued-case-B.png) | 0 |
| Возвращение с кейсом через порог | [1920×1080](png/sill-carry-return-B.png) | [1920×1080](png/sill-carry-return-B.png) | 0 |
| Кейс в грузовом отсеке | [1920×1080](png/14-cargo-carrying-case-B.png) | [1920×1080](png/14-cargo-carrying-case-B.png) | 0 |
| Ремонт завершён | [1920×1080](png/27-repair-verified-case-closed-B.png) | [1920×1080](png/27-repair-verified-case-closed-B.png) | 0 |
| Корабль расцеплен после ремонта | [1920×1080](png/28-undocked-repaired-B.png) | [1920×1080](png/28-undocked-repaired-B.png) | 0 |
| Рабочий стыковочный монитор | [1920×1080](png/return-live-dock-monitor-B-B.png) | [1920×1080](png/return-live-dock-monitor-B-B.png) | 0 |

## Почему два блика больше не считаются дефектом кандидата

![Реальные фрагменты сравнения двух поворотов кольца](ring-native-repeat.png)

Столбцы: ранний контроль A1, штатный B, свежий контроль A2 без всей оптимизации, свежая диагностическая C без CPU skip. Фрагменты не усиливались, 1:1, 220×140 каждый. Верхний ряд — косой поворот, нижний — обратный. Метрики получены по полным кадрам.

Свежий контрольный A2 воспроизвёл прежний вариант блика кандидата: разница максимум 1/255 и 2/255 в двух ракурсах. Разные контрольные запуски давали разные состояния. Точная причина вариативности не подтверждена.

- [Независимый итог, все 25 ракурсов и численные результаты](visual-final-review.json).
- [Манифест полноразмерных PNG, версия и SHA-256 каждого оригинала](manifest.json).
- [Промежуточное исследование (до свежего A2), архив гипотезы](earlier-hypothesis/README.md).


## Полные серии контрольных кадров

Все 25 оригиналов каждой из трёх контрольных серий и штатного кандидата сохранены. A-old получен на прежнем checkpoint, A1 и A2 на том же checkpoint что и B с явно отключённой оптимизацией. Два запуска C — отдельная диагностика выключенного CPU skip; для обоих доступны оригиналы двух проверяемых поворотов кольца. Одинаковые PNG повторно используют тот же файл.

| Ракурс | A1 | A-old | A2 свежий | B |
|---|---|---|---|---|
| 01-seat | [A1](png/01-seat-B.png) | [A-old](png/01-seat-A-old.png) | [A2](png/01-seat-B.png) | [B](png/01-seat-B.png) |
| 03-docked | [A1](png/03-docked-B.png) | [A-old](png/03-docked-B.png) | [A2](png/03-docked-B.png) | [B](png/03-docked-B.png) |
| 05-airlock | [A1](png/05-airlock-B.png) | [A-old](png/05-airlock-B.png) | [A2](png/05-airlock-B.png) | [B](png/05-airlock-B.png) |
| sill-into-station | [A1](png/sill-into-station-B.png) | [A-old](png/sill-into-station-B.png) | [A2](png/sill-into-station-B.png) | [B](png/sill-into-station-B.png) |
| sill-into-ship | [A1](png/sill-into-ship-A2.png) | [A-old](png/sill-into-ship-A2.png) | [A2](png/sill-into-ship-A2.png) | [B](png/sill-into-ship-B.png) |
| gallery-ahead | [A1](png/gallery-ahead-B.png) | [A-old](png/gallery-ahead-B.png) | [A2](png/gallery-ahead-B.png) | [B](png/gallery-ahead-B.png) |
| gallery-back | [A1](png/gallery-back-A2.png) | [A-old](png/gallery-back-A2.png) | [A2](png/gallery-back-A2.png) | [B](png/gallery-back-B.png) |
| junction-ahead | [A1](png/junction-ahead-B.png) | [A-old](png/junction-ahead-A-old.png) | [A2](png/junction-ahead-A-old.png) | [B](png/junction-ahead-B.png) |
| junction-right | [A1](png/junction-right-B.png) | [A-old](png/junction-right-A-old.png) | [A2](png/junction-right-B.png) | [B](png/junction-right-B.png) |
| junction-left | [A1](png/junction-left-B.png) | [A-old](png/junction-left-B.png) | [A2](png/junction-left-B.png) | [B](png/junction-left-B.png) |
| cabin-inside | [A1](png/cabin-inside-B.png) | [A-old](png/cabin-inside-B.png) | [A2](png/cabin-inside-B.png) | [B](png/cabin-inside-B.png) |
| cabin-door | [A1](png/cabin-door-B.png) | [A-old](png/cabin-door-B.png) | [A2](png/cabin-door-B.png) | [B](png/cabin-door-B.png) |
| lookout-window | [A1](png/lookout-window-B.png) | [A-old](png/lookout-window-A-old.png) | [A2](png/lookout-window-A2.png) | [B](png/lookout-window-B.png) |
| lookout-lamp | [A1](png/lookout-lamp-B.png) | [A-old](png/lookout-lamp-B.png) | [A2](png/lookout-lamp-B.png) | [B](png/lookout-lamp-B.png) |
| ring-turn-oblique | [A1](png/ring-turn-oblique-A1.png) | [A-old](png/ring-turn-oblique-A-old.png) | [A2](png/ring-turn-oblique-A2.png) | [B](png/ring-turn-oblique-B.png) |
| ring-turn-return | [A1](png/ring-turn-return-A1.png) | [A-old](png/ring-turn-return-A-old.png) | [A2](png/ring-turn-return-A2.png) | [B](png/ring-turn-return-B.png) |
| warehouse-terminal | [A1](png/warehouse-terminal-A1.png) | [A-old](png/warehouse-terminal-A-old.png) | [A2](png/warehouse-terminal-A2.png) | [B](png/warehouse-terminal-B.png) |
| warehouse-away | [A1](png/warehouse-away-A1.png) | [A-old](png/warehouse-away-A-old.png) | [A2](png/warehouse-away-A2.png) | [B](png/warehouse-away-B.png) |
| warehouse-fixture | [A1](png/warehouse-fixture-A1.png) | [A-old](png/warehouse-fixture-A-old.png) | [A2](png/warehouse-fixture-A2.png) | [B](png/warehouse-fixture-B.png) |
| 09-real-issued-case | [A1](png/09-real-issued-case-A1.png) | [A-old](png/09-real-issued-case-A-old.png) | [A2](png/09-real-issued-case-A2.png) | [B](png/09-real-issued-case-B.png) |
| sill-carry-return | [A1](png/sill-carry-return-A1.png) | [A-old](png/sill-carry-return-A-old.png) | [A2](png/sill-carry-return-B.png) | [B](png/sill-carry-return-B.png) |
| 14-cargo-carrying-case | [A1](png/14-cargo-carrying-case-B.png) | [A-old](png/14-cargo-carrying-case-B.png) | [A2](png/14-cargo-carrying-case-B.png) | [B](png/14-cargo-carrying-case-B.png) |
| 27-repair-verified-case-closed | [A1](png/27-repair-verified-case-closed-B.png) | [A-old](png/27-repair-verified-case-closed-B.png) | [A2](png/27-repair-verified-case-closed-B.png) | [B](png/27-repair-verified-case-closed-B.png) |
| 28-undocked-repaired | [A1](png/28-undocked-repaired-B.png) | [A-old](png/28-undocked-repaired-B.png) | [A2](png/28-undocked-repaired-B.png) | [B](png/28-undocked-repaired-B.png) |
| return-live-dock-monitor-B | [A1](png/return-live-dock-monitor-B-B.png) | [A-old](png/return-live-dock-monitor-B-B.png) | [A2](png/return-live-dock-monitor-B-B.png) | [B](png/return-live-dock-monitor-B-B.png) |

| Диагностический ракурс | C, ранний без CPU skip | C, свежий без CPU skip |
|---|---|---|
| ring-turn-oblique | [PNG](png/ring-turn-oblique-C-old.png) | [PNG](png/ring-turn-oblique-C.png) |
| ring-turn-return | [PNG](png/ring-turn-return-C-old.png) | [PNG](png/ring-turn-return-C.png) |

[Основной отчёт](../report.md)
