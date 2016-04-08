В этой части описывается процесс даунгрейда до 9.2.0(которая позволяла получить полный доступ к системе) при помщи утилиты PlaiSysUpdater.

В текущей версии PlaiSysUpdater'a достаточно нестабильный эксплоит, так что может понадобиться несколько запусков, чтобы он заработал. (переводчик этой статьи смог даунгрейднуться где-то с 15 раза)

Если PlaiSysUpdater отвалится в процессе даунгрейда (а такое иногда случается), то просто выключи состему. У тебя будет так называемый частичный даунгрейд. Ничего страшного, легко фиксится.

Даже если версия системы после падения показывает 9.2.0, это не значит, что это так. Нужно запустить утилиту заного и дать ей доустановить файлы. Browserhax должен работать с частичным даунгрейдом, если использовалась рекомендованная версия PlaiSysUpdater.

**Если выберешь файл не своей консоли/региона, получишь КИРПИЧ вместо консоли.**

#### Что понадобится

* The Homebrew Launcher и утилита для запуска (например menuhax)
* Последняя версия [PlaiSysUpdater](https://github.com/Plailect/PlaiSysUpdater/releases/)
* Последняя версия [EmuNAND9](https://github.com/d0k3/EmuNAND9/releases)
* Прошивка версии 9.2.0 для твоей консоли и региона:
 +    [New 3DS 9.2.0 - EUR](https://mega.nz/#!F4U32b4B!tPhl3G0HEmzg5Pd5zQ29ndf1icQqU_LBoogygSL13EY
) ([Зеркало](https://drive.google.com/open?id=0BzPfvjeuhqoDOWpMTWdybzF3TUU))    
 +    [New 3DS 9.2.0 - JAP](https://mega.nz/#!VxcF3TIK!Bm5LgFxo5V4Nepe9ZlWnx7bichE1V7p7pR_HqwimU5M
) ([Зеркало](https://drive.google.com/file/d/0BzPfvjeuhqoDU2plUWwxa2gtV0E/view?usp=sharing))    
 +    [New 3DS 9.2.0 - USA](https://mega.nz/#!gslWiIoK!SF7uFk9rzWTK6oitCDoeAdvphcCzhKWsnTAMXw7zwOU
) ([Зеркало](https://drive.google.com/file/d/0BzPfvjeuhqoDbEV2aTRjb1oxekE/view?usp=sharing))        
~    
 +    [Old 3DS or 2DS 9.2.0 - EUR](https://mega.nz/#!xh0wCRYQ!AaxVlej5jG4YPthojiI403alEtYfrkqq4FfdTy10EcU
) ([Зеркало](https://drive.google.com/file/d/0BzPfvjeuhqoDT0oxaGxPSmJ5Rlk/view?usp=sharing))    
 +    [Old 3DS or 2DS 9.2.0 - JAP](https://mega.nz/#!dxMUgTDL!sWvpVP4yWL_H66sOMG9VCJh3xMGG0_GgaX22gTpRE24
) ([Зеркало](https://drive.google.com/file/d/0BzPfvjeuhqoDNnNrXzh4UlFPNzQ/view?usp=sharing))    
 +    [Old 3DS or 2DS 9.2.0 - USA](https://mega.nz/#!VsMTFDIR!-TfpWoCcCNEky-EfWHFDb1Cf6Ob0VJL0oF01J2YD2Cs) ([Зеркало](https://drive.google.com/file/d/0BzPfvjeuhqoDRVY4YWVsMjVqTkU/view?usp=sharing))

#### Инструкции

**Если у тебя уже версия 9.2.0-20, то продолжай с 18 пункта.**

1. Скопируй диресторию `3ds` из архива с PlaiSysUpdater в корень SD карты
2. Скопируй диресторию `3ds` из архива с  EmuNAND9 в корень SD карты
2. Удали директорию `updates` с карты, если таковая имеется
3. Скопируй диресторию `updates` из архива с прошивкой версии 9.2.0 в корень SD карты
4. Извлеки карту и вставь в 3DS
5. Загрузись в Homebrew Launcher (Если седовал инструкции, то зажми крестовину вниз при запуске)
6. Открой PlaiSysUpdater
7. Если на экран не выводятся инструкции, то перезагрузись и пробуй снова(скорее всего, получится не сразу)
8. Если видишь инструкции, продолжаем
9. Нажми Y, чтобы даунгрейднуться до 9.2.0 (вот здесь я и словил ошибку 15 раз)
10. Жди и ничего не тройгай. Даже если кажется, что всё повисло
10. Если спустя секунд 30 еще висит, можешь перезагрузиться.
11. Если словил ошибку перед установкой, то перезагружайся и пробуй снова (это надолго)
12. Если словил ошибку посреди даунгрейда, то следуй инструкциям из начала треда
13. Если виснет на  "Rebooting in 10 seconds" более 10 секунд, можешь выключить преставку, держа кнопку включения
14. Если после даунгрейда чёрный экран, [читай troubleshooting guide](https://github.com/Plailect/Guide/wiki/Troubleshooting#ts_sys_down)
14. После загрузки смени тему, чтобы удалить старый браузерхакс
14. Переустанови менюхакс через browserhax и the HomeBrew Launcher (конфигурировать заново не придётся)
15. Проверь версию в настройках. Должна быть 9.2.0
16. Запусти Homebrew Launcher
17. Открой EmuNAND9 **(не всегда открывается с первого раза)**
18. Зайди в EmuNAND Manager Options, и забекапь сисНАНД, нажав на backup SysNAND и выбери `sysNAND.bin`(выбирается крестовиной)
20. Нажми клавишу Select в главном меню утилиты и извлеки SD карту
21. Вставь карту в ПК и скопируй `sysNAND.bin` в надёжное место. А лучше в несколько, так как этот файл спасёт теья от брика, если что пойдёт не так. **(Сравни размер файла с [этими](https://github.com/Plailect/Guide/wiki/NAND-Size) если не совпал, делай новый!)**
22. удали `sysNAND.bin` с карты
23. Вставь карту в консоль и нажими Start, чтобы перезгрузиться 