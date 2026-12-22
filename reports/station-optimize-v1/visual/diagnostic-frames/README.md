# Дополнительные кадры проверки станции

[Итоговое сравнение D1](../final-D1/README.md). Все 80 кадров в первой таблице сняты в Godot, 1920 × 1080: **A2** — второй прогон исходной версии (контроль повторяемости), **O1** — отвергнутый пилот с отсечением. **O1 не установлен; его изображения не показывают результат итоговой сборки.** Совпадающие PNG в галерее хранятся один раз без перекодирования.

## Обычный запуск станции

Реальный снимок нативного окна после запуска через Start_Station.cmd без параметров. В углу показан сторонний оверлей; это единичный кадр проверки запуска, не измерение FPS.

![Запущенная станция с обычным стартовым видом из шлюза](normal-window.png)

## Четыре подтверждённых визуальных отказа O1

Две исходные съёмки для каждого из этих четырёх видов совпали пиксель в пиксель. У O1 изменились небольшие, но заметные участки света и тени. В каждом примере сохранены полные исходники и увеличенная зона на одном снимке сравнения.

### Сектор 12: свет за дальним проёмом

1 039 изменённых пикселей (0.050%), максимум 36/255. [Исходный PNG](../final-D1/frames/c0e216a9981508e8959087cd81ac5d396629f106ddce31fed612c3c147be36b3.png) · [пилот O1](frames/569c55274ce9390780ad83067761f08786eb6cc1061c79ad3fb372cc5752ce59.png).

![Сектор 12: свет за дальним проёмом, O1 не установлен](rejected-33-bay-12-trunks.jpg)

### Сектор 13: подсветка на цилиндре

37 021 изменённых пикселей (1.785%), максимум 76/255. [Исходный PNG](../final-D1/frames/82d7e7f508eebd9465d7409e0737ec8a0b932bd95df74b355eca47f191ace4c0.png) · [пилот O1](frames/5db1df195f64d29ac40f268c35f8a2d78f001507fda1d950a193592bdb9d8a0e.png).

![Сектор 13: подсветка на цилиндре, O1 не установлен](rejected-34-bay-13-power.jpg)

### Сектор 14: свет и тень за дверью склада

25 253 изменённых пикселей (1.218%), максимум 100/255. [Исходный PNG](../final-D1/frames/1140dea18818d3230f1dbd4c56791672a8d953196b01bb7d5cb5818b71660c8b.png) · [пилот O1](frames/d06d495f7b18f16ae3f8e3dac7e1657fc72c2ded48e351b5cdec9b725f48d405.png).

![Сектор 14: свет и тень за дверью склада, O1 не установлен](rejected-35-bay-14-stores.jpg)

### Сектор 15: освещение рамки и пола у двери

7 638 изменённых пикселей (0.368%), максимум 44/255. [Исходный PNG](../final-D1/frames/4a5a2621835da1b514742f3d943fdddedc8b59799658f14ad0d08c08c92bfcb4.png) · [пилот O1](frames/c91b88500c6f801be4c5e4840a195dba560e82791980a6603f00e4723b471eac.png).

![Сектор 15: освещение рамки и пола у двери, O1 не установлен](rejected-38-bay-15-trunks.jpg)

## Все 40 повторных ракурсов A2 и все 40 ракурсов O1

[Хэши оригинальных PNG](sha256.json).

