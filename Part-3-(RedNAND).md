Чтобы понять, что происходит в жтой части гайда, необходимо ознакомиться с двумя терминами: SysNAND и RedNAND (редиректнуйтый НАНД). SysNAND ссылается на физический сип внутри консоли со всеми системными файлами, вроде самой операционной системы, загрузсика и так далее. Манипуляции с сиснандом (даже удаление системных программ) может привести у окирпичиванию консоли.

По этой причине, 9.2.0 СисНАНД бы не трогаем, а копируем на раздел карты памяти и перенаправляем(редиректим) всё на него, когда запускаем CFW. Таким образом, после разлинковки, мы имеем посностью взламываемую 9.2.0 систему со второй ОС, которой мы и будем манипулировать для настройки эксплоита.

Если что-то случится с СисНАНД'ом, то получишь кирпич. Но если брикнешь РедНАНД, то спокойно можно его починить. Пока не установлен arm9loaderhax, от брика СисНАНД'а можно восстановиться, только физической модификацией приставки, для восстановления РедНАНД'а достаточно запустить EmuNAND9 и восстановить его.

Поскольку РедНАНД полностью отвязан от СисНАНД'а, его можно обновлять до последней версии.

Хотя RedNAND обладает своими [минусами](https://www.reddit.com/r/3dshacks/comments/49qj9w/arm9loaderhax_if_you_dont_like_sysnand_permahax/d0ud80d),поэтому мы и используем его только для получения OTP перед установкий arm9loaderhax и получения CFW в SysNAND, который лучше по всем параметрам.

В этой часте гайда описан процесс настройки РедНАНД'а и CFW и форматирования одного из НАНД'ов, чтобы из разлинковать.

EmuNAND и RedNAND это разные имплементации [одной идеи](http://3dbrew.org/wiki/NAND_Redirection).

#### Что понадобится

* [slot0x11key96.bin](https://mega.nz/#!IgdFVJiK!TTdhiZ25uxoWlciIySVOynTcHCh8Oyp9JQMzu4opPy4) ([Зеркало](https://drive.google.com/file/d/0BzPfvjeuhqoDZzB5dUhtMjlfcnc/view?usp=sharing))
* [slot0x25keyX.bin](https://mega.nz/#!BoFyzbzT!95N9tJXAi8BfPUzlbwuZC8r8S6Sq6oy-UfuAZz3LhHo) ([Зеркало](https://drive.google.com/file/d/0BzPfvjeuhqoDZ1VNUHpQd2owUlE/view?usp=sharing))
* Последняя версия [EmuNAND9](https://github.com/d0k3/EmuNAND9/releases)
* Последняя версия [TinyFormat](https://github.com/javimadgit/TinyFormat/releases)
* Последняя версия [CakesFW](https://github.com/mid-kid/CakesForeveryWan/releases) (the .zip file)
* *New 3DS:*
    + CakesFW [firmware.bin](https://mega.nz/#!1xdnWDjR!dgy0Vs2VjuJsL23axRYIlAKeLctbYzyQBEvVwh6T-Zw) ([Зеркало](https://drive.google.com/open?id=0BzPfvjeuhqoDR3VUY1BQTjloSDA))
    + CakesFW [firmkey.bin](https://mega.nz/#!VtdAlB7C!w5aZdVoDjaSYSJao0u9a-La6CoY2mWzjLVFzRvT8MmA) ([Зеркало](https://drive.google.com/file/d/0BzPfvjeuhqoDOHlpR2t4S2ZlTlU/view?usp=sharing))
* *Old 3DS:*
    + CakesFW [firmware.bin](https://mega.nz/#!5kFDTa6Q!xhiYtPIkXoaRlfp65DmHXjXLFW6_-OWodpUqvOtLGtc) ([Зеркало](https://drive.google.com/file/d/0BzPfvjeuhqoDSW5mOVREcWE0Q2c/view?usp=sharing))
    + CakesFW [firmkey.bin](https://mega.nz/#!htlGzArZ!AianutIfa4K-WtGfrVZNjDSCL_LaykJwGD20aMxDXtc) ([Зеркало](https://drive.google.com/file/d/0BzPfvjeuhqoDSXRhMlRfNU5OdTA/view?usp=sharing))

#### Инструкции

1. Скопируй `slot0x11key96.bin` и `slot0x25keyX.bin` в корень SD карты
2. Скопируй содержимое архива CakesFW в корень SD карты
3. Скопируй `firmware.bin` и `firmkey.bin` в директорию `Cakes` на SD карте
1. Скопируй диресторию 3ds из архива EmuNAND9  в корень SD карты
2. Скопируй диресторию `TinyFormat` из архива TinyFormat в директорию `/3ds/` SD карты
3. **Полностью скопируй содержимое SD карты, потому что в следующем шаге всё сотрётся!**
4. Вставь карту в приставку и запусти Homebrew Launcher
5. Open EmuNAND9 **(This can sometimes take a few tries - if you still can't get it to work after quite a few, you can rerun the downgrade to make sure everything worked properly)**
6. Select the "Complete RedNAND setup" option
9. Ignore the `starter.bin` prompt and press A to continue
9. Confirm and wait for it to finish
8. Press Select on the main menu to eject your SD card
9. Put your SD card in your computer, then copy all your files back into it
10. Reinsert your SD card into your 3DS, then press Start to reboot
11. Get into the Homebrew Launcher through the entrypoint of your choice
12. Open CakesFW **(This can sometimes take a few tries)**
13. Go to "Select Patches"
14. Activate the "Enable EmuNAND" and "Disable Signature Checks" patches, then press Start to continue
15. Select "Boot CFW" to enter RedNAND (you must launch CakesFW from the Homebrew Launcher every time you want to boot RedNAND)
13. If you boot into the home menu, you have successfully launched RedNAND
16. Reboot into SysNAND and get into the Homebrew Launcher through the entrypoint of your choice (menuhax will always launch the Homebrew Launcher from SysNAND)
17. Open TinyFormat
18. Press Y to format your SysNAND (Don't worry, everything is still saved on RedNAND)
19. Go through initial setup without linking your Nintendo Network ID, you want it to remain linked only to RedNAND to prevent issues
13. Create a folder named "SysNAND" on the first page of the home menu
19. Follow Part 1 to reinstall menuhax on SysNAND as the format will have removed it
14. Boot RedNAND, then change your theme in RedNAND to uninstall menuhax from RedNAND; it can cause problems if you don't and having a different theme on each will help you to tell them apart
13. **If you see the SysNAND folder, then you are not on RedNAND. DO NOT UPDATE, FIND WHAT WENT WRONG**
10. Update your **RedNAND** to the latest version using system settings (**Once you exit System Settings / Data Management you will be returned to SysNAND, make sure to enter back into RedNAND before updating!**)
11. Open the eShop on RedNAND at least once to allow it to initialize databases (you don't need to sign in)
15. As your 3DS is setup right now, you must launch CakesFW from the Homebrew Launcher every time you want to boot RedNAND; by the end of the guide you will boot into CFW SysNAND by default instead of SysNAND