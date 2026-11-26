BMS_EVAL_L9965 - Popis

Harmady: hardvér, platforma a systémová vrstva

Fáza 1: oživenie (základ pre ostatných)

Konfigurácia projektu v STM32CubeMX pre H723ZG: hodiny, SPI master (režim hodín podľa datasheetu L9965T), GPIO pre chip select, FAULTN (EXTI) a riadiace piny transceivera, USART3 (ST-LINK VCP).
Zapojenie Nucleo s EVL9965T a EVL9965A, kontrola napájania a logických úrovní.
Wake-up sekvencia L9965T a L9965A a prvá komunikácia: vyčítanie identifikačného registra L9965A.
Overenie SPI signálov logickým analyzátorom (screenshoty do dokumentácie).
Výstup: funkčný základný projekt , na ktorom stavajú ostatní. Odovzdať čo najskôr, ostatní na ňom závisia.

Fáza 2: komunikácia, bezpečnosť a napájanie

Topológia a adresácia reťazca (L9965xCOM_addressing_procedure, verify_topology_status), detekcia prerušenia isoSPI, standalone vs. ring.
L9965T: FIFO, wakeup, cyklický wakeup, obsluha FAULTN cez EXTI.
Safe state: podľa alarm_level zastaviť balancovanie (API Mallyho), nahlásiť poruchu na UART. Pri L9965P nastaviť FENx (master_fenx_cfg), aktivácia pyro len ako simulácia (LED).
Power management: go_to_sleep(), prebudenie cez EXTI, watchdog (IWDG).
Hlavná slučka v main.c, ktorá spája moduly.
Výstup: app_safety.c, stabilný reťazec, funkčný safe state.
Overenie: odpojený isoSPI kábel alebo simulovaný kritický alarm vyvolá reakciu a hlásenie na UART.
Mallý – port drivera, meranie a odhad stavu

Fáza 1: port firmvéru STSW-L9965FW**

Analýza balíka: oddelenie platformovo nezávislého drivera od MCU-závislej vrstvy referenčnej implementácie pre STM32L4.
Prepis `L9965x_HAL_STM32_wrapper.c` na HAL knižnice H7: SPI prenos, chip select a riadiace piny, časovanie (ms/µs oneskorenia, timeouty). Periférie nastavuje Harmady, Mally ich používa.
Integrácia do projektu (štruktúra súborov, include cesty) a ošetrenie rozdielov L4 vs. H7 (SPI, vyššia frekvencia jadra).
Výstup: funkčný driver na H723.

Fáza 2: aplikácia nad driverom**

Modul `app_monitoring.c`: napätia 18 článkov a teploty z NTC v °C, periodické meranie z časovača.
Balancovanie (`app_balancing.c`): výber článkov podľa rozdielu napätí, start/stop.
Výstup: `app_data_t` naplnená reálnymi dátami.
Overenie: namerané hodnoty sedia s multimetrom, pri rozladenom článku sa balancovanie zapne len na ňom.

*OPTIONAL rozšírenia (podľa času, dostupného hardvéru a ďalších komplikácií)*

NTC cooldown pri balancovaní (prerušenie balancovania pri prehriatí).
Meranie prúdu cez L9965C (`L9965C_adc_config`, `get_inst_curr_meas`, `get_CC_meas`).
SoC: Coulomb counting s počiatočným odhadom z napätia naprázdno – len pri testoch na reálnych článkoch.
SoH: hrubý odhad.

Pusztai: spracovanie dát, alarmy, UART a PC aplikácia

Strana MCU

Spracovanie dát: min/max/priemer, rozdiel max–min, filter, prahy podpätia/prepätia a teploty , výpočet alarm_level (0 OK, 1 varovanie, 2 kritický) a diag_flags.
Diagnostika: open-wire , NTC ), general diag, test cez set_fault_injection.
UART protokol (ST-LINK VCP): formát správ (napätia, teploty, prúd, SoC, alarmy, stav systému), periodické odosielanie z časovača.

Strana PC

Aplikácia (napr. Python) na zobrazenie napätí a teplôt v reálnom čase a logovanie do CSV.
Oficiálne GUI od ST ponechať ako ladiaci nástroj na čítanie/zápis registrov. Vlastná aplikácia ho nenahrádza, dopĺňa ho. Ak ho chcete rozširovať, treba mať dostupné jeho zdrojáky, inak je jednoduchšie robiť vlastnú aplikáciu.
Výstup: živý prehľad článkov na PC, CSV záznamy z testov, graf z jedného testovacieho cyklu do dokumentácie.
Spoločné
app_data_t v app_layer.h dohodnúť hneď na začiatku (Mally plní meranie, Pusztai počíta alarmy, Harmady na ne reaguje).
Poradie: Harmady fáza 1 → Mally fáza 1 → paralelne Mally fáza 2, Pusztai a Harmady fáza 2 → integrácia a testy (standalone → reťazec → ring).
Mazanie z pôvodného zadania: wear-leveling logov, kalibrácia do Flash a CAN/ECU som vyradil ako nerealistické pre rozsah projektu. Môžu ísť do kapitoly "možné rozšírenia".
Názvy funkcií pochádzajú z dokumentu druhej AI, pred písaním si ich over v zdrojákoch.



