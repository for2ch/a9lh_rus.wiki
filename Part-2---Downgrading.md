В этой части описывается процесс даунгрейда до 9.2.0(которая позволяла получить полный доступ к системе) при помщи утилиты PlaiSysUpdater.

В текущей версии PlaiSysUpdater'a достаточно нестабильный эксплоит, так что может понадобиться несколько запусков, чтобы он заработал. (переводчик этой статьи смог даунгрейднуться где-то с 15 раза)

Если PlaiSysUpdater отвалится в процессе даунгрейда (а такое иногда случается), то просто выключи состему. У тебя будет так называемый частичный даунгрейд. Ничего страшного, легко фиксится.

Даже если версия системы после падения показывает 9.2.0, это не значит, что это так. Нужно запустить утилиту заного и дать ей доустановить файлы. Browserhax должен работать с частичным даунгрейдом, если использовалась рекомендованная версия PlaiSysUpdater.

**Если выберешь файл не свой консоли/региона, получишь КИРПИЧ вместо консоли.**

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

1. Copy and merge the `3ds` folder from the PlaiSysUpdater zip to root of your SD card
2. Copy and merge the `3ds` folder from the EmuNAND9 zip to root of your SD card
2. Delete any existing `updates` folder from your SD card if there is one
3. Copy the `updates` folder from the 9.2.0 firmware zip to the root of your SD card
4. Eject your SD card and put it back in your 3DS
5. Boot into the Homebrew Launcher (if you followed the previous part, you can do this by holding D-Pad down on boot)
6. Open PlaiSysUpdater
7. If you do not see the button prompts, power off your 3DS by holding the power button and try again (this can take many tries)
8. If you see button prompts, proceed
9. Press Y to downgrade to 9.2.0
10. Wait; do not touch anything even if it appears to freeze
10. If, after around 30 seconds, it is still frozen, it is safe to power off and try again
11. If you get an error before installation, power off your 3DS by holding the power button and try again (this can take many tries)
12. If you get an error in the middle of installation, follow the instructions in the beginning for partial downgrades
13. If you freeze on the "Rebooting in 10 seconds" line for longer than 10 seconds, it is safe to power off your 3DS by holding the power button
14. If you get a black screen after downgrading, [follow this troubleshooting guide](https://github.com/Plailect/Guide/wiki/Troubleshooting#ts_sys_down)
14. When you have booted, change your theme to anything else, then change it back to remove the old menuhax version
14. Reinstall menuhax using browserhax and the HomeBrew Launcher (you do not need to reconfigure, just press install in menuhax_manager)
15. Check the system settings, you should be on 9.2.0
16. Launch the Homebrew Launcher using the entrypoint of your choice (such as menuhax)
17. Open EmuNAND9 **(This can sometimes take a few tries)**
18. Go to EmuNAND Manager Options, then backup SysNAND to `sysNAND.bin`
20. Press Select on the main menu to eject your SD card
21. Put your SD card in your computer, then copy `sysNAND.bin` to a safe location; make backups in multiple locations; this backup will save you from a brick if anything goes wrong in the future **(Your backup should match one of the sizes on [this](https://github.com/Plailect/Guide/wiki/NAND-Size) page; if it does not, you should delete it and make a new one!)**
22. You can delete `sysNAND.bin` from your SD card after copying it
23. Reinsert your SD card into your 3DS, then press Start to reboot⏎   