# Журналы и результаты проверки — Stage 1

Эти JSON и TXT получены из фактических прогонов. Исходные приватные файлы оставлены на месте; убраны только возможные местные пути/личные идентификаторы. В каждом JSON сохранены реальные счётчики, включая неудачный прогон. Не складывайте число проверок разных стендов в один процент.

| Прогон | Результат | Журнал |
|---|---:|---|
| Первый отрицательный прогон (171/172) | 171/172 | [JSON](qa/headless-auto-01.json) · [TXT](qa/headless-auto-01.txt) |
| Повтор после исправления маршрута | 192/192 | [JSON](qa/headless-auto-02.json) · [TXT](qa/headless-auto-02.txt) |
| Полный обход кольца | 278/278 | [JSON](qa/headless-auto-03-ring.json) · [TXT](qa/headless-auto-03-ring.txt) |
| Ручная стыковка от обычного старта | 201/201 | [JSON](qa/headless-manual-01.json) · [TXT](qa/headless-manual-01.txt) |
| Непрерывная запись RTX, дополнительная проверка рекордера | 193/193 | [JSON](qa/native-auto-full.json) · [строки записи](route-witness.txt) |

## Регрессии прежней версии

Отдельные стенды, не новая объединённая сцена. [Реестр запусков](qa/legacy-run-ledger.json) · [Карта точных замен тестовых копий и SHA исходников/копий](qa/legacy-test-copy-map.json). Ненулевая ошибка, если она есть, не переписана.

- pressure-guard: отдельный журнал, exit 0, exit 0 · [журнал](qa/legacy-mission-pressure-guard.txt)
- station-round-motion: ROUND_PORT_RESULT|17/17|failures=0, exit 0 · [журнал](qa/legacy-mission-station-round-motion.txt)
- liner-camera-joins: BORE_JOIN_RESULT 6/6, exit 0 · [журнал](qa/legacy-mission-liner-camera-joins.txt)
- ship-cassette: SHIP_CASSETTE_RUNTIME checks=3603 failures=0 actual fixed meshes=14 cabinet pieces=46, exit 0 · [журнал](qa/legacy-mission-ship-cassette.txt)
- docking: MISSION_DOCK_REGRESSION res://scenes/docking/docking_test.tscn 690/690, exit 0 · [журнал](qa/legacy-mission-docking.txt)
- p04-route: INDEPENDENT_FIRST_STATION 102/102 failures=[], exit 0 · [журнал](qa/legacy-mission-p04-route.txt)
- p04-revisit: INDEPENDENT_REVISIT 156/156 failures=[], exit 0 · [журнал](qa/legacy-mission-p04-revisit.txt)
- integrated-route: INDEPENDENT_INTEGRATED_STATION 310/310 failures=[], exit 0 · [журнал](qa/legacy-mission-integrated-route.txt)
- integrated-manual: INDEPENDENT_INTEGRATED_STATION 35/35 failures=[], exit 0 · [журнал](qa/legacy-mission-integrated-manual.txt)
- physical-route: INDEPENDENT_PHYSICAL_REPAIR 339/339 fail=[], exit 0 · [журнал](qa/legacy-mission-physical-route.txt)
- physical-manual: INDEPENDENT_PHYSICAL_REPAIR 35/35 fail=[], exit 0 · [журнал](qa/legacy-mission-physical-manual.txt)
- physical-revisit: INDEPENDENT_PHYSICAL_REPAIR 418/418 fail=[], exit 0 · [журнал](qa/legacy-mission-physical-revisit.txt)
- physical-tray-recovery: INDEPENDENT_PHYSICAL_REPAIR 216/216 fail=[], exit 0 · [журнал](qa/legacy-mission-physical-tray-recovery.txt)

## Интерфейс, коридор и мостик

Сравнение отдельных сцен и объединённого режима не следует смешивать. Подробные результаты и исходные строки по каждому из этих тестов:

- [bridge-docking-690.txt](qa/interface-bridge-docking-690.txt)
- [bridge-first-flight.txt](qa/interface-bridge-first-flight.txt)
- [bridge-helm.txt](qa/interface-bridge-helm.txt)
- [bridge-panel.txt](qa/interface-bridge-panel.txt)
- [bridge-walk.txt](qa/interface-bridge-walk.txt)
- [combined-arc.txt](qa/interface-combined-arc.txt)
- [combined-corridor-native.txt](qa/interface-combined-corridor-native.txt)
- [combined-corridor.txt](qa/interface-combined-corridor.txt)
- [legacy-arc-stderr.txt](qa/interface-legacy-arc-stderr.txt)
- [legacy-arc.txt](qa/interface-legacy-arc.txt)
- [legacy-bridge-walk.txt](qa/interface-legacy-bridge-walk.txt)
- [legacy-cabin-fix-geometry.txt](qa/interface-legacy-cabin-fix-geometry.txt)
- [legacy-cabin-optics-pressure.txt](qa/interface-legacy-cabin-optics-pressure.txt)
- [legacy-corridor-native.txt](qa/interface-legacy-corridor-native.txt)
- [legacy-corridor.txt](qa/interface-legacy-corridor.txt)
- [legacy-ergonomics-native.txt](qa/interface-legacy-ergonomics-native.txt)
- [legacy-first-flight.txt](qa/interface-legacy-first-flight.txt)
- [legacy-helm.txt](qa/interface-legacy-helm.txt)
- [legacy-walk.txt](qa/interface-legacy-walk.txt)

[Манифест файлов журналов](qa-index.json).

[16 реальных пар коридора и 27 кадров отдельного регрессионного стенда](comparison.md) · [Контрольные суммы](comparison-index.json).

[Независимая сверка исходных версий и ресурсов (сводная)](independent-review.json) · [Фактические замеры производительности](performance.md) · [Обычный запуск из файла CMD](ordinary-launch.json).
