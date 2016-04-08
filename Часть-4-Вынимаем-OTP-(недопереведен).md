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

1. **Right now is a good time to use a [save manager](https://github.com/meladroit/svdt/releases) to backup any saves you care about (do steps 10 - 18 then install the [hblauncher_loader](https://github.com/yellows8/hblauncher_loader/releases) CIA)**
1. Copy both the `OTPHelper` folder from the OTPHelper zip and the `Decrypt9WIP` folder from the Decrypt9 zip to the `/3ds/` folder on your SD card
2. Copy `PlaiSysUpdater.cia` from the PlaiSysUpdater zip, `TinyFormat.cia` from the TinyFormat zip, and `arm11.bin` and `arm9.bin` from the OTPHelper zip to the root of your SD card
3. Copy and merge the `3DS` folder from the FBI zip to the root of your SD card
18. Reinsert your SD card into your 3DS, press Start, then boot your 3DS into RedNAND using any CFW (if you followed Part 3 of this guide, you can do this by launching CakesFW from the HomeBrew Launcher)
11. **MAKE SURE YOU ARE IN RedNAND (IF YOU FOLLOWED PART 3, MAKE SURE THAT YOU DO NOT SEE THE SYSNAND FOLDER)**
10. Update your **RedNAND** to the latest version using system settings if it is not already (**DO NOT ENTER DATA MANAGEMENT OR EXIT SYSTEM SETTINGS AS THIS WILL REBOOT YOU INTO SYSNAND**)
12. Reboot into SysNAND
3. **Make sure your WiFi is on (it has not been disabled from the SysNAND home menu settings), you will not be able to toggle it in 2.1**
2. Get into the Homebrew Launcher on SysNAND through the entrypoint of your choice
11. Open Decrypt9 **(This can sometimes take a few tries)**, then go to "EmuNAND Options", then select the "Health & Safety Dump" option to dump Health & Safety to `hs.app` **(you can use Up and Down / Left and Right to change the name)**
12. Press Select to eject your SD card, then put it in your computer
13. Extract Universal Inject Generater, then copy both `hs.app` from your SD card and `FBI.cia` from the FBI zip to the `input` folder
14. Double click `go.bat` *(or  execute `go.sh`with Terminal on Linux / Mac)*
15. Copy `FBI_inject_with_banner.app` to the root of your SD card and reinsert your SD card into your 3DS
16. Press B on Decrypt9, then go to "EmuNAND Options" and select the "Health & Safety Inject" option
17. Press down once to select `FBI_inject_with_banner.app`, then press A to inject
18. Go to the main menu, then press Start to reboot
19. Get into the Homebrew Launcher on SysNAND through the entrypoint of your choice
20. Open OTPHelper
21. Go to "NAND Backup & Restore"
19. Backup EmuNAND to `emuNAND_original.bin` **(you can use Up and Down / Left and Right to change the name)**
19. Go to the SysNAND options menu on the main menu
29. Backup SysNAND to `sysNAND_original.bin`
7. Press Select on the main menu to eject your SD card
8. Put your SD card in your computer, then copy over `sysNAND_original.bin` and `emuNAND_original.bin` to a safe folder on your computer, you will need them later **(Your backups should match one of the sizes on [this](https://github.com/Plailect/Guide/wiki/NAND-Size) page; if they do not, you should delete them and make new ones!)**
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