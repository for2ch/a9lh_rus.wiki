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
2. Скопируй `OTPHelper` из архива OTPHelper и `Decrypt9WIP` из архива Decrypt9 в директорию `/3ds/` на карте памяти
3. Скопируй `PlaiSysUpdater.cia` из архива PlaiSysUpdater, `TinyFormat.cia` из архива TinyFormat и `arm11.bin` с `arm9.bin` из архива OTPHelper в корень SD карты
4. Скопируй директорию `3DS` из архива с FBI в корень SD карты
5. Вставь SD карту в консоль, нажми клавишу Start и загрузись в RedNAND.(Если следовал 3 части гайда, то у тебя есть CakesFW)
6. **Удостоверься, что ты в РедНАНД'е (Если следовал 3 части гайда, то проверь, что на рабочем столе нет "папки" "SysNAND")**
7. Обнови **RedNAND** до последней версии через настройки (**НЕ ОТКРЫВАЙ ФАЙЛОВЫЙ МЕНЕДЖЕР ИЛИ ПЕРЕЗАГРУЗИШЬСЯ ОБРАТНО В SYSNAND**)
8. Перезагрузись в SysNAND
9. **Убедись, что WiFi включен (Что ты не вырубил его в настройках SysNAND), потому что включить его в 2.1 не сможешь**
10. Зайди в  Homebrew Launcher из SysNAND, используя хак по выбору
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
22. Забекапь EmuNAND в `emuNAND_original.bin` **(название выбирается крестовиной)**
23. перейди в "SysNAND options" с главного экрана
24. Забекапь SysNAND в `sysNAND_original.bin`
25. Нвжми клавишу Select и вставь карту памяти в свой ПК
26. Скопируй `sysNAND_original.bin` и `emuNAND_original.bin` в надёжное место, а лучше сразу в несколько **(Обязательно сверь размеры [здесь](https://github.com/Plailect/Guide/wiki/NAND-Size) если не совпадают, делай заново!)**
27. Удали `emuNAND_original.bin` и `sysNAND_original.bin` с карты
28.Вставь карту в приставку и нажми клавишу Start, чтобы перезагрузиться и войди в РедНАНД
29. Запусти eShop, чтобы инициализировать базу данных
30. Запусти Health and Safety (которая теперь FBI) в RedNAND
31. Найди `TinyFormat.cia` и нажми A, чтобы установить
32. Нажми клавигу home, чтобы выйти из FBI и запусти TinyFormat с рабочего стола
33. Нажми Y, чтобы форматнуть **RedNAND**
34. Перезайди в RedNAND и выполни первоначальную настройку *без* логина в Nintendo Network ID
35. **Повтори шаги 29-34. Это ОБЯЗАТЕЛЬНО! (другими словами, TinyFormat нужно запускать в RedNAND дважды. Иначе можешь словить брик при даунгрейде.)**
36. Удали любые модификации TWL или PlaiSysUpdater выдаст ошибку      
(Если не понимаешь, о чём речь, не переживай. Большинству пользователей это не понадобится.)
37. Запусти eShop, чтобы инициализировать базу данных
38. Запусти Health and Safety (которая теперь FBI)
39. Найди `PlaiSysUpdater.cia` и нажми A, чтобы установить

##### Section II - Downgrading
1. Reboot into SysNAND, then get into the Homebrew Launcher through the entrypoint of your choice
2. Open OTPHelper, then go to "NAND Backup and Restore", then select the "EmuNAND Backup" option
3. Backup your RedNAND to `emuNAND_formatted.bin`
4. Press Select on the main menu to eject your SD card
5. Put your SD card in your computer, then copy over `emuNAND_formatted.bin` to a safe folder on your computer
6. Delete any existing `updates` folder from your SD card root that may be left over from a previous downgrade or update
7. Copy the `updates` folder from the 2.1.0 firmware zip to the root of your SD card
8. Reinsert your SD card into your 3DS then press Start and right to reboot into RedNAND
9. Open PlaiSysUpdater **on RedNAND**
10. Press X to downgrade RedNAND to 2.1.0
11. If you encounter an error at any point during the downgrade, restore your RedNAND backup from `emuNAND_formatted.bin` using OTPHelper through the Homebrew Menu on SysNAND. Afterwards, you can retry the downgrade on RedNAND, restoring from backup whenever it fails until it goes through successfully. *This downgrade process can take many many tries in some situations, just keep trying until it works*    
*If, after many tries, you still repeatedly fail, you can try following the instructions [here](https://github.com/Plailect/Guide/wiki/2.1.0-Downgrade-(Repeated-Failure))*
12. **RedNAND will be bricked by the downgrade on New 3DS (not on Old 3DS), but you will no longer be able to get into it on either since no current CFW can boot a 2.1.0 RedNAND (a black screen when you try to load RedNAND is normal)**
13. Reboot into SysNAND, then get into the Homebrew Launcher through the entrypoint of your choice
14. Open OTPHelper
15. Select "One Click Setup" and confirm. This can take a while.         
**(If this fails or gives you an error do NOT continue or you may BRICK; you should [follow this troubleshooting guide](https://github.com/Plailect/Guide/wiki/Troubleshooting#ts_otphelper_verify_fail))**
16. Cross your fingers
17. Reboot
18. If you get a black screen, boot with the SD card remove then reinsert when you see the home menu. If this fails, [follow this troubleshooting guide](https://github.com/Plailect/Guide/wiki/Troubleshooting#ts_sys_down)

##### Section III - Getting the OTP

*(On 2DS at 2.1.0, the screen being stretched is normal)*

1. Go to `http://dukesrg.github.io/2xrsa.html?arm11.bin` on your 3DS
2. OTPHelper will launch, then select the "Dump otp.bin (0x100)" option
3. Press Select on the main menu to eject your SD card
4. Put your SD card in your computer, then copy over `otp.bin` to a safe folder on your computer.		
5. Ensure that `otp.bin` is 256 bytes
6. Backup `otp.bin` to multiple locations (such as online file storage)

##### Section IV - Restoring the System
1. Copy your `sysNAND_original.bin` backup from Section I to the root of your SD card
2. Reinsert your SD card into your 3DS then press B to return to the main menu
3. Go to "NAND Backup & Restore"
4. Restore SysNAND from `sysNAND_original.bin`
5. Cross your fingers
6. Reboot!