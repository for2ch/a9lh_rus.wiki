**Если каким-то образом застрял на 2.1.0, прочитай [это](https://github.com/Plailect/Guide/wiki/3DS-Stuck-(2.1.0-Without-Functional-Browser)) прежде чем что=то предпринимать, это может спасти тебя от брика!**

OTP это область с уникальными для каждой консоли ключами.

OTP необходим для использования arm9loaderhax, который обеспечивает 100% загрузку в CFW, скорость загрузки RedNAND, сопоставимую с SysNAND и ранний доступ к ARM9, что позволяет получить доступ к Decrypt9 и раскирпичить консоль без физического вмешательства.

Начиная с версии 3.0, OTP блокируется на ранних стадиях загрузки. Есть эксплоит для ньюшки версии 9.6, но требуется физическое вмешательство в устройство консоли. Вместо этого мы даунгрейдим РедНАНД до версии 2.1 и заменяем им наш СисНАНД.

Если у тебя ЭмуНАНД, то можешь продолжать его использовать, мысленно заменяе РедНАНД в гайде на ЭмуНАНД.

Подробнее про OTP можно почитать [здесь](https://github.com/Plailect/Guide/wiki/OTP-Info) and [here](https://3dbrew.org/wiki/OTP_Registers).

**Убедись, что РедНАНД одного региона с СисНАНД'ом или получишь кирпич! Если ты менял регион, то придётся делать новый РедНАНД или БРИК!.**

**При даунгрейде не на свой регион/консоль, получишь кирпич!.**

#### Что понадобится

* Рабочий RedNAND с CFW (Описано в 3 части)
* Последняя версия [Decrypt9WIP](https://github.com/d0k3/Decrypt9WIP/releases)
* Последняя версия [PlaiSysUpdater](https://github.com/Plailect/PlaiSysUpdater/releases/)
* Последняя версия [TinyFormat](https://github.com/javimadgit/TinyFormat/releases)
* Последняя версия [OTPHelper](https://github.com/d0k3/OTPHelper/releases/)
* Последняя версия [FBI](https://github.com/Steveice10/FBI/releases)
* Последняя версия [Universal Inject Generator](https://github.com/d0k3/Universal-Inject-Generator/archive/master.zip)
* Прошивка версии 2.1.0 для твоей консоли и региона:
 +    [New 3DS / Old 3DS or 2DS 2.1.0 - EUR](https://mega.nz/#!MhcxXJKA!xcx62RvFiu7oKzCveqxUlDX1icv9UI-7BB1MoiWfn-Q) ([Mirror](https://drive.google.com/file/d/0BzPfvjeuhqoDajdOM1QyQlhjRUk/view?usp=sharing))    
 +    [New 3DS / Old 3DS or 2DS 2.1.0 - JAP](https://mega.nz/#!Ix9Fnb6Q!33ujhZnFLL48aY6mE_jEXuMFtCB7cugdg1eRH1geK94) ([Mirror](https://drive.google.com/file/d/0BzPfvjeuhqoDYzBIckVEcW5IcW8/view?usp=sharing))   
 +    [New 3DS / Old 3DS or 2DS 2.1.0 - USA](https://mega.nz/#!EpExwB6K!jfMSznN3_aT14N7LyM_BDBonBQz0mQTs0fx5pURoneU) ([Mirror](https://drive.google.com/file/d/0BzPfvjeuhqoDWWtBODVzQWxpZ3c/view?usp=sharing))    

#### Инструкции

##### Секция I - Подготовка

1. **Самое время использовать [save manager](https://github.com/meladroit/svdt/releases) чтобы забекапить важные сейвы (проделай шаги 10 - 18 и установи [hblauncher_loader](https://github.com/yellows8/hblauncher_loader/releases) CIA)**
1. Скопируй `OTPHelper` из архива OTPHelper и `Decrypt9WIP` из архива Decrypt9 в директорию `/3ds/` на карте памяти
2. Скопируй `PlaiSysUpdater.cia` из архива PlaiSysUpdater, `TinyFormat.cia` из архива TinyFormat и `arm11.bin` с `arm9.bin` из архива OTPHelper в корень SD карты
3. Скопируй директорию `3DS` из архива с FBI в корень SD карты
18. Вставь SD карту в консоль, нажми клавишу Start и загрузись в RedNAND.(Если следовал 3 части гайда, то у тебя есть CakesFW)
11. **Удостоверься, что ты в РедНАНД'е (Если следовал 3 части гайда, то проверь, что на рабочем столе нет "папки" "SysNAND")**
10. Обнови **RedNAND** до последней версии через настройки (**НЕ ОТКРЫВАЙ ФАЙЛОВЫЙ МЕНЕДЖЕР ИЛИ ПЕРЕЗАГРУЗИШЬСЯ ОБРАТНО В SYSNAND**)
12. Перезагрузись в SysNAND
3. **Убедись, что WiFi включен (Что ты не вырубил его в настройках SysNAND), потому что включить его в 2.1 не сможешь**
2. Зайди в  Homebrew Launcher из SysNAND, используя хак по выбору
11. Открой Decrypt9 **(может потребоваться несколько попыток)**, и перейди в "EmuNAND Options", затем выбери "Health & Safety Dump", чтобы выполнить дамп Health & Safety в `hs.app` **(имя меняется крестовиной)**
12. Нажми клавишу Select и вставь карту памяти в ПК
13. Распакуй Universal Inject Generater, и скопируй `hs.app` с карты памяти, а так же `FBI.cia` из соответствующего архива в директорию `input`
14. Запусти `go.bat` двойным щелчком мыши *(или выполни `go.sh` в терминале Linux / Mac)*
15. Скопируй `FBI_inject_with_banner.app` в корень карты памяти и вставь её в 3DS
16. Нажми B в Decrypt9, и переди в "EmuNAND Options", выбери "Health & Safety Inject"
17. Нажми "вниз" один раз и выбери `FBI_inject_with_banner.app`, нажми A чтобы инжектнуть
18. Вернись в главное меню и нажми клавишу  Start, чтобы перезагрузить консоль
19. Зайди в Homebrew Launcher из SysNAND
20. Открой OTPHelper
21. Перейди в "NAND Backup & Restore"
19. Забекапь EmuNAND в `emuNAND_original.bin` **(название выбирается крестовиной)**
19. перейди в "SysNAND options" с главного экрана
29. Забекапь SysNAND в `sysNAND_original.bin`
7. Нвжми клавишу Select и вставь карту памяти в свой ПК
8. Скопируй `sysNAND_original.bin` и `emuNAND_original.bin` в надёжное место, а лучше сразу в несколько **(Обязательно сверь размеры [здесь](https://github.com/Plailect/Guide/wiki/NAND-Size) если не совпадают, делай заново!)**
9. Delete `emuNAND_original.bin` and `sysNAND_original.bin` from your SD card
18. Reinsert your SD card into your 3DS, press Start and right at the same time to reboot, then boot your 3DS into RedNAND using any CFW (if you followed Part 3 of this guide, you can do this by launching CakesFW from the HomeBrew Launcher)
11. Open the eShop at least once to allow it to initialize databases
19. Launch the Health and Safety Application (which is now FBI) on RedNAND
20. Navigate to `TinyFormat.cia` and press A to install
21. Press home to exit FBI, then launch TinyFormat using the home menu icon
7. Press Y to format **RedNAND**
8. Reboot back into RedNAND and complete initial setup *without* signing into your Nintendo Network ID
9. **Repeat steps 29 through 34, this is not optional (in other words, you must TinyFormat your RedNAND twice - if you do not, your device may brick when you downgrade)**
10. Remove any TWL modifications done to the device or PlaiSysUpdater will throw an error      
(if you have no idea what this is, don't worry about it; most users will not need to do this)
11. Open the eShop at least once to allow it to initialize databases
19. Launch the Health and Safety Application (which is now FBI)
20. Navigate to `PlaiSysUpdater.cia` and press A to install

##### Section II - Downgrading
26. Reboot into SysNAND, then get into the Homebrew Launcher through the entrypoint of your choice
27. Open OTPHelper, then go to "NAND Backup and Restore", then select the "EmuNAND Backup" option
28. Backup your RedNAND to `emuNAND_formatted.bin`
29. Press Select on the main menu to eject your SD card
23. Put your SD card in your computer, then copy over `emuNAND_formatted.bin` to a safe folder on your computer
24. Delete any existing `updates` folder from your SD card root that may be left over from a previous downgrade or update
25. Copy the `updates` folder from the 2.1.0 firmware zip to the root of your SD card
27. Reinsert your SD card into your 3DS then press Start and right to reboot into RedNAND
28. Open PlaiSysUpdater **on RedNAND**
29. Press X to downgrade RedNAND to 2.1.0
30. If you encounter an error at any point during the downgrade, restore your RedNAND backup from `emuNAND_formatted.bin` using OTPHelper through the Homebrew Menu on SysNAND. Afterwards, you can retry the downgrade on RedNAND, restoring from backup whenever it fails until it goes through successfully. *This downgrade process can take many many tries in some situations, just keep trying until it works*    
*If, after many tries, you still repeatedly fail, you can try following the instructions [here](https://github.com/Plailect/Guide/wiki/2.1.0-Downgrade-(Repeated-Failure))*
31. **RedNAND will be bricked by the downgrade on New 3DS (not on Old 3DS), but you will no longer be able to get into it on either since no current CFW can boot a 2.1.0 RedNAND (a black screen when you try to load RedNAND is normal)**
32. Reboot into SysNAND, then get into the Homebrew Launcher through the entrypoint of your choice
33. Open OTPHelper
33. Select "One Click Setup" and confirm. This can take a while.         
**(If this fails or gives you an error do NOT continue or you may BRICK; you should [follow this troubleshooting guide](https://github.com/Plailect/Guide/wiki/Troubleshooting#ts_otphelper_verify_fail))**
35. Cross your fingers
36. Reboot
37. If you get a black screen, boot with the SD card remove then reinsert when you see the home menu. If this fails, [follow this troubleshooting guide](https://github.com/Plailect/Guide/wiki/Troubleshooting#ts_sys_down)

##### Section III - Getting the OTP

*(On 2DS at 2.1.0, the screen being stretched is normal)*

1. Go to `http://dukesrg.github.io/2xrsa.html?arm11.bin` on your 3DS
2. OTPHelper will launch, then select the "Dump otp.bin (0x100)" option
3. Press Select on the main menu to eject your SD card
4. Put your SD card in your computer, then copy over `otp.bin` to a safe folder on your computer.		
10. Ensure that `otp.bin` is 256 bytes
11. Backup `otp.bin` to multiple locations (such as online file storage)

##### Section IV - Restoring the System
2. Copy your `sysNAND_original.bin` backup from Section I to the root of your SD card
2. Reinsert your SD card into your 3DS then press B to return to the main menu
3. Go to "NAND Backup & Restore"
4. Restore SysNAND from `sysNAND_original.bin`
5. Cross your fingers
6. Reboot!