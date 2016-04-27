Финальная часть данного гайда устанавливает arm9loaderhax и настраивает AuReiNand для запуска милисекунды после нажатия кнопки запуска. 
Это делается SafeA9LHInstaller, написанный [AuroraWright](http://gbatemp.net/members/46970/).

Он установит arm9loaderhax версии хакера [Delebile](https://github.com/delebile/arm9loaderhax)

**Если у тебя сейчас обновленный SysNAND и CakesFW, но ты хочешь перейди на AuReiNand, то следуй разделу "Подготовку"**

Данный гайд использует "обновлённый SysNAND", где мы копируем RedNAND в SysNAND (чтобы сохранить игры и прочее) и устанавливаем arm9loaderhax, чтобы получить постоянный хак в SysNAND и избавиться от необходимости в RedNAND.

Также будет возможность запустить Decrypt9 прямо из arm9loaderhax, позволяя нам анбрикнуть консоль в случае чего.

#### Что понадобится

* [data_input.zip](https://mega.nz/#!Qkth0BoI!pDgWMamN5cu6HZ91j238MNh7q5ROQKq-a6NLC7Q0dhU) ([зеркало](https://drive.google.com/file/d/0BzPfvjeuhqoDZUVfWkJkYlM1UEU/view?usp=sharing))
* [payload_input.zip](https://mega.nz/#!YhNRVZAB!Dyx315T174kdy9E3IyOfeXEek-L8262BJnozHHMcez4) ([зеркало](https://drive.google.com/file/d/0BzPfvjeuhqoDRjh1eXZDRmhXWUk/view?usp=sharing))
* [slotkey_input.zip](https://mega.nz/#!R0VQGDLJ!LIUoz_ErqmbXpOO2cBsmyG6KGCgBdR5xjOg7EPci5Ao) ([Зеркало](https://drive.google.com/file/d/0BzPfvjeuhqoDN0ZaTjFfQkpNc3M/view))
* Последняя версия [MiniPasta](https://github.com/d0k3/MiniPasta/releases)
* Последняя версия  [hblauncher_loader](https://github.com/yellows8/hblauncher_loader/releases)
* Последняя версия  [Luma3DS](https://github.com/AuroraWright/AuReiNand/releases)
* Последняя версия  [Decrypt9WIP](https://github.com/d0k3/Decrypt9WIP/releases)
* Последняя версия  [EmuNAND9](https://github.com/d0k3/EmuNAND9/releases)
* Последняя версия  [SafeA9LHInstaller](https://github.com/AuroraWright/SafeA9LHInstaller/releases)
* Последняя версия  [Uncart for arm9loaderhax](https://mega.nz/#!R1MFUCBb!s9Nei_EbZsGzAdNaAWB5DGDPuDR72wAUL0sWVqIPOBU) ([зеркало](https://drive.google.com/file/d/0BzPfvjeuhqoDdFhoQWJZZ0dKYnc/view?usp=sharing))
* *New 3DS:*
    + Luma3DS NTR [firmware bin](https://mega.nz/#!p0tTDJIQ!aikEtlvB8cjq-aJG9jC6GKx4uvlwN6oI9X2m1OY_ylE) ([зеркало](https://drive.google.com/file/d/0BzPfvjeuhqoDM016eHZBQV95anc/view?usp=sharing)) zip file
* *Old 3DS:*
    + Luma3DS NTR [firmware bin](https://mega.nz/#!04lmVQxD!7IMsl4ChzKhkEaPXhCvEPmbEq_PpD9i06EzrIjtVSIQ) ([зеркало](https://drive.google.com/file/d/0BzPfvjeuhqoDVFhnaVNzMlR4SVk/view?usp=sharing)) zip file


#### Инструкции

##### Секция I - Подготовка
2. Удали директорию `Decrypt9` с корня SD карты, если таковая имеется
3. Скопируй директорию `a9lh` из архива `data_input.zip` в корень карты памяти
3. Скопируй директорию `a9lh` из архива `payload_input.zip` в корень карты памяти
4. **Скопируй уникальный `OTP.bin` своей консоли (который ты получил в 4 части) в директорию `/a9lh/` в корне карты памяти**
1. Скопируй директорию `3ds` из архива SafeA9LHInstaller в корень карты памяти
2. Скопируй `SafeA9LHInstaller.dat` из SafeA9LHInstaller в корень карты памяти
3. Скопируй `hblauncher_loader.cia` из `hblauncher_loader` в корень карты памяти
1. Скопируй `arm9loaderhax.bin` и `luma` из Luma3DS в корень карты памяти
4. Создай директорию `payloads` в "папке" `/luma/`
7. Скопируй `Decrypt9WIP.bin` из архива Decrypt9WIP в `/luma/payloads/` на карте памяти
5. В директории `/luma/payloads` переименуй `Decrypt9WIP.bin` в `default.bin`
1. Скопируй директорию `3DS` из архива EmuNAND9 в корень карты памяти
7. Скопируй `EmuNAND9.bin` из архива EmuNAND9 в "папку" `/luma/payloads/` на карте памяти
5. В директории `/aurei/payloads` переименуй `EmuNAND9.bin` в `y_EmuNAND9.bin`
7. Скопируй `Uncart.bin` из архива Uncart в директорию `/luma/payloads/` на карте памяти
5. В директории `/aurei/payloads` переименуй `Uncart.bin` в `x_Uncart.bin`
1. Скопируй содерджимое `slotkey_input.zip` в корень карты памяти
3. Скопируй `firmware.bin` из архива Luma3DS NTR в директорию `/luma/` на карте памяти
2. Скопируй `emuNAND_original.bin`, полученный в Секции I в корень карты памяти

##### Секция II - Устанавливаем arm9loaderhax

12. Вставиь карту в приставку и нажми клавишу Start для перезагрузки
14. Зайди в Homebrew Launcher из SysNAND при помощи хака по-выбору
13. Запусти SafeA9LHInstaller
14. "Exploiting arm9" должна отобратиться практически сразу. Если застрял, пробуй снова
14. Выбери Full Install
15. На твою консоль установится arm9loaderhax (это занимает очень мало времени)
16. Зажми кнопку Select при запуске, чтобы загрузиться в меню намтройки Luma3DS. Если чёрный экран, [следуй troubleshooting guide](https://github.com/Plailect/Guide/wiki/Troubleshooting#ts_sys_a9lh).

##### Секция III - Настраиваем AuReiNand

1. Используй крестовину и A, чтобы включить следующие пункты:    
 + "SysNAND is updated"
 + "Force A9LH detection"
 + "Show current NAND in System Settings"
 + "Show GBA boot screen in patched AGB_FIRM"
2. Нажми кравишу Start, чтобы сохранить изменения и перезагнузиться

##### Секция IV - Копируем RedNAND в SysNAND

1. Перезагрузись и открой Decrypt9 из arm9loaderhax, зажав Start при запуске
1. Выбери "SysNAND Options"
1. Выбери "SysNAND Backup/Restore..."
2. Выбери "NAND Restore **(keep a9lh)**"
3. Подтверди и восстанови из `emuNAND_original.bin`

##### Секция V - Удаляем RedNAND с SD карты

2. Нажми Select и вынь карту памяти
4. Удали из корня `emuNAND_original.bin`
3. **Забекапь ВСЕ файлы на карте, так как после следующего шага они все потруться!**    
(Можешь, кстати, стереть бекап из 3 части гайда, заменив его этим)
0. Верни карту в консоль.
2. Зажми Y при запуске для входа в EmuNAND9
4. Перейди в "SD Format Options", и выбери "Format SD..."
5. Выбирай "Format SD Without EmuNAND"
6. Нажми Select и извлеки карту памяти
9. Вставь её в ПК и верни на неё все сохранённые файлы
10. Верни её в консоль

##### Секция VI - Завершение установки

15. С главного меню зайди в SysNAND Options, и сделай бекап SysNAND в `sysNAND.bin`
14. Нажми Select, перенеси карту в ПК
17. Переименуй `sysNAND.bin` в `sysNAND-A9LHAX.bin` и скопируй в пару надёжных мест, это дамп СисНАНДа с arm9loaderhax **(Должен совпадать по размерам с [этими](https://github.com/Plailect/Guide/wiki/NAND-Size). Если не совпадает, делай новые!)**
15. Удали `sysNAND-A9LHAX.bin` с карты
7. Верни карту в консоль и нажми Start для перезагрузки
6. Обнови свой CFW SysNAND до последней версии через системные настройки
8. Открой Health and Safety (который теперь FBI)
9. Найди `hblauncher_loader.cia` и нажми A для установки
10. Выйди в главное менюю клавишей Home
10. Запусти HomeBrew Launcher иконкой с рабочего стола хотя бы раз для первоначальной инициализации

Если всё прошло как надо, то у тебя arm9loaderhax, модифицированный СисНАНД, установщик CIA и Homebrew Launcher, который запускается как обычная программа. Теперь при запуске ты автоматически попадаешь в модифицированный СисНАНД CFW.

Больше нельзя запуститься без SD-карты. Это нормально.
Теперь ты по дефолту запускаешься в CFW SysNAND.
Зажми Select при запуске, чтобы попасть в меню SysNAND.
Зажми Start для запуска Decrypt9 (для работы с НАНДом)
Зажми Y для запуска EmuNAND9 (для работы с РедНАНДом и картой памяти)
Зажми X для запуска Uncart (позволяет конвертнуть физический картридж)

Можешь удалить с карты всё, чего нет на пикче.  

![SD Карты](https://camo.githubusercontent.com/e6e8e2594d153faa5f1d085d31dbbf988faaf392/687474703a2f2f692e696d6775722e636f6d2f4f786a5843314f2e706e67)