##[AGE (a9lh guide enhancement)](http://bob.me.tz/age/)

[Pour visiter ce tutoriel en franГ§ais, cliquez ici (traduit par Ginkyway).](https://github.com/Ginkyway/Guide/wiki/Accueil)    
[Para visitar este tutorial en EspaГ±ol, pulsa aquГ­ (traducido por egarrote).](http://www.elotrolado.net/hilo_mega-tuto-instalar-arm9loaderhax-y-AuReiNand_2162112)    
[Para visitar este tutorial em portuguГЄs, clique aqui (traduzido por HenryLeon e asaver).](https://github.com/HenryLeonheart/Guide_Portuguese/wiki)    
[~~Para visitar este tutorial em PortuguГЄs Brasileiro, clique aqui (traduzido por Haagenti).~~](https://github.com/Haagenti/Guide-pt_BR/wiki)    
[FГјr den Deutschen Guide klickt hier (Гњbersetzt von Konsolenumbau.Expert).](https://github.com/KonsoleHL/Guide/wiki)    
[如需查看本教程的中文版，请点击这里（由majia67翻译](
https://github.com/majia67/3DS-ARM9LoaderHax-Guide/wiki/)

**The crossed out translations are out of date and include instructions that, if followed, will BRICK your device!**

**Перечёркнутые переводы устарели и приведут к БРИКУ, если следовать им**

#### Перед началом настоятельно рекомендуется прочитать все вводные страницы

**Прежде чем приступить, стоит осознавать, на что идёшь, взламывая 3DS. При КАЖДОЙ модификации консоли есть шанс НЕОБРАТИМОГО брика. Он крайне мал, но возможен, так что следуй ВСЕМ указаниям ДОСКАНАЛЬНО.**

Данная инструкция описывает все шаги, необходимые для установки на чистую консоль CFW с arm9loaderhax. (Это предоставит почти неограчиненный контроль над устройством. Например, можно будет устанавливать софт прямо из основного меню).

**Иногда люди ошибаются в названии своего девайса. По [этой ссылке](https://github.com/Plailect/Guide/wiki/Device-Info) можно посмотреть на внешний вид различных типов 3DS.**

Инструкция подходит для New 3DS, Old 3DS, в 2DS в EUR, JPN, и USA  регионах версии до 11.0.0 включительно.

Данный гайд использует arm9loaderhax, так как это наиболее совершенный и современный способ запуска CFW, дающий практически полный контроль над приставкой прямо с момента запуска. BootMii для Нинтендо Wii работает похожим образом. У данного метода достаточно много неоспоримых плюсов, а потому использовать рекоммендуется именно его. (При апдейте до 9.2 используется rxTools, так как он поддерживает очень старые версии прошивки)

По ходу данной инструкции мы получим способ запуска HomeBrew Launcher, выполним даунгрейд до версии 9.2.0 и вернём эксплоит ARM9. Выполним даунгрейд до версии 2.1.0, чтобы извлечь уникальную для консоли OTP и установить arm9loaderhax + Luma3DS, чтобы получить постоянный homebrew в SysNAND и настоящий CFW.

**Если всё пройдёт гладко, то информация утрачена не будет. (Игры, NNID, сохранения и прочее останутся).**

Приставки из Китая, Кореи и Тайваня изначально поставлялись с версией 4.X, когда OTP заблокировали, так что их *нельзя* даунгрейднуть для установки arm9loaderhax.

Большая часть этого гайда посвещена дампам NAND и даунгрейдам, так что весь процесс займёт *несколько часов* ввиду относительно медленного процессора 3DS.

Регионы C, K и T можно временно сменить на U, E или J, но это за рамками этой инструкции.

Данный мануал был написан Pailuct'ом, а процесс и необходимое ПО разработано ребятами с [#Cakey on Freenode](http://webchat.freenode.net/?channels=%23Cakey). Для полного списка загляни в раздел с упоминаниями. Без них этой странички бы не было.

Sha256Sum | Zip File
:---: | :---:
<sub>5736ec8d40303b549f11c06b3811817531e17646a91ee2bb0d94afff69cf3a4e</sub> | <sub>2.1.0E(Full).zip</sub>
<sub>95520c64f3b42a13b8bf266b86edbef9e3ec5e32643ebb6c97f846c2a2647980</sub> | <sub>2.1.0J(Full).zip</sub>
<sub>919e4423a45e019b1984ca7da341ac39282e7992fae62ea37d385b37a8ac621f</sub> | <sub>2.1.0U(Full).zip</sub>
<sub>e7fbaf4ee01b81a3c2297028ef3fddc002f6933bfd20c2453bc6137bda89e5fd</sub> | <sub>9.2.0-20E(Full)_n3DS.zip</sub>
<sub>79407686741732f90db30cd591254f1c591df2dbd9787be78a03b1aceef9f2fe</sub> | <sub>9.2.0-20E(Full).zip</sub>
<sub>9ba7bc4eeab39b484e710d7ad05bfeae3b143812d85bbe128f283a79aa1ba80b</sub> | <sub>9.2.0-20J(Full)_n3DS.zip</sub>
<sub>14c74b462f2db9ba0bdcf1060bfd89345ac9cf863a35092baadd503d6040b837</sub> | <sub>9.2.0-20J(Full).zip</sub>
<sub>38ea53d81763408178d796492d6397cfc1eae422a8a2a4b1270678e1ab30043c</sub> | <sub>9.2.0-20U(Full)_n3DS.zip</sub>
<sub>ff6e7ced330120cdc34cba4536e4ec6609653234d5414f2a727263dfabfe46a3</sub> | <sub>9.2.0-20U(Full).zip</sub>
