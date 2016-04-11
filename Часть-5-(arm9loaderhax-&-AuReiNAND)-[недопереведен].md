Финальная часть данного гайда устанавливает arm9loaderhax и настраивает AuReiNand для запуска милисекунды после нажатия кнопки запуска. 
Это делается SafeA9LHInstaller, написанный [AuroraWright](http://gbatemp.net/members/46970/).

Он установит arm9loaderhax версии хакера [Delebile](https://github.com/delebile/arm9loaderhax)

**Если у тебя сейчас обновленный SysNAND и CakesFW, но ты хочешь перейди на AuReiNand, то следуй разделу "Подготовку"**

Данный гайд использует "обновлённый SysNAND", где мы копируем RedNAND в SysNAND (чтобы сохранить игры и прочее) и устанавливаем arm9loaderhax, чтобы получить постоянный хак в SysNAND и избавиться от необходимости в RedNAND.

Также будет возможность запустить Decrypt9 прямо из arm9loaderhax, позволяя нам анбрикнуть консоль в случае чего.

#### Что понадобится

* [data_input.zip](https://mega.nz/#!Qkth0BoI!pDgWMamN5cu6HZ91j238MNh7q5ROQKq-a6NLC7Q0dhU) ([зеркало](https://drive.google.com/file/d/0BzPfvjeuhqoDZUVfWkJkYlM1UEU/view?usp=sharing))
* [payload_input.zip](https://mega.nz/#!YhNRVZAB!Dyx315T174kdy9E3IyOfeXEek-L8262BJnozHHMcez4) ([зеркало](https://drive.google.com/file/d/0BzPfvjeuhqoDRjh1eXZDRmhXWUk/view?usp=sharing))
* [slot0x05KeyY.bin](https://mega.nz/#!E9VDBApA!QJandFwHWGSGM6SRRwlUodL63ynKrYY9rJp98YXy6Ss) ([зеркало](https://drive.google.com/file/d/0BzPfvjeuhqoDekc3YVVjN3dUTWs/view?usp=sharing))
* [slot0x11key96.bin](https://mega.nz/#!IgdFVJiK!TTdhiZ25uxoWlciIySVOynTcHCh8Oyp9JQMzu4opPy4) ([зеркало](https://drive.google.com/file/d/0BzPfvjeuhqoDZzB5dUhtMjlfcnc/view?usp=sharing))
* [slot0x25keyX.bin](https://mega.nz/#!BoFyzbzT!95N9tJXAi8BfPUzlbwuZC8r8S6Sq6oy-UfuAZz3LhHo) ([зеркало](https://drive.google.com/file/d/0BzPfvjeuhqoDZ1VNUHpQd2owUlE/view?usp=sharing))
* [slot0x1BKeyX.bin](https://mega.nz/#!opEjwCAL!6OryL37QQO_K_1UP6QG9hRnWvsWKiGSJjHXFcCCEaOI) ([зеркало](https://drive.google.com/file/d/0BzPfvjeuhqoDY0RFYm0zdWFUWDQ/view?usp=sharing))
* Последняя версия [MiniPasta](https://github.com/d0k3/MiniPasta/releases)
* Последняя версия  [hblauncher_loader](https://github.com/yellows8/hblauncher_loader/releases)
* Последняя версия  [AuReiNand](https://github.com/AuroraWright/AuReiNand/releases)
* Последняя версия  [Decrypt9WIP](https://github.com/d0k3/Decrypt9WIP/releases)
* Последняя версия  [EmuNAND9](https://github.com/d0k3/EmuNAND9/releases)
* Последняя версия  [SafeA9LHInstaller](https://github.com/AuroraWright/SafeA9LHInstaller/releases)
* Последняя версия  [Uncart for arm9loaderhax](https://mega.nz/#!R1MFUCBb!s9Nei_EbZsGzAdNaAWB5DGDPuDR72wAUL0sWVqIPOBU) ([зеркало](https://drive.google.com/file/d/0BzPfvjeuhqoDdFhoQWJZZ0dKYnc/view?usp=sharing))
* *New 3DS:*
    + AuReiNand NTR [firmware bin](https://mega.nz/#!p0tTDJIQ!aikEtlvB8cjq-aJG9jC6GKx4uvlwN6oI9X2m1OY_ylE) ([зеркало](https://drive.google.com/file/d/0BzPfvjeuhqoDM016eHZBQV95anc/view?usp=sharing)) zip file
    + AuReiNand AGB [firmware bin](https://mega.nz/#!998DCCqD!lkzeL2FGvP8f2-1vEPwRz71Di2IctcW4bCd6hHzvGQc) ([зеркало](https://drive.google.com/open?id=0BzPfvjeuhqoDLVBXN2ZRbXJpbTg)) zip file
    + AuReiNand TWL [firmware bin](https://mega.nz/#!1x8WkLCT!Nrcv4gdXLK_a9XoXcQSgFkwynAgmqlSy8sTWKfxxdqM) ([зеркало](https://drive.google.com/open?id=0BzPfvjeuhqoDeEUtN21nX2VtUmM)) zip file
* *Old 3DS:*
    + AuReiNand NTR [firmware bin](https://mega.nz/#!04lmVQxD!7IMsl4ChzKhkEaPXhCvEPmbEq_PpD9i06EzrIjtVSIQ) ([зеркало](https://drive.google.com/file/d/0BzPfvjeuhqoDVFhnaVNzMlR4SVk/view?usp=sharing)) zip file
    + AuReiNand AGB [firmware bin](https://mega.nz/#!0k8CFZjR!YNWR5KWFfR06vjJDrB6MvbfybK9Q1GsznU3ZhBtMQmY) ([зеркало](https://drive.google.com/open?id=0BzPfvjeuhqoDMGV2T1pxenFwX0U)) zip file
    + AuReiNand TWL [firmware bin](https://mega.nz/#!gol0CA4T!AqWB7iiPgPb-0vcRv5jBZzHD8IK93kzRZeXJzxs-7d8) ([зеркало](https://drive.google.com/open?id=0BzPfvjeuhqoDVi0zOWl4MGhsYms)) zip file

#### Инструкции

##### Секция I - Подготовка
2. Удали директорию `Decrypt9` с корня SD карты, если таковая имеется
3. Скопируй директорию `a9lh` из архива `data_input.zip` в корень карты памяти
3. Скопируй директорию `a9lh` из архива `payload_input.zip` в корень карты памяти
4. **Скопируй уникальный `OTP.bin` своей консоли (который ты получил в 4 части) в директорию `/a9lh/` в корне карты памяти**
1. Скопируй директорию `3ds` из архива SafeA9LHInstaller в корень карты памяти
2. Скопируй `SafeA9LHInstaller.dat` из SafeA9LHInstaller в корень карты памяти
3. Скопируй `hblauncher_loader.cia` из `hblauncher_loader` в корень карты памяти
1. Скопируй `arm9loaderhax.bin` и `aurei` из AuReiNand в корень карты памяти
4. Создай директорию `payloads` в "папке" `/aurei/`
7. Скопируй `Decrypt9WIP.bin` из архива Decrypt9WIP в `/aurei/payloads/` на карте памяти
5. В директории `/aurei/payloads` переименуй `Decrypt9WIP.bin` в `default.bin`
1. Скопируй директорию `3DS` из архива EmuNAND9 в корень карты памяти
7. Скопируй `EmuNAND9.bin` из архива EmuNAND9 в "папку" `/aurei/payloads/` на карте памяти
5. В директории `/aurei/payloads` переименуй `EmuNAND9.bin` в `y.bin`
7. Скопируй `Uncart.bin` из архива Uncart в директорию `/aurei/payloads/` на карте памяти
5. В директории `/aurei/payloads` переименуй `Uncart.bin` в `x.bin`
1. Скопируй `slot0x05KeyY.bin`, `slot0x11key96.bin`, `slot0x1BKeyX.bin`, и `slot0x25keyX.bin` в корень карты памяти
3. Скопируй `firmware.bin` из архива AuReiNand NTR Firmware в `/aurei/` на карте памяти
3. Скопируй `firmware_agb.bin` из архива AuReiNand AGB Firmware в `/aurei/` на карте памяти
3. Скопируй`firmware_twl.bin` из архива AuReiNand TWL Firmware в `/aurei/` на карте памяти
12. Скопируй `MiniPasta.3dsx` и `MiniPasta.smdh` в `/3ds/` на карте памяти
2. Скопируй `emuNAND_original.bin`, полученный в Секции I в корень карты памяти

##### Секция II - Устанавливаем arm9loaderhax

12. Reinsert your SD card into your 3DS, then press Start to reboot
13. Get into the Homebrew Launcher on SysNAND through the entrypoint of your choice
13. Launch MiniPasta, which will patch your SysNAND and reboot your device *(if you use menuhax, you should hold your menuhax key while launching MiniPasta to reboot directly into SysNAND Homebrew Launcher)*
14. Get into the Homebrew Launcher on SysNAND through the entrypoint of your choice
13. Запусти SafeA9LHInstaller
14. "Exploiting arm9" должна отобратиться практически сразу. Если застрял, пробуй снова
14. Выбери Full Install
15. На твою консоль установится arm9loaderhax (это занимает очень мало времени)
16. Консоль должна загрузиться в AuReiNand menu. Если чёрный экран, [следуй troubleshooting guide](https://github.com/Plailect/Guide/wiki/Troubleshooting#ts_sys_a9lh).

##### Серкция III - Настраиваем AuReiNand

1. Используй крестовину и A, чтобы включить следующие пункты:    
 + "Updated SysNAND mode"
 + "Use pre-patched FIRMs"
 + "Force A9LH detection"
 + "Show current NAND in System Settings"
 + "Show GBA boot screen in patched AGB_FIRM"
2. Нажми кравишу Start, чтобы сохранить изменения и перезагнузиться

##### Section IV - Enter Decrypt9

11. Reboot, then open Decrypt9 from arm9loaderhax by holding Start on boot

##### Section V - Copying RedNAND data to SysNAND

1. Go to "SysNAND Options"
1. Go to "SysNAND Backup/Restore..."
2. Select "NAND Restore **(keep a9lh)**"
3. Confirm and restore from `emuNAND_original.bin`

##### Section VI - Removing RedNAND from your SD

2. Press Select on the main menu to eject your SD card
4. Delete `emuNAND_original.bin` from the root of your SD card
3. **Backup every file on your SD card to a folder on your computer, all files will be deleted in the next step**    
(if you followed Part 3 of this guide, you can delete the SD card backup from that - this will replace it)
0. Reinsert your SD card into your 3DS.
2. Hold Y on boot to launch EmuNAND9
4. Go to "SD Format Options", then "Format SD..."
5. Select the "Format SD Without EmuNAND" option
6. Press Select on the main menu to eject your SD card
9. Put your SD card in your computer, then copy all your files back into it

##### Section VII - Finalising setup

15. From the main menu, go to SysNAND Options, then make a backup of SysNAND to `sysNAND.bin`
14. Press Select on the main menu to eject your SD card, then put it in your computer
17. Rename `sysNAND.bin` to `sysNAND-A9LHAX.bin` and copy it to a safe location on your computer; this is a SysNAND backup containing arm9loaderhax **(Your backup should match one of the sizes on [this](https://github.com/Plailect/Guide/wiki/NAND-Size) page; if it does not, you should delete it and make a new one!)**
15. Delete `sysNAND-A9LHAX.bin` from your SD card
7. Reinsert your SD card into your 3DS then press Start to reboot
6. Update your CFW SysNAND to the latest version using system settings
8. Open Health and Safety (which is now FBI)
9. Navigate to `hblauncher_loader.cia` and press A to install
10. Exit with the home button
10. Launch the HomeBrew Launcher from the home menu icon at least once to download the payload

If everything has gone according to plan, arm9loaderhax will be installed to your device, your RedNAND will have been copied to your SysNAND, you will no longer need RedNAND, you will have a CIA installer, and you'll be able to launch the Homebrew Launcher from an icon on your home menu. Your device will now automatically launch into CFW SysNAND.

You will no longer be able to boot without the SD card in, that is normal.    
You will now boot a Custom Firmware based SysNAND by default.    
You can now hold Select on boot to launch the AuReiNand configuration menu.    
You can now hold Start on boot to launch Decrypt9, a full featured NAND tool.    
You can now hold Y on boot to launch EmuNAND9, a full featured RedNAND and SD management tool.    
You can now hold X on boot to launch Uncart, a tool for [converting a physical game cart](https://www.reddit.com/r/3dshacks/comments/40etaz/) to an installable file. (in the linked guide, replace Brahma with arm9loaderhax)      
You can remove any extra files from the root of the SD card that are not in the image.    

![SD Card](http://i.imgur.com/EfVV0pM.png)