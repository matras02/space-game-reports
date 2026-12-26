# Журналы и результаты проверки — Stage 2

JSON и журналы получены из фактических прогонов; оригинальные файлы сохранены приватно. Публичный текст нормализован до UTF-8 LF, а контрольные суммы src относятся к исходным байтам. Неудачные и диагностические прогоны сохранены отдельно.

| Прогон | Результат | Фактические контакты кейса | Журнал |
|---|---:|---:|---|
| Первый отрицательный прогон | 293/294 | 31 | [JSON](qa/stage2-headless-auto-01.json) · [TXT](qa/stage2-headless-auto-01.txt) |
| Повторный отрицательный прогон | 295/296 | 9 | [JSON](qa/stage2-headless-auto-02.json) · [TXT](qa/stage2-headless-auto-02.txt) |
| Полный ремонт, но ещё есть контакт габарита кейса | 509/510 | 5 | [JSON](qa/stage2-headless-auto-03b.json) · [TXT](qa/stage2-headless-auto-03b.txt) |
| Финальный обычный AUTO после исправления | 524/524 | 0 | [JSON](qa/stage2-headless-auto-correction1.json) · [TXT](qa/stage2-headless-auto-correction1.txt) |
| Отдельный намеренный тесный подход к закрытому люку с обычным E и отходом | 530/530 | 0 | [JSON](qa/stage2-headless-crowd-correction1.json) · [TXT](qa/stage2-headless-crowd-correction1.txt) |
| Финальная полная ручная стыковка и ремонт | 533/533 | 0 | [JSON](qa/stage2-headless-manual-correction1.json) · [TXT](qa/stage2-headless-manual-correction1.txt) |
| Непрерывная запись RTX, дополнительная проверка рекордера | 525/525 | 0 | [JSON](qa/native-auto-full.json) · [строки записи](route-witness.txt) |

[Отдельная попытка 03 — журнал разбора, без файла итогов прохождения](qa/stage2-headless-auto-03-parse-only.txt). Она не засчитана как маршрут.

## Регрессии прежней версии

Отдельные стенды после финального исправления позы несомого кейса; это не замена нового полного ремонта. [Реестр 13 запусков](qa/legacy-run-ledger.json) · [Карта точных замен тестовых копий и SHA исходников/копий](qa/legacy-test-copy-map.json).

- physical-route: INDEPENDENT_PHYSICAL_REPAIR 339/339 fail=[], exit 0 · [журнал](qa/legacy-mission-physical-route.txt)
- physical-manual: INDEPENDENT_PHYSICAL_REPAIR 35/35 fail=[], exit 0 · [журнал](qa/legacy-mission-physical-manual.txt)
- physical-revisit: INDEPENDENT_PHYSICAL_REPAIR 418/418 fail=[], exit 0 · [журнал](qa/legacy-mission-physical-revisit.txt)
- physical-tray-recovery: INDEPENDENT_PHYSICAL_REPAIR 216/216 fail=[], exit 0 · [журнал](qa/legacy-mission-physical-tray-recovery.txt)
- pressure-guard: INTEGRATED_PRESSURE_GUARD 9/9 intermediate_lock_ticks=19, exit 0 · [журнал](qa/legacy-mission-pressure-guard.txt)
- station-round-motion: ROUND_PORT_RESULT|17/17|failures=0, exit 0 · [журнал](qa/legacy-mission-station-round-motion.txt)
- liner-camera-joins: BORE_JOIN_RESULT 6/6, exit 0 · [журнал](qa/legacy-mission-liner-camera-joins.txt)
- ship-cassette: SHIP_CASSETTE_RUNTIME checks=3603 failures=0 actual fixed meshes=14 cabinet pieces=46, exit 0 · [журнал](qa/legacy-mission-ship-cassette.txt)
- docking: MISSION_DOCK_REGRESSION res://scenes/docking/docking_test.tscn 690/690, exit 0 · [журнал](qa/legacy-mission-docking.txt)
- p04-route: INDEPENDENT_FIRST_STATION 102/102 failures=[], exit 0 · [журнал](qa/legacy-mission-p04-route.txt)
- p04-revisit: INDEPENDENT_REVISIT 156/156 failures=[], exit 0 · [журнал](qa/legacy-mission-p04-revisit.txt)
- integrated-route: INDEPENDENT_INTEGRATED_STATION 310/310 failures=[], exit 0 · [журнал](qa/legacy-mission-integrated-route.txt)
- integrated-manual: INDEPENDENT_INTEGRATED_STATION 35/35 failures=[], exit 0 · [журнал](qa/legacy-mission-integrated-manual.txt)

## Повторные визуальные и интерфейсные проверки

Отдельно проверены прежняя сцена эргономики и два реальных маршрута коридора — отдельная и объединённая сцены. [Штатные комнаты Codex: 80/80](qa/legacy-rooms-native.txt) — проверка отдельного стенда с синтетическим габаритом кейса, не доказательство реального совмещённого переноса.

- [combined-corridor-native.txt](qa/interface-combined-corridor-native.txt)
- [legacy-corridor-native.txt](qa/interface-legacy-corridor-native.txt)
- [legacy-ergonomics-native-stderr.txt](qa/interface-legacy-ergonomics-native-stderr.txt)
- [legacy-ergonomics-native.txt](qa/interface-legacy-ergonomics-native.txt)

[Манифест журналов](qa-index.json) · [Агрегированная проверка происхождения непрерывного видео](provenance.json).

[16 свежих пар коридора, 27 кадров отдельной эргономики и 11 кадров авторских комнат](comparison.md) · [Контрольные суммы](comparison-index.json).

[Фактические замеры производительности на RTX 3070](performance.md).

[Независимая сверка исходных версий и авторских ресурсов (агрегат)](independent-review.json) · [Обычный запуск из файла CMD](ordinary-launch.json).
