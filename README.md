# BMS_EVAL_L9965 – rozdelenie práce

## Harmady – hardvér, platforma a systémová vrstva

### Fáza 1: oživenie

- Projekt v STM32CubeMX pre H723ZG: hodiny, SPI master (režim hodín podľa datasheetu L9965T), GPIO pre chip select a riadiace piny transceivera, FAULTN cez EXTI, USART3 (ST-LINK VCP).
- Zapojenie Nucleo s EVL9965T a EVL9965A, kontrola napájania a logických úrovní.
- Wake-up sekvencia a prvá komunikácia: vyčítanie identifikačného registra L9965A.
- Overenie SPI signálov logickým analyzátorom.
- **Výstup:** základný projekt, na ktorom stavajú ostatné časti.

### Fáza 2: komunikácia, bezpečnosť a napájanie

- Adresácia a kontrola reťazca (`L9965xCOM_addressing_procedure`, `verify_topology_status`), detekcia prerušenia VIF linky.
- Obsluha L9965T: wake-up, cyklický wake-up, spracovanie FAULTN cez EXTI.
- Safe state: pri kritickom alarme zastaviť balancovanie a nahlásiť poruchu cez UART.
- Watchdog (IWDG), režim spánku a prebudenie cez EXTI.
- Hlavná slučka v `main.c`, ktorá spája jednotlivé moduly.
- **Výstup:** `app_safety.c`, stabilná komunikácia, funkčný safe state.
- **Overenie:** odpojený kábel alebo simulovaný kritický alarm vyvolá reakciu a hlásenie cez UART.

### OPTIONAL

- Ring topológia (redundantná komunikácia z oboch strán reťazca).
- L9965P: nastavenie FENx (`master_fenx_cfg`), aktivácia pyropoistky simulovaná LED.

## Mally – port drivera, meranie a balancovanie

### Fáza 1: port firmvéru STSW-L9965FW

- Analýza balíka: oddelenie drivera od MCU vrstvy referenčnej implementácie pre STM32L4.
- Prepis `L9965x_HAL_STM32_wrapper.c` na HAL knižnice H7: SPI prenos, chip select a riadiace piny, časovanie (ms/µs oneskorenia, timeouty).
- Integrácia do projektu (štruktúra súborov, include cesty) a ošetrenie rozdielov medzi L4 a H7 (SPI periféria, vyššia frekvencia jadra).
- **Výstup:** funkčný prepis drivera na H723.

### Fáza 2: aplikácia nad driverom

- Modul `app_monitoring.c`: napätia 18 článkov a teploty z NTC v °C, periodické meranie z časovača.
- Modul `app_balancing.c`: výber článkov podľa rozdielu napätí, start/stop balancovania.
- **Výstup:** `app_data_t` naplnená reálnymi dátami.
- **Overenie:** namerané hodnoty sedia s multimetrom, pri rozladenom článku sa balancovanie zapne len na ňom.

### OPTIONAL

- Prerušenie balancovania pri prehriatí (NTC cooldown)
- Meranie prúdu cez L9965C (`L9965C_adc_config`, `get_inst_curr_meas`, `get_CC_meas`)
- SoC: Coulomb counting s počiatočným odhadom z napätia naprázdno (pri testoch na reálnych článkoch)
- SoH: hrubý odhad

## Pusztai – spracovanie dát, alarmy a PC aplikácia

### Strana MCU

- Spracovanie dát: min/max/priemer, rozdiel max–min, filtrovanie.
- Alarmy: prahy podpätia, prepätia a teploty (`config_voltage_threshold`), úroveň alarmu (0 OK, 1 varovanie, 2 kritický) s hysterézou, aby nekmitala.
- Diagnostika: open-wire, NTC, test pomocou `set_fault_injection`.
- UART protokol (ST-LINK VCP): rámec so štart bajtom, typom správy, dĺžkou, dátami a CRC, periodické odosielanie z časovača.
- Príkazy z PC: zmena prahov, reset alarmu, ručný start/stop balancovania.

### Strana PC

- Aplikácia v Pythone: živé zobrazenie napätí 18 článkov, teplôt, alarmov a stavu balancovania.
- Logovanie do CSV s časovými značkami.
- Oficiálne GUI od ST slúži ako doplnkový nástroj na čítanie a zápis registrov.
- **Výstup:** živý prehľad a ovládanie na PC, CSV záznamy z testov.
- **Overenie:** zmena prahu z PC a simulovaná porucha sa prejavia v aplikácii aj v logu.

### OPTIONAL

- Odosielanie cez UART pomocou DMA.
- Udalostný log v RAM (kruhový buffer) vyčítateľný príkazom z PC.
- Režim simulovaných dát na vývoj aplikácie bez hardvéru.
- Testovacie skripty pre scenáre (odpojený vodič, zmena prahu, rozladený článok) a testovací report.
- Tabuľka OCV → SoC z nameraných dát na reálnych článkoch.

## Spoločné ulohy

- Štruktúra `app_data_t` v `app_layer.h` sa dohodne na začiatku: meranie ju plní, spracovanie dát z nej vyhodnocuje alarmy a systémová vrstva na alarmy reaguje.
- Postup: oživenie → port drivera → paralelne aplikačné moduly, spracovanie dát a systémová vrstva → integrácia a testy (jeden čip → reťazec).
- Mimo rozsahu projektu: wear-leveling logov, ukladanie kalibrácie do Flash, CAN komunikácia s ECU.

## Možné rozšírenie: neurónová sieť na odhad SoC

- Trénovacie dáta z logov (napätie, prúd, teplota, referenčný SoC z Coulomb countingu).
- Malá sieť (MLP alebo LSTM) trénovaná offline v Pythone.
- Porovnanie s klasickým odhadom (Coulomb counting + OCV): chyba v % SoC.
- Nasadenie na PC alebo na MCU cez X-CUBE-AI.
- Odhad SoH by vyžadoval desiatky až stovky cyklov, takže by išlo len o ukážku princípu na verejných datasetoch (napr. NASA, CALCE).