| Ракурс | A2: исходная версия, повтор | O1: отвергнутый пилот |
|---|---|---|
| 00 · Шлюз · по направлению движения | [PNG A2](../final-D1/frames/c2659b8915791f3877be881c576f15f0d80def857b1e405c9a0ddc55648bcaf6.png) | [PNG O1](../final-D1/frames/c2659b8915791f3877be881c576f15f0d80def857b1e405c9a0ddc55648bcaf6.png) |
| 01 · Шлюз · панель | [PNG A2](../final-D1/frames/ca9b40be31a55e4292d015693d0d774e61c0b9b56e0040fa0d451cb75957e8fa.png) | [PNG O1](../final-D1/frames/ca9b40be31a55e4292d015693d0d774e61c0b9b56e0040fa0d451cb75957e8fa.png) |
| 02 · Шлюз · вид назад | [PNG A2](../final-D1/frames/d5a1b6a0c3aacd60265a3beef8fc3d4d386534b37051e6cd4031617521c9844f.png) | [PNG O1](../final-D1/frames/d5a1b6a0c3aacd60265a3beef8fc3d4d386534b37051e6cd4031617521c9844f.png) |
| 03 · Шлюз · порог | [PNG A2](../final-D1/frames/a282a4d142a36aa5d7f50a30f3447a07b952c0db5ae9745957a0a01de3ae8062.png) | [PNG O1](../final-D1/frames/a282a4d142a36aa5d7f50a30f3447a07b952c0db5ae9745957a0a01de3ae8062.png) |
| 04 · Коридор · вперёд | [PNG A2](../final-D1/frames/7e54e32165c37178743422b33f95d53d2aae280d6b38c6a4d2a39617021c88c9.png) | [PNG O1](../final-D1/frames/7e54e32165c37178743422b33f95d53d2aae280d6b38c6a4d2a39617021c88c9.png) |
| 05 · Коридор · люк | [PNG A2](../final-D1/frames/56d7fa93d1ff7d9fa44cf03108ce95d8cfaaaf9c2083f1cea3aee8010213601c.png) | [PNG O1](../final-D1/frames/56d7fa93d1ff7d9fa44cf03108ce95d8cfaaaf9c2083f1cea3aee8010213601c.png) |
| 06 · Коридор · развилка | [PNG A2](../final-D1/frames/1f2b361d98a0f287c2ef11ccef667ac1eb1ae2c897e6856a860cb5e50bd179b0.png) | [PNG O1](../final-D1/frames/1f2b361d98a0f287c2ef11ccef667ac1eb1ae2c897e6856a860cb5e50bd179b0.png) |
| 07 · Коридор · обратный вид | [PNG A2](../final-D1/frames/733d1636441edb13fc083a2461ec0074bdd38435b288d0e4eafd135e48784ce7.png) | [PNG O1](../final-D1/frames/733d1636441edb13fc083a2461ec0074bdd38435b288d0e4eafd135e48784ce7.png) |
| 08 · Каюта · с порога | [PNG A2](../final-D1/frames/7df89044ff2e41d334731222dfa9e2d646304521626c5ef3e89574101c0c023d.png) | [PNG O1](../final-D1/frames/b0469c6074e2c27f01782e0f5155e4f55bd70f7bf2309b4dd86b194323168c1f.png) |
| 09 · Каюта · левый борт | [PNG A2](../final-D1/frames/9ce9f801d7940917e35876f29857b5254a33e089231fb02211ab7a80b14ad770.png) | [PNG O1](../final-D1/frames/9ce9f801d7940917e35876f29857b5254a33e089231fb02211ab7a80b14ad770.png) |
| 10 · Каюта · правый борт | [PNG A2](../final-D1/frames/d9d2fdc73a1af1b1d7d4cca2cfe18ae671aa48fe3c5e8914ff0481f9e49b8f7b.png) | [PNG O1](../final-D1/frames/d9d2fdc73a1af1b1d7d4cca2cfe18ae671aa48fe3c5e8914ff0481f9e49b8f7b.png) |
| 11 · Каюта · рабочий стол | [PNG A2](frames/60df223cff76368a322254861f9e0c9a09a5f4b4eeeac5ba3bedb1e91f664e77.png) | [PNG O1](frames/60df223cff76368a322254861f9e0c9a09a5f4b4eeeac5ba3bedb1e91f664e77.png) |
| 12 · Каюта · вид ко входу | [PNG A2](../final-D1/frames/9bcec38de2b9f9b41c73748d908a63a7d007a4c39ace3af4a86c3413c0d6a87d.png) | [PNG O1](../final-D1/frames/9bcec38de2b9f9b41c73748d908a63a7d007a4c39ace3af4a86c3413c0d6a87d.png) |
| 13 · Каюта · верхний свет | [PNG A2](frames/d75218fa864aee572993f722964b3a165948a6f827494de1f92c538493c67e13.png) | [PNG O1](frames/9caeeb1b7156a32e0c423a81ef051f5fc061565132bc4975c57dc558eebab976.png) |
| 14 · Кольцо · сектор 00 · развилка | [PNG A2](../final-D1/frames/d4527426ee59c5fc2f99f48f9f7513fdb8e92d46c3260fe488a2e364e1d3cdcb.png) | [PNG O1](../final-D1/frames/d4527426ee59c5fc2f99f48f9f7513fdb8e92d46c3260fe488a2e364e1d3cdcb.png) |
| 15 · Кольцо · сектор 01 · сад | [PNG A2](../final-D1/frames/64796661c5a30f55712e95bbf3f326e6051348e58ea4b896382ad46eeb328783.png) | [PNG O1](../final-D1/frames/64796661c5a30f55712e95bbf3f326e6051348e58ea4b896382ad46eeb328783.png) |
| 16 · Кольцо · сектор 02 · кают-компания | [PNG A2](../final-D1/frames/ca1560c53379daeb44a9dcafd8888f9ec5009d3b258949b8aaa2e991db4fd773.png) | [PNG O1](../final-D1/frames/ca1560c53379daeb44a9dcafd8888f9ec5009d3b258949b8aaa2e991db4fd773.png) |
| 17 · Кают-компания | [PNG A2](../final-D1/frames/6ff0b44f08f1e40f7982596b3fab0f503521cbf07b24f1e81e1b970b74ce7449.png) | [PNG O1](../final-D1/frames/6ff0b44f08f1e40f7982596b3fab0f503521cbf07b24f1e81e1b970b74ce7449.png) |
| 18 · Кают-компания · проём | [PNG A2](../final-D1/frames/8ede617fe87a88593583319a5dfd2da5f2ae519be448e27dbc678da922417af7.png) | [PNG O1](../final-D1/frames/8ede617fe87a88593583319a5dfd2da5f2ae519be448e27dbc678da922417af7.png) |
| 19 · Кольцо · сектор 03 · жилой участок | [PNG A2](../final-D1/frames/d3399a0377f479b36bbdf064bdc393c00f40a45ce533eab85347ee19ae6a2b52.png) | [PNG O1](../final-D1/frames/d3399a0377f479b36bbdf064bdc393c00f40a45ce533eab85347ee19ae6a2b52.png) |
| 20 · Кольцо · сектор 04 · энергия | [PNG A2](../final-D1/frames/07080a94cf568352c941db1c968c0c36edb8e1797f372c1fbd22b4da6b079c29.png) | [PNG O1](../final-D1/frames/07080a94cf568352c941db1c968c0c36edb8e1797f372c1fbd22b4da6b079c29.png) |
| 21 · Кольцо · сектор 05 · верхний марш | [PNG A2](../final-D1/frames/a75033ff445aa02cf123cb60bd370eb169cf937cf995dc28f65c54cae19569fb.png) | [PNG O1](../final-D1/frames/a75033ff445aa02cf123cb60bd370eb169cf937cf995dc28f65c54cae19569fb.png) |
| 22 · Кольцо · сектор 06 · связь | [PNG A2](../final-D1/frames/a3a0c1e9b9e5608ad24fe1208e8cafddba60185804dbc13a7bd714cb956d063f.png) | [PNG O1](../final-D1/frames/a3a0c1e9b9e5608ad24fe1208e8cafddba60185804dbc13a7bd714cb956d063f.png) |
| 23 · Кольцо · сектор 07 · атлас | [PNG A2](../final-D1/frames/21ac9a12f3523d4c30a0b442394b31050537eea35d32b14714a7da66d026a413.png) | [PNG O1](../final-D1/frames/21ac9a12f3523d4c30a0b442394b31050537eea35d32b14714a7da66d026a413.png) |
| 24 · Кольцо · сектор 08 · смотровая | [PNG A2](../final-D1/frames/8a546e291e40d8bed155de58389d086bd1b3b59e3e8cff4e0e138d89b17cd7f6.png) | [PNG O1](../final-D1/frames/8a546e291e40d8bed155de58389d086bd1b3b59e3e8cff4e0e138d89b17cd7f6.png) |
| 25 · Смотровая | [PNG A2](../final-D1/frames/6a663ee25de9001341842f14f437151686e8fb4be47dcabfe7c6b5d9fd277639.png) | [PNG O1](../final-D1/frames/6a663ee25de9001341842f14f437151686e8fb4be47dcabfe7c6b5d9fd277639.png) |
| 26 · Смотровая · проём | [PNG A2](../final-D1/frames/3da7a7dea1bac1a38fd07d008538fb6304fb0c3de128881ccabd2dccd45a848a.png) | [PNG O1](../final-D1/frames/3da7a7dea1bac1a38fd07d008538fb6304fb0c3de128881ccabd2dccd45a848a.png) |
| 27 · Смотровая · окно | [PNG A2](../final-D1/frames/a91c469c5013a0e579c11a372fa0ee08dc1aaaa50ae4ada11bed191f8c10d20b.png) | [PNG O1](../final-D1/frames/a91c469c5013a0e579c11a372fa0ee08dc1aaaa50ae4ada11bed191f8c10d20b.png) |
| 28 · Кольцо · сектор 09 · атлас | [PNG A2](../final-D1/frames/c1f6edaa5498ecb74fe411d094269b5808d6ee39ed405499387ad78ab4fc24b9.png) | [PNG O1](../final-D1/frames/c1f6edaa5498ecb74fe411d094269b5808d6ee39ed405499387ad78ab4fc24b9.png) |
| 29 · Кольцо · сектор 10 · нижний марш | [PNG A2](../final-D1/frames/445ea17f1c3c9c6569cf9f75f8ae064b9d3c571f40c9dd3301b8a548de45749e.png) | [PNG O1](../final-D1/frames/445ea17f1c3c9c6569cf9f75f8ae064b9d3c571f40c9dd3301b8a548de45749e.png) |
| 30 · Кольцо · сектор 11 · мастерская | [PNG A2](../final-D1/frames/b1a8a60e7c71f31681082b7466888d367f384796e32af552ccdc092ad3dd051f.png) | [PNG O1](../final-D1/frames/b1a8a60e7c71f31681082b7466888d367f384796e32af552ccdc092ad3dd051f.png) |
| 31 · Мастерская | [PNG A2](../final-D1/frames/de9ea21ed19a0121094114a8a12db1036437354b029aa761b9a29334a38568f0.png) | [PNG O1](../final-D1/frames/de9ea21ed19a0121094114a8a12db1036437354b029aa761b9a29334a38568f0.png) |
| 32 · Мастерская · проём | [PNG A2](../final-D1/frames/ffaddc320fb29d32647138ba4660da36a1d0ea397ea9d2926d969520e1e7f885.png) | [PNG O1](../final-D1/frames/ffaddc320fb29d32647138ba4660da36a1d0ea397ea9d2926d969520e1e7f885.png) |
| 33 · Кольцо · сектор 12 · магистрали | [PNG A2](../final-D1/frames/c0e216a9981508e8959087cd81ac5d396629f106ddce31fed612c3c147be36b3.png) | [PNG O1](frames/569c55274ce9390780ad83067761f08786eb6cc1061c79ad3fb372cc5752ce59.png) |
| 34 · Кольцо · сектор 13 · энергия | [PNG A2](../final-D1/frames/82d7e7f508eebd9465d7409e0737ec8a0b932bd95df74b355eca47f191ace4c0.png) | [PNG O1](frames/5db1df195f64d29ac40f268c35f8a2d78f001507fda1d950a193592bdb9d8a0e.png) |
| 35 · Кольцо · сектор 14 · склад | [PNG A2](../final-D1/frames/1140dea18818d3230f1dbd4c56791672a8d953196b01bb7d5cb5818b71660c8b.png) | [PNG O1](frames/d06d495f7b18f16ae3f8e3dac7e1657fc72c2ded48e351b5cdec9b725f48d405.png) |
| 36 · Склад | [PNG A2](../final-D1/frames/7ae0b49071ea17149d7043dc1202bb124a6be99978d4885e664194328a916b80.png) | [PNG O1](../final-D1/frames/7ae0b49071ea17149d7043dc1202bb124a6be99978d4885e664194328a916b80.png) |
| 37 · Склад · проём | [PNG A2](../final-D1/frames/4ed11f6f21b076ab95f49c1e93eae6424dc5f738c90516ce23695fed50a9af8f.png) | [PNG O1](../final-D1/frames/4ed11f6f21b076ab95f49c1e93eae6424dc5f738c90516ce23695fed50a9af8f.png) |
| 38 · Кольцо · сектор 15 · магистрали | [PNG A2](../final-D1/frames/4a5a2621835da1b514742f3d943fdddedc8b59799658f14ad0d08c08c92bfcb4.png) | [PNG O1](frames/c91b88500c6f801be4c5e4840a195dba560e82791980a6603f00e4723b471eac.png) |
| 39 · Внешний вид · режим Tab | [PNG A2](../final-D1/frames/8fa3bbeffd84d55fdbad94e758fd57e10c45bbc2c7c530094f74e4425cea7c1e.png) | [PNG O1](../final-D1/frames/8fa3bbeffd84d55fdbad94e758fd57e10c45bbc2c7c530094f74e4425cea7c1e.png) |

## Последние сохранённые кадры нативных проверок

16 кадров, сохранённых самой игрой при проверке маршрутов. Не используются для подсчёта FPS.

| Проверка | Вид | Кадр | Размер |
|---|---|---|---:|
| Шлюз и каюта | Шлюз | [PNG](frames/6a729687f4e29c62abc05813d7e4fc456a564707cd447585364f8e1452d3857d.png) | 1600 × 900 |
| Шлюз и каюта | Коридор | [PNG](frames/deaf7761dd7d4e63a6387ed64782fdae8f68e3b25643684802698d6bf64d964d.png) | 1600 × 900 |
| Шлюз и каюта | Каюта с порога | [PNG](frames/1f24fa823ad5000686d22f01a8ae4ae8c48a2c9556ce9be2fb85e8eb0df318eb.png) | 1600 × 900 |
| Шлюз и каюта | Рабочий стол | [PNG](frames/ac38219953c484c6befa862fe1fc47cb1114a4d86c4dda3dc2a9478810b8e951.png) | 1600 × 900 |
| Шлюз и каюта | Левый борт каюты | [PNG](frames/b1d96159dacb8eaa912ca8a6a1ca521c794dfd391f1b9f345befca70275f634b.png) | 1600 × 900 |
| Шлюз и каюта | Правый борт каюты | [PNG](frames/5dfbd1ffe2c96feb2e20d7fd59613935994a01df81205f2d3851c991c921723d.png) | 1600 × 900 |
| Обход кольца | Внешний вид | [PNG](frames/9278b99457cfa17b8c614063b0a9d7f593d69f31e453b8f0bb825a156dc4c6bb.png) | 1600 × 900 |
| Обход кольца | Сад | [PNG](frames/38d30d2a58c529c89372e797d0350fcf424f19ed3c6d5cd12ebf379aaf270fd1.png) | 1600 × 900 |
| Обход кольца | Смотровая | [PNG](frames/cd5b05704f255225851eee591789020aec6e87d64c0bfd502c9caa66b20ef6ac.png) | 1600 × 900 |
| Обход кольца | Кают-компания | [PNG](frames/3652e97f36e9548bf55a2f81fabc6033ec14233399bb135be5e3d8d940d71044.png) | 1600 × 900 |
| Обход кольца | Модель планет | [PNG](frames/89bae0602a57317516d4172e78521fcc13bc96b36b2824fc1dc538d82e88d95d.png) | 1600 × 900 |
| Обход кольца | Энергетический коридор | [PNG](frames/1d0fa23b5e36c0e19a5761d14403bc5f5c715aacfebd36766aa846ab51f6e1f0.png) | 1600 × 900 |
| Обход кольца | Мастерская | [PNG](frames/d3c04ede38b1734f7137648879b29c0b5e8b66f70d7602d7cf33ad7712665815.png) | 1600 × 900 |
| Обход кольца | Склад | [PNG](frames/832f8ed071acaa6832c273e9be852cd382446cffe4eb1a4959ce1542c226258b.png) | 1600 × 900 |
| Обход кольца | Магистрали | [PNG](frames/582742e290741b7535d23868e1a0306500e36817d30165ed532030bcb37a3238.png) | 1600 × 900 |
| Обход кольца | Лестничный марш | [PNG](frames/fe4656f2faabad0f14aaa70909a4d56fd9f5cdadc059019ed69d3e8c2bcdf49e.png) | 1600 × 900 |

## Дополнительная диагностика каюты

[Отдельная проверка четырёх групп теней](cabin-shadow/README.md): 18 нативных кадров, включая повтор штатного состояния. Ни один вариант с отключёнными тенями не установлен.