Pusztai: spracovanie dát, alarmy, UART a PC aplikácia

Strana MCU

Spracovanie dát: min/max/priemer, rozdiel max–min, filter, prahy podpätia/prepätia a teploty (config_voltage_threshold, config_mask), výpočet alarm_level (0 OK, 1 varovanie, 2 kritický) a diag_flags. Alarmy s hysterézou a debounce, aby nekmitali.
Diagnostika: open-wire, NTC , general diag, test cez set_fault_injection.
Prepočet teploty z NTC pomocou Beta rovnice alebo Steinhart–Hart a overenie voči referenčnému teplomeru.
Udalostný log v RAM (kruhový buffer): časová značka, typ alarmu, hodnota. Vyčítateľný príkazom cez UART.
UART protokol (ST-LINK VCP) s rámcom: štart bajt, typ správy, dĺžka, dáta, CRC. Správy pre napätia, teploty, prúd, SoC, alarmy a stav systému. Odosielanie periodicky z časovača, ideálne cez DMA, aby neblokovalo hlavnú slučku.
Príkazy z PC na MCU: zmena prahov, ručný start/stop balancovania, reset alarmu, požiadavka na výpis udalostného logu.
Režim simulovaných dát (mock): MCU alebo PC generuje umelé napätia a teploty. Aplikáciu a protokol tak vyvíjaš bez hardvéru a bez čakania na ostatných.

Strana PC

Aplikácia  so živým zobrazením: stĺpcový graf 18 článkov, grafy teplôt, panel alarmov a stavu reťazca, indikátor balancovania na jednotlivých článkoch.
Logovanie do CSV s časovými značkami a samostatný log udalostí.
Ovládací panel: nastavenie prahov, start/stop balancovania, reset alarmu.
Kontrola spojenia: heartbeat a upozornenie pri strate dát alebo chybnom CRC.
Oficiálne GUI od ST ponechať ako ladiaci nástroj na čítanie/zápis registrov. Vlastná aplikácia ho nenahrádza, dopĺňa ho.

Testovanie a vyhodnotenie

Skripty, ktoré automaticky prejdú scenáre (odpojený vodič, zmena prahu, rozladený článok) a uložia výsledok. Z nich vznikne testovací report pre dokumentáciu.
Offline analýza v Jupyter notebooku: priebeh napätí pri nabíjaní/vybíjaní, vývoj rozptylu článkov pred a po balancovaní.
Z nameraných dát zostaviť tabuľku OCV → SoC, ktorú použije Mally pri počiatočnom odhade SoC.
Dokumentácia protokolu (tabuľka správ a formátov), aby sa dal protokol ľahko rozšíriť.

Výstup: živý prehľad a ovládanie na PC, CSV záznamy z testov, testovací report, graf z jedného testovacieho cyklu do dokumentácie.

Voliteľné rozšírenie (zatiaľ nerozhodnuté, kto a či vôbec)

Neurónová sieť na predikciu SoC/SoH

Zber trénovacích dát z logov (napätie, prúd, teplota, referenčný SoC z Coulomb countingu). Využije sa logovanie od Pusztaiho.
Trénovanie modelu offline na PC (Python, TensorFlow/Keras alebo PyTorch). Vhodná je malá sieť, napr. MLP alebo malá LSTM.
Porovnanie s klasickým odhadom (Coulomb counting + OCV): chyba v % SoC, v grafe a v tabuľke.
Nasadenie buď na PC (jednoduchšie, model beží v aplikácii), alebo na MCU cez X-CUBE-AI alebo TFLite Micro. H723 (Cortex-M7, 550 MHz) malú sieť zvládne.
Riziká: SoC je realizovateľné, pretože referenciu dáva Coulomb counting. SoH je problém, lebo na jeho trénovanie treba desiatky až stovky cyklov. To sa v rámci projektu nestihne, takže SoH by bol skôr ukážka princípu alebo by sa použili verejné datasety (napr. NASA alebo CALCE) len na demonštráciu. Sieť potrebuje dostatok kvalitných dát, takže závisí od toho, koľko testovacích cyklov na reálnej batérii stihnete.
