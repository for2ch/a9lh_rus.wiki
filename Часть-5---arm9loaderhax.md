**Нельзя использовать OTP консоли, это ГАРАНТИРУЕТ брик**

Финальная часть данного гайда устанавливает arm9loaderhax и настраивает AuReiNand для запуска милисекунды после нажатия кнопки запуска при помощи SafeA9LHInstaller, написанного [AuroraWright](https://github.com/AuroraWright/).

Он установил [AuroraWright's](https://github.com/AuroraWright/arm9loaderhax) форк arm9loaderhax'а.

Данный гайд использует "обновлённый SysNAND", где мы копируем RedNAND в SysNAND (чтобы сохранить игры и прочее) и устанавливаем arm9loaderhax, чтобы получить постоянный хак в SysNAND и избавиться от необходимости в RedNAND.

Так же мы получим возможность запускать "пейлоады" из arm9loaderhax, позволяя андрикнуть SysNAND в случае чего.

#### Overview of steps

In this section, we will go through the process that all the other steps have led up to: actually installing arm9loaderhax.

This is nearly the best possible kind of device exploit because it is permanantly installable into the NAND firm partitions, and runs before most of the OS loads, allowing it to not only work on *all* versions once installed, but also protect itself and recover from most situations that would brick a non-a9lhax 3DS such as a nonfunctional home menu or bad title install.

The file `arm9loaderhax.bin` is what is launched by arm9loaderhax itself after it finishes loading off of NAND, and can be any valid arm9 payload. This file can be replaced at any time, although Luma3DS allows for the launch of other arm9 payloads by holding buttons on boot.

In this case, we use Luma3DS by [AuroraWright](https://github.com/AuroraWright/) to boot a patched SysNAND directly, allowing us to completely bypass the need for any kind of RedNAND, vastly simplifying the usage of a hacked 3DS in addition to saving SD card space.

Once arm9loaderhax is installed and Luma3DS is setup with the correct options, we then backup our SD card and format it using EmuNAND9 to remove the now obsolete RedNAND and reclaim the SD card space it previously used.

During this process, we also setup programs such as **FBI** *(installs CIA formatted games and applications)*, **Luma3DS Updater** *(updates our CFW installation easily)*, **Uncart** *(converts physical cartridge games to digital CIA files)*, **Hourglass9** *(allows us to restore NANDs and such before boot to recover from bricks and do many other miscellaneous functions)*, and **EmuNAND9** *(manages RedNAND installations in addition to several miscellaneous features)*.

Screeninit arm9loaderhax payloads turn on the screen before handing control over to arm9loaderhax.bin (making sure it works with all arm9loaderhax.bin files), while noscreeninit arm9loaderhax payloads do not (allowing arm9loaderhax.bin to control things like brightness during boot). You can choose to use either (the guide used to only have screeninit payloads).

#### Do NOT use the original `payload_input.zip` or `data_input.zip` with SafeA9LHInstaller v2 or you will BRICK!

#### Что понадобится

* [data_input**_v2**.zip](https://mega.nz/#!RwUDVL5T!65gKJHAAVFk3R0jCA7zRFC5q5QTsL5CLoRUoqhET-WI) ([Зеркало](https://drive.google.com/open?id=0BzPfvjeuhqoDaU53U0MtSHlkTDA))
* [aeskeydb.bin](https://mega.nz/#!lhMnnDRJ!1ss7wJNU6ep02nCzEBHLytZd6he79UAnvq7G9hzL2uk) ([Зеркало](https://drive.google.com/open?id=0BzPfvjeuhqoDdGRPbzltTzJTRzg))
* Последняя версия [arm9loaderhax](https://github.com/AuroraWright/arm9loaderhax/releases)
* Последняя версия [SafeA9LHInstaller](https://github.com/AuroraWright/SafeA9LHInstaller/releases)
* Последняя версия [hblauncher_loader](https://github.com/yellows8/hblauncher_loader/releases)
* Последняя версия [Luma3DS](https://github.com/AuroraWright/Luma3DS/releases)
* Последняя версия [Hourglass9](https://github.com/d0k3/Hourglass9/releases)
* Последняя версия [EmuNAND9](https://github.com/d0k3/EmuNAND9/releases)
* Последняя версия [Uncart for arm9loaderhax](https://github.com/AuroraWright/uncart/releases)
* Последняя версия [Luma3DS Updater](https://github.com/Hamcha/lumaupdate/releases)
* *New 3DS:*
    + Luma3DS NTR [firmware bin](https://mega.nz/#!p0tTDJIQ!aikEtlvB8cjq-aJG9jC6GKx4uvlwN6oI9X2m1OY_ylE) ([Зеркало](https://drive.google.com/file/d/0BzPfvjeuhqoDM016eHZBQV95anc/view?usp=sharing)) zip file
* *Old 3DS:*
    + Luma3DS NTR [firmware bin](https://mega.nz/#!04lmVQxD!7IMsl4ChzKhkEaPXhCvEPmbEq_PpD9i06EzrIjtVSIQ) ([Зеркало](https://drive.google.com/file/d/0BzPfvjeuhqoDVFhnaVNzMlR4SVk/view?usp=sharing)) zip file

#### Инструкции

##### Секция I - Подготовка

1. **Скопируй `emergency_SecureInfo_A`, `emergency_movable.sed`, `emergency_title.db`, `emergency_ticket.db`, `NCSD_header_[o/n]3ds.bin`, и `firm0firm1.xorpad` из корня карты памяти в немколько мест на компьютере; они не заменяют бекапы NAND, но если ты потеряешь сами бекапы, они позволят восстановить часть данных в будущем**
2. Удали `emergency_SecureInfo_A`, `emergency_movable.sed`, `emergency_title.db`, `emergency_ticket.db`, `NCSD_header_[o/n]3ds.bin`, и `firm0firm1.xorpad` с карты памяти
3. Удали директорию `Decrypt9` с корня SD карты, если таковая имеется
4. Скопируй директорию `a9lh` из архива `data_input_v2.zip` в корень карты памяти
5. Скопируй `payload_stage1.bin` и `payload_stage2.bin` из архива arm9loaderhax в директорию `a9lh` в корне карты памяти
6. Скопируй `arm11.bin` и `arm9.bin` из архива SafeA9LHInstaller ` в корень карты памяти
7. Скопируй `hblauncher_loader.cia` из архива hblauncher_loader ` в корень карты памяти
8. Скопируй `lumaupdate.cia` из архива Luma3DS Updater в корень карты памяти
9. Скопируй `arm9loaderhax.bin` и директорию`luma` из архива Luma3DS в корень карты памяти
10. Скопируй `Hourglass9.bin` из архива Hourglass9 в директорию `/luma/payloads/` в корне карты памяти
11. В директории `/luma/payloads` folder, переименуй `Hourglass9.bin` в `start_Hg9.bin`
12. Скопируй директорию `3DS` из архива EmuNAND9 в корень карты памяти
13. Скопируй `EmuNAND9.bin` из архива EmuNAND9 в директорию `/luma/payloads/` на карте памяти
14. В директории `/luma/payloads` переименуй `EmuNAND9.bin` в `y_EmuN9.bin`
15. Скопируй `arm9loaderhax.bin` из архива Uncart в директорию `/luma/payloads/` на карте памяти
16. **В директории `/luma/payloads` переименуй `arm9loaderhax.bin` в `x_Uncart.bin`**
17. Скопируй `aeskeydb.bin` в корень карты памяти
18. Скопируй `firmware.bin` из архива Luma3DS NTR Firmwareв директорию `/luma/` на карте памяти
19. Скопируй `emuNAND_original.bin` и `emuNAND_original.bin.sha` из Секции 1 Части 4 в корень карты памяти

##### Секция II - Устанавливаем arm9loaderhax

12. Вставь карту памяти в свою приставку версии 2.1.0
14. Перейди по адресу `http://dukesrg.github.io/2xrsa.html?arm11.bin` на 3DS
    + Если получаешь ошибку, [следуй troubleshooting guide](https://github.com/Plailect/Guide/wiki/Troubleshooting#ts_browser)
14. Выбери Full Install
15. Установшик поставит arm9loaderhax на твою приставку (быстрый процесс)
18. Чёрный экран при загрузке после это нормально (Luma3DS не может запустить 2.1.0 NAND).
18. Скопируй уникальный для твоей консоли `OTP.bin` из директории `/a9lh/` в безопасное место на компьютере, а лучше сразу внесколько.

##### Секция III - Настраиваем Luma3DS

1. Зажми select во время загрузки, чтобы попасть в Luma3DS menu.     
  + Если чёрный экран, [Следуй troubleshooting guide](https://github.com/Plailect/Guide/wiki/Troubleshooting#ts_sys_a9lh).    
  + Если загружаешься в SafeA9LHInstaller, [Следуй troubleshooting guide](https://github.com/Plailect/Guide/wiki/Troubleshooting#ts_safe_a9lh).
2. Используй клавишу A и крестовину, чтобы включить следующие опции:    
 + "Autoboot SysNAND"
 + "SysNAND is updated"
 + "Force A9LH detection"
 + "Show current NAND in System Settings"
 + "Show GBA boot screen in patched AGB_FIRM"
3. Если у тебя New 3DS, то следует *дополнительно* включить следующие параметры:
 + Toggle "New 3DS CPU" to "Clock+L2(x)" для большей производительности в играх
*Примечание переводчика: некоторые игры не запускаются в жтом режиме. По большому счёту, нужно для увеличения FPS в играх. Не обязательно. У меня приводило с низкой производительности эмулятора SNES и GBA*
4. Нажми Start чтобы сохранить настройки и перезагрузиться
5. Чёрный экран при загрузке после это нормально (Luma3DS не может запустить 2.1.0 NAND).

##### Секция IV - Копируем RedNAND в SysNAND

1. Запусти Hourglass9 из arm9loaderhax зажав Start при включении консоли
2. Перейди в "SysNAND Backup/Restore..."
3. Выбери "SysNAND Restore"
4. Подтверди свой выбор и восстановись из `emuNAND_original.bin`
5. Теперь консоль снова должна загружаться нормально.

##### Секция V - Удаляем RedNAND с карты памяти

1. Зажми Select в главном меню, чтобы извлечь карту памяти
2. Удали `emuNAND_original.bin` и `emuNAND_original.bin.sha` из корня карты памяти
3. **Сделай копию всех файлов на карте памяти, потому что в следующем шаги они все сотрутся**   
(Можешь удалить бекап, который делал в 3 части и заминить этим)
4. Вставь карту в консоль
5. Зажми Y при загрузке, чтобы запустить EmuNAND9
6. Перейди в "SD Format Options", затем "Format SD..."
7. Выбери опцию "Format SD (No EmuNAND)"
8. Проигнорируй строку про `starter.bin`
9. Нажми Select, чтобы извлечь карту памяти
10. Вставь карту в ПК и скопируй файлы из шага 3.

##### Секця VI - Завершаем установку

1. Верни карту памяти в консоль
2. Из EmuNAND Manager Options, сделай копию SysNAND'а в фаил `sysNAND.bin`
3. Нажми Select и извлеки карту памяти
4. Переименуй `sysNAND.bin` в `sysNAND-A9LHAX.bin`, `sysNAND.bin.sha` в `sysNAND-A9LHAX.bin.sha`, и сохрани в безопасном месте на ПК; это копия SysNAND с arm9loaderhax **(Размер должен совпадать с [этими](https://github.com/Plailect/Guide/wiki/NAND-Size); если не совпадает, удаляй и делай новые!)**
5. Сотри `sysNAND-A9LHAX.bin` и `sysNAND-A9LHAX.bin.sha` с карты памяти
6. Верни карту в консоль и нажми Start, чтобы перезагрузиться
7. Обнови CFW SysNAND до последней версии через системные настройки(если ещё не обносил)
8. Открой Health and Safety (который чейчас FBI)
9. Выбери "SD"
10. Найди `hblauncher_loader.cia` и нажми А, чтобы установить
11. Найди `lumaupdate.cia` и нажми А для установки
12. Нажми клавишу home, чтобы выйти на рабочий стол
13. Запусти Homebrew Launcher с рабочего стола, чтобы убедитсья, что он работает
14. Перезагрузись!

If everything has gone according to plan, arm9loaderhax will be installed to your device, your RedNAND will have been copied to your SysNAND, you will no longer need RedNAND, you will have a CIA installer, and you'll be able to launch the Homebrew Launcher from an icon on your home menu. Your device will now automatically launch into CFW SysNAND.

You can now use Luma3DS Updater to update your Luma3DS to the latest version just by opening it and pressing A. *(This is not the same thing as a System Update; it just downloads and extracts the newest Luma3DS files)*

You will no longer be able to boot without the SD card in, that is normal.    
You will now boot a Custom Firmware based SysNAND by default.    
You can now hold Select on boot to launch the Luma3DS configuration menu.    
You can now hold Start on boot to launch Hourglass9, a full featured NAND tool.    
You can now hold Y on boot to launch EmuNAND9, a full featured RedNAND and SD management tool.    
You can now hold X on boot to launch Uncart, a tool for [converting a physical game cart](https://www.reddit.com/r/3dshacks/comments/4hwuhf/) to an installable file.    

You can update your arm9loaderhax installation in the future by following the instructions on the [Updating arm9loaderhax](https://github.com/Plailect/Guide/wiki/Updating-arm9loaderhax/) page.

You can remove any extra files from the root of the SD card that are not in the image.    

![SD Card](http://i.imgur.com/TbXejSM.png)