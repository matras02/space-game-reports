# Полные журналы регрессий кабины

Только 12 проверок из групп Headless, Rendered и Registry. Производительность публикуется отдельно. Исходные stdout/stderr не содержат код завершения процесса: здесь подтверждены нативные итоговые строки, отсутствие ошибок в логах и записи порогов, а не несуществующий журнал exit-кодов. Предупреждения, включая ObjectDB, не отфильтрованы. Абсолютные пути Windows, если они встречаются, заменены на [LOCAL_PATH].

| Набор | Проверки | Предупреждения | Полные журналы |
|---|---:|---:|---|
| arc | 137/137 | 0 | [stdout](arc.stdout) · [stderr](arc.stderr) |
| standing | 252/252 | 0 | [stdout](standing.stdout) · [stderr](standing.stderr) |
| check_v12 | 112/112 | 0 | [stdout](check_v12.stdout) · [stderr](check_v12.stderr) |
| walk_test_v12 | 51/51 | 0 | [stdout](walk_test_v12.stdout) · [stderr](walk_test_v12.stderr) |
| first_flight_test_v12 | 44/44 | 0 | [stdout](first_flight_test_v12.stdout) · [stderr](first_flight_test_v12.stderr) |
| check_bridge | 112/112 | 0 | [stdout](check_bridge.stdout) · [stderr](check_bridge.stderr) |
| walk_test_bridge | 51/51 | 0 | [stdout](walk_test_bridge.stdout) · [stderr](walk_test_bridge.stderr) |
| first_flight_test_bridge | 44/44 | 0 | [stdout](first_flight_test_bridge.stdout) · [stderr](first_flight_test_bridge.stderr) |
| panels | 65/65 | 2 | [stdout](panels.stdout) · [stderr](panels.stderr) |
| docking | 690/690 | 0 | [stdout](docking.stdout) · [stderr](docking.stderr) |
| ergonomics | 656/656 | 1 | [stdout](ergonomics.stdout) · [stderr](ergonomics.stderr) |
| registry | 91/91 | 0 | [stdout](registry.stdout) · [stderr](registry.stderr) |

Читаемость: [построчный CSV](threshold.csv), 91/91; 52 действия, 35 основных показаний и 4 условные строки. Фокус: 11/11. CSV сверен с соответствующим JSON по каждой строке.

## SHA-256

Первый столбец хэшей вычислен до удаления локальных путей и другой текстовой нормализации. JSON сравнения проверен, но целиком не копируется.

| Файл | Исходный SHA-256 | Опубликованный SHA-256 |
|---|---|---|
| arc.stdout | b1309e922bee048f22621b3b8cc01b81ced1a6f06bd9a61fd9411dad75842792 | b1309e922bee048f22621b3b8cc01b81ced1a6f06bd9a61fd9411dad75842792 |
| arc.stderr | e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855 | e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855 |
| standing.stdout | 001e5a606c8326efc2571de97ac546a7f5f715666d8a07e4e3641a84c5841fb9 | 001e5a606c8326efc2571de97ac546a7f5f715666d8a07e4e3641a84c5841fb9 |
| standing.stderr | e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855 | e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855 |
| check_v12.stdout | 7fc23c8bde5f94060207effb76ff31d36cbbb6f90d9e852cdcd44849f0ad3384 | 7fc23c8bde5f94060207effb76ff31d36cbbb6f90d9e852cdcd44849f0ad3384 |
| check_v12.stderr | e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855 | e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855 |
| walk_test_v12.stdout | af1b411ba1f3935f6c1a7b1bd8daa37924181d89ec518d1c09f61f3b134b27d8 | af1b411ba1f3935f6c1a7b1bd8daa37924181d89ec518d1c09f61f3b134b27d8 |
| walk_test_v12.stderr | e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855 | e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855 |
| first_flight_test_v12.stdout | e3ef91ca3bfbe27f5d8c970fdb92f5b11f8299241bc80db2bb13e2887faae8af | e3ef91ca3bfbe27f5d8c970fdb92f5b11f8299241bc80db2bb13e2887faae8af |
| first_flight_test_v12.stderr | e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855 | e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855 |
| check_bridge.stdout | 9b34e5e6cea395684a1c00624aa085258868a2dc59e50dbd15640b458276e3a8 | 9b34e5e6cea395684a1c00624aa085258868a2dc59e50dbd15640b458276e3a8 |
| check_bridge.stderr | e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855 | e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855 |
| walk_test_bridge.stdout | ef9bd78d71378d15faef819e1c3dcefc1bc8c4f7768d5f736a4119a03ba16941 | ef9bd78d71378d15faef819e1c3dcefc1bc8c4f7768d5f736a4119a03ba16941 |
| walk_test_bridge.stderr | e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855 | e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855 |
| first_flight_test_bridge.stdout | cf0ebc9f7270b98e057979c30f27f0c0b068a8dd51cc07b8ec38c8cbcd42b1cb | cf0ebc9f7270b98e057979c30f27f0c0b068a8dd51cc07b8ec38c8cbcd42b1cb |
| first_flight_test_bridge.stderr | e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855 | e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855 |
| panels.stdout | 732f08dc9bf67a56cb9e548418e2061ef2253409730fa200e56c7cf616730586 | 732f08dc9bf67a56cb9e548418e2061ef2253409730fa200e56c7cf616730586 |
| panels.stderr | 364dc5e5fe9bce3e7335f6f4b1c6e1ecd70e475a4022e7244e276c7bbfac43ae | 364dc5e5fe9bce3e7335f6f4b1c6e1ecd70e475a4022e7244e276c7bbfac43ae |
| docking.stdout | 3b7a17532d0bccaf98e81c0e863d3bbc1c3bc42d4e2c752cc1c959136952cfe3 | 3b7a17532d0bccaf98e81c0e863d3bbc1c3bc42d4e2c752cc1c959136952cfe3 |
| docking.stderr | e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855 | e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855 |
| ergonomics.stdout | f92bb4abd3d72fa06b30f4312672659dd7d5886569bd756b6e216a3f3ff82a6a | f92bb4abd3d72fa06b30f4312672659dd7d5886569bd756b6e216a3f3ff82a6a |
| ergonomics.stderr | 23f60e542ff9a09a2b8f942ac0d8006dec22bbf92f6fdcfa1562f5d46b28f1fe | 23f60e542ff9a09a2b8f942ac0d8006dec22bbf92f6fdcfa1562f5d46b28f1fe |
| registry.stdout | 1b49d8f5e0b5f999ed78380af94100dddc3788f260cce234ce1a9879602b1b41 | 1b49d8f5e0b5f999ed78380af94100dddc3788f260cce234ce1a9879602b1b41 |
| registry.stderr | e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855 | e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855 |
| threshold.json | 4e3ea4a531012fbc953382580f2b8c536acde294a325090c9ca5c7299cb008dd | не публикуется |
| threshold.csv | 614612f9b7e7956c04afd580fc865ad9a186b2564637a199449ce21f33507156 | 614612f9b7e7956c04afd580fc865ad9a186b2564637a199449ce21f33507156 |
