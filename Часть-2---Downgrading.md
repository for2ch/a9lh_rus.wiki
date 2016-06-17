**Все** версии sysUpdater, а *не только* PlaiSysUpdater, имеют *очень* низкий шанс "софтбрика" при перезагрузке после даунгрейда. После этого приставка загрузится в [экран ошибки Нинтендо](https://www.3dbrew.org/wiki/ErrDisp), рекомендуя пользователю выключить устройство.


Причина неизвестна, но это можно предотвратить, форматнув приставку *до* даунгрейда. Это часто случается на системах программы "Ambassador" и на приставках с установленными DSiWare.

Если вы словили эту ошибку, то *единственный* способ убрать её это войти в безопасный режим (A + R + L + крестовина вверх) и обновиться до последней актуальной версии. 

На момент написания гайда последняя версия (11.0.0) полностью заблокировала возможность софтверного даунгрейда и, соответственно, придётся даунгрейдится с [хардмодом](https://github.com/Plailect/Guide/wiki/Hardmod-Downgrade).

---

*If you encounter this error and cannot use recovery mode, you can edit the connection settings as long as the 3DS completely fails to connect to any access point (such as if the point being out of range).*

*Если словил ошибку и не можешь зайти в режим восстановления, можешь попробовать изменить настройки соедидения с сетью интернет, если 3DS не может подключиться ни к одной из известных ей сетей*

This version of PlaiSysUpdater (which is compatible with >9.2.0 systems) uses an unstable exploit, and because of this it may take many tries just to load the button prompts.

В текущей версии PlaiSysUpdater'a достаточно нестабильный эксплоит, так что может понадобиться несколько запусков, чтобы он заработал. (переводчик этой статьи смог даунгрейднуться где-то с 15 раза)

If PlaiSysUpdater crashes at any point during the downgrade (which can happen occasionally), you can power off the system by holding the power button. You will be left with what's called a "partial downgrade" or "partial", which is recoverable.

Если PlaiSysUpdater отвалится в процессе даунгрейда (а такое иногда случается), то просто выключи состему. У тебя будет так называемый частичный даунгрейд. Ничего страшного, легко фиксится.

Although a partially downgraded system may show 9.2.0 as the system version, you are not done. You must restart from the beginning and downgrade a second time to install any files that were not installed. Browserhax will work for partial downgrades as long as you are using the recommended version of PlaiSysUpdater.

Даже если версия системы после падения показывает 9.2.0, это не значит, что это так. Нужно запустить утилиту заного и дать ей доустановить файлы. Browserhax должен работать с частичным даунгрейдом, если использовалась рекомендованная версия PlaiSysUpdater.

**Если выберешь файл не своей консоли/региона, получишь КИРПИЧ вместо консоли.**

**Если у тебя версия 11.0.0, то придётся использовать даунгрейд.**

#### Обзор шагов

У 3DS два процессора, arm9 и arm11. arm11 запускает игры и взаимодействует с пользовательскими приложениями, в то время как arm9 занят основными функциями безопасности, такими как криптография и проыерка подписей.

Получая достпук к Homebrew Launcher, мы учпешно преодолели внешний уровень [системы безопасности 3DS](https://smealum.github.io/3ds/32c3/#/19), юзерленду arm11. Это 
значит, что мы имеем такой же доступ, как и любое приложение.

Последний эксплоит arm9, который работал без дополнительного ПО или модификаций приставки был пофикшен в версии 9.3.0. А значит нам придётся задаунгрейдить консоль до версии ниже 9.3.0, чтобы получить полный доступ и установить arm9loaderhax.

Таким образом мы используем эксплоит arm11 ["svchax"](https://github.com/aliaspider/svchax), который позволяет нам устанавливать и удалять системные утилиты и части ОС. Мы удалим существующие версии системных компонент и заменим их более старыми, получив доступ к пофикшенным эксплоитам.

Для более детального обзора системы безопасности 3DS, прочтите [этот пост](http://yifan.lu/2016/04/06/the-3ds-cryptosystem/) написанный[yifanlu](https://github.com/yifanlu/).


#### Что понадобится

* The Homebrew Launcher и утилита для запуска (например menuhax)
* Последняя версия [PlaiSysUpdater](https://github.com/Plailect/PlaiSysUpdater/releases/)
* Последняя версия [EmuNAND9](https://github.com/d0k3/EmuNAND9/releases)
* Прошивка версии 9.2.0 для твоей консоли и региона:
 +    [New 3DS 9.2.0 - EUR](https://mega.nz/#!F4U32b4B!tPhl3G0HEmzg5Pd5zQ29ndf1icQqU_LBoogygSL13EY
) ([Mirror](https://drive.google.com/open?id=0BzPfvjeuhqoDOWpMTWdybzF3TUU))    
 +    [New 3DS 9.2.0 - JAP](https://mega.nz/#!VxcF3TIK!Bm5LgFxo5V4Nepe9ZlWnx7bichE1V7p7pR_HqwimU5M
) ([Mirror](https://drive.google.com/file/d/0BzPfvjeuhqoDU2plUWwxa2gtV0E/view?usp=sharing))    
 +    [New 3DS 9.2.0 - USA](https://mega.nz/#!gslWiIoK!SF7uFk9rzWTK6oitCDoeAdvphcCzhKWsnTAMXw7zwOU
) ([Mirror](https://drive.google.com/file/d/0BzPfvjeuhqoDbEV2aTRjb1oxekE/view?usp=sharing))        
~    
 +    [Old 3DS or 2DS 9.2.0 - EUR](https://mega.nz/#!xh0wCRYQ!AaxVlej5jG4YPthojiI403alEtYfrkqq4FfdTy10EcU
) ([Mirror](https://drive.google.com/file/d/0BzPfvjeuhqoDT0oxaGxPSmJ5Rlk/view?usp=sharing))    
 +    [Old 3DS or 2DS 9.2.0 - JAP](https://mega.nz/#!dxMUgTDL!sWvpVP4yWL_H66sOMG9VCJh3xMGG0_GgaX22gTpRE24
) ([Mirror](https://drive.google.com/file/d/0BzPfvjeuhqoDNnNrXzh4UlFPNzQ/view?usp=sharing))    
 +    [Old 3DS or 2DS 9.2.0 - USA](https://mega.nz/#!VsMTFDIR!-TfpWoCcCNEky-EfWHFDb1Cf6Ob0VJL0oF01J2YD2Cs) ([Mirror](https://drive.google.com/file/d/0BzPfvjeuhqoDRVY4YWVsMjVqTkU/view?usp=sharing))

#### Инструкции

**Если у тебя уже версия 9.2.0-20, то продолжай с 22 пункта.**

1. **Самое время воспользоваться [save manager](https://github.com/meladroit/svdt/releases) чтобы забекапить все важные сейвы (на случай, если что-то пойдёт не так)**
2. Скопируй диресторию `3ds` из архива с PlaiSysUpdater в корень SD карты
3. Скопируй диресторию `3ds` из архива с  EmuNAND9 в корень SD карты
4. Удали директорию `updates` с карты, если таковая имеется
5. Скопируй диресторию `updates` из архива с прошивкой версии 9.2.0 в корень SD карты
6. Извлеки карту и вставь в 3DS
7. Загрузись в Homebrew Launcher (Если седовал инструкции, то зажми крестовину вниз при запуске)
**Если ты используешь supermysterychunkhax или smashbroshax для входа, то нужно открыть любой хоумбрю (например menuhax_manager) и закрыть его, чтобы вернуться в Homebrew Launcher (это почистит память). В противном случае, svchax не загрузится.**
8. Открой PlaiSysUpdater
9. Если на экран не выводятся инструкции, то перезагрузись и пробуй снова(скорее всего, получится не сразу)
10. Если видишь инструкции, продолжаем
11. Нажми Y, чтобы даунгрейднуться до 9.2.0 (вот здесь я и словил ошибку 15 раз)
12. Если повисло на "HAX INIT", выключи консоль, зажав кнопку велючения и пробуй снова (возможно, понадобится несколько попыток)
13. Жди и ничего не тройгай. Даже если кажется, что всё повисло
14. Если спустя секунд 30 еще висит, можешь перезагрузиться и попробовать снова.
15. Если словил ошибку перед установкой, то перезагружайся и пробуй снова (это надолго)
16. Если словил ошибку посреди даунгрейда, то следуй инструкциям из начала треда (про частичный даунгрейд)
17. Если виснет на  "Rebooting in 10 seconds" более 10 секунд, можешь выключить приставку, держа кнопку включения
18. Если после даунгрейда чёрный экран, [читай устранение неполадок](https://github.com/Plailect/Guide/wiki/Troubleshooting#ts_sys_down)
19. После загрузки смени тему, чтобы удалить старый браузерхакс
20. Переустанови менюхакс через browserhax и the HomeBrew Launcher (конфигурировать заново не придётся)
21. Проверь версию в настройках. Должна быть 9.2.0
22. Запусти Homebrew Launcher
23. Открой EmuNAND9 **(не всегда открывается с первого раза)**
24. Зайди в EmuNAND Manager Options, и забекапь сисНАНД, нажав на backup SysNAND и выбери `sysNAND.bin`(выбирается крестовиной)
25. Нажми клавишу Select в главном меню утилиты и извлеки SD карту
26. Вставь карту в ПК и скопируй `sysNAND.bin` в надёжное место. А лучше в несколько, так как этот файл спасёт теья от брика, если что пойдёт не так. **(Сравни размер файла с [этими](https://github.com/for2ch/a9lh_rus/wiki/Размер-NAND'а) если не совпал, делай новый!)**
27. Удали `sysNAND.bin` и `sysNAND.bin.sha` с карты памяти после того как скопировал
28. Вставь карту в консоль и нажими Start, чтобы перезгрузиться 
