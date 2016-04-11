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
4. Скопируй диресторию 3ds из архива EmuNAND9  в корень SD карты
5. Скопируй диресторию `TinyFormat` из архива TinyFormat в директорию `/3ds/` SD карты
6. **Полностью скопируй содержимое SD карты, потому что в следующем шаге всё сотрётся!**
7. Вставь карту в приставку и запусти Homebrew Launcher
8. Открой EmuNAND9 **(Может потребоваться несколько попыток. Если всё равно не работает, вернись к даунгрейду и убедись, что всё прошло успешно)**
9. Выбери "Complete RedNAND setup"
10. Проигнорируй строчку о `starter.bin` и нажми A
11. Подтверди выбор и жди окончания процесса
12. Нажми клавишу Select, чтобы извлесь карту памяти
13. Вставь карту в ПК и скопируй на неё всё из 3 шага
14. Вставь карту в приставку и нажми клавишу Start, чтобы перезагрузить приставку.
15. Запусти Homebrew Launcher [менюхакс слетел, так что браузерхаксом]
16. Открой CakesFW **(возможно, не с первого раза)**
17. Перейди в "Select Patches"
18. Включи "Enable EmuNAND" и "Disable Signature Checks", после чего нажми клавишу Start
19. Выбери "Boot CFW", чтобы оказаться в RedNAND (это нужно делать каждый раз, когда хочешь оказаться в РедНАНД'е)
20. Если загрузился рабочий стол, то всё отлично, ты в РедНАНД'е
21. Перезагрузись в СисНАНД и запусти Homebrew Launcher. (Менюхакс всегда заускает его из сиснанда)
22. Открой TinyFormat
23. Нажми Y, чтобы форматнуть SysNAND (не переживай, в RedNAND'е останется копия всего)
24. Пройди первичную установку, не линкуя свой Nintendo Network ID. Чтобы небыло проблем, он должен быть только в РедНАНД'е
25. Создай на главном экране "папку" "SysNAND"
26. Выполни 1 пункт инструкции, чтобы заного установить menuhax после формата.
27. Загрузись в RedNAND и смени тему, заодно удалив из РедНАНД'а менюхакс.
28. **Если после загрузки ты видишь "папку" "SysNAND", НЕ ОБНОВЛЯЙСЯ! ПРОВЕРЬ, ЧТО НЕ ТАК!**
29. Обнови свой **RedNAND** через системные настройки (**если выйдешь из настроек или контроля данных, что окажешься в SysNAND, убедись, что ты снова запустил RedNAND перед обновлением!**)
30. Открой eShop в RedNAND для инициализации базы данных (логиниться необязательно)
31. На данный момент нужно запускать CakesFW через Homebrew Launcher чтобы зайти в RedNAND; по окончании гайда ты сможешь грузиться в CFW SysNAND по дефолту вместо SysNAND