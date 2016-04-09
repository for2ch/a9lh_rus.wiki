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

##### Секция II - Даунгрейд
1. Перезагрузись в SysNAND, и зайди в Homebrew Launcher
2. Открой OTPHelper, перейди в "NAND Backup and Restore", и выбери "EmuNAND Backup"
3. Забекапь RedNAND в `emuNAND_formatted.bin`
4. Нажми клавишу Select и вынь карту памяти
5. Вставь SD карту в ПК, и скопируй `emuNAND_formatted.bin` в надёжное место.
6. Удали деректорию `updates`, если таковая имеется
7. Скопируй директорию `updates` из архива с прошивкой версии 2.1.0 в корень SD карты
8. Вставь карту в консоль и зажми клавиши Start и "вправо" на крестовине, чтобы перезагрузиться в RedNAND
9. Открой PlaiSysUpdater **в RedNAND**
10. Нажми X, чтобы сдаунгрейдить RedNAND до версии 2.1.0
11. Если в любом месте происходят ошибки, восстанови RedNAND из бекапа `emuNAND_formatted.bin`, используя OTPHelper через Homebrew Menu в SysNAND'е. Затем снова пробуй даунгрейд RedNAND. Повторяй, аока не получится. *Может понадобиться много попыток, представь, что это дарксоулс. Пробуй, пока не получится.*    
*Если не плучается много раз подряд, то попробуй эту [инструкцию](https://github.com/Plailect/Guide/wiki/2.1.0-Downgrade-(Repeated-Failure))*
12. **После успешного даунгрейда RedNAND ньюшки будет брикнут (на старой всё норм), но это нормально.**
13. Перезагрузись в  SysNAND, и запусти Homebrew Launcher
14. Открой OTPHelper
15. Выбери "One Click Setup" и подтверди выбор. Может занять некоторое время.         
**(Если выпадает ошибка, ОСТАНОВИСЬ! Или можешь словить брик; Следуй [этой инструкции по troubleshooting guide](https://github.com/Plailect/Guide/wiki/Troubleshooting#ts_otphelper_verify_fail))**
16. Молись
17. Перезагружайся
18. Если видишь чёрный экран, то попробуй загрузиться без карты. Вставишь её, когда увидишь рабочий стол. Можешь попробовать загрузиться с ней до чёрного экрана, потом вынуть её и вставить, когда появится рабочий стол. Если не помогло, то [иди в troubleshooting guide](https://github.com/Plailect/Guide/wiki/Troubleshooting#ts_sys_down)

##### Секция III - Достаём OTP

*(Растянутый экран на 2DS это норма)*

1. Зайди на `http://dukesrg.github.io/2xrsa.html?arm11.bin` с консоли
2. Запустится OTPHelper, где надо выбрать "Dump otp.bin (0x100)"
3. Нажми клавишу Select и вынь SD карту
4. Вставь карту памяти в ПК и скопируй `otp.bin` в сохранное место, а лучше парочку.		
5. Убедись, что `otp.bin` весит 256 bytes
6. Забекапь `otp.bin` в несколько мест (например, в облако)

##### Секция IV - Восстанавливаем систему
1. Скопируй `sysNAND_original.bin`, полученный в Секции I в корень карты памяти
2. Вставь карту в консоль и нажми B, чтобы вернуться в главное меню
3. Перейди в "NAND Backup & Restore"
4. Восстанови SysNAND из`sysNAND_original.bin`
5. Молись
6. Перезагружайся!