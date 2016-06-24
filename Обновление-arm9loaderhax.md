Непосредственная установка arm9loaderhax состоит из пейлоад файлов, которые устанавливаются в системный раздел NAND-чипа, распаянного на материнской плате консоли. Они редко обновляются и нужны для запуска `arm9loaderhax.bin` с карты памяти. В нашем случае, это Luma3DS.

На данный момент arm9loaderhax был обновлён по-крупному лишь раз.

Старая версия arm9loaderhax (иногда называемая "v1", потому что устанавливалась при помощи SafeA9LHInstaller v1) была последней [версией от Delebile](https://github.com/delebile/arm9loaderhax).

Новая версия arm9loaderhax (иногда называемая "v2", потому что устанавливалась при помощи SafeA9LHInstaller v2 или FIRM81, потому что он использует файлы прошивки версии 8.1, чтобы использовать пейлоады большего размера) использует последнюю [версию форка от AuroraWright](https://github.com/AuroraWright/arm9loaderhax).

На данный момент плюсы от отбновления весьма малы и нудны разве что для будущей совместимости с `arm9loaderhax.bin` и совершенно опциональна.

[Пользователи CtrBootManager9, должны использовать [форк от OperationNT414C](https://github.com/OperationNT414C/CtrBootManager/releases/tag/V7) который полностью совместим с arm9loaderhax v2.

Screeninit включает экран до передачи управления arm9loaderhax.bin (чтобы он работал с любым пейлоадом). Noscreeninit вариант передаёт управление экраном пейлоаду, позволяя менять яркость при загрузке. Выбири сам, какой тебе нужен. (Примечание переводчика: если будешь использовать Луму, бери без скрининита.)

#### Что понадобится

* [data_input**_v2**.zip](https://mega.nz/#!RwUDVL5T!65gKJHAAVFk3R0jCA7zRFC5q5QTsL5CLoRUoqhET-WI) ([Зеркало](https://drive.google.com/open?id=0BzPfvjeuhqoDaU53U0MtSHlkTDA))
* Последняя версия [arm9loaderhax](https://github.com/AuroraWright/arm9loaderhax/releases)
* Последняя версия [SafeA9LHInstaller](https://github.com/AuroraWright/SafeA9LHInstaller/releases)

#### Инструкции

1. Скопируй `arm9loaderhax.bin` из архива SafeA9LHInstaller в директорию `/luma/payloads` на карте памяти
2. Переименуй `arm9loaderhax.bin` в директории `/luma/payloads` в `down_safea9lhinstaller.bin`
3. Скопируй `a9lh` из архива `data_input_v2.zip` в корень карты памяти
4. Скопируй `payload_stage1.bin` и `payload_stage2.bin` из архива arm9loaderhax в директорию `a9lh` на карте памяти
5. Вставь карту памяти в приставку
6. Загрузи приставку, зажав крестовину вниз
7. Нажми  Select для обновления update arm9loaderhax
8. Выключи консоль и вставь карту памяти в компьютер
9. Удали директорию `a9lh` с карты памяти
10. Удали `down_safea9lhinstaller.bin` из `/luma/payloads`
11. Вставь карту памяти в консоль и запусти её