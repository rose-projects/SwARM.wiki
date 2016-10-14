# SwARM
#### Swaggy Artistic Robots Matrix
## Components

|  Nom  |  Prix  | Description | Référence fournisseur |
| -------- | ------ |---------------- |------------------------------ |
| Batterie | 1.98€ | Li-Ion 1S (3.7V) 6000mAh | [site français](https://jr-international.fr/batterie-rechargeable-18650-3,7v_18650PA_itm_french_EUR___YES.html?gclid=CjwKEAjw-Oy_BRDg4Iqok57a4kcSJADsuDK178SHd9Z6K7n_4EAE11950CDegJ4qPp-ijGJRPcUr6hoCjWXw_wcB) |
| Contrôleur | 2.90€ HT  | STM32F103C6 72MHz Cortex-M3, 10KB RAM,  32KB Flash, 48pin | [Farnell 2060890](http://fr.farnell.com/stmicroelectronics/stm32f103c6t7a/mcu-32bit-cortex-m3-72mhz-lqfp/dp/2060890) |
| Moteur | 0.69$ | Moto-réducteur 3-12V | [aliexpress](https://fr.aliexpress.com/item/1x-DC3V-6V-DC-Geared-Motor-TT-For-Robot-Smart-Car-Chassis-DIY-Anti-interference/32593375973.html?spm=2114.06010108.3.95.89hJnt&ws_ab_test=searchweb0_0,searchweb201602_1_10056_10065_10068_10055_10054_112_10069_10059_110_111_10073_10017_10072_109_10070_108_10060_10061_10052_10062_10053_10050_10051,searchweb201603_6&btsid=ff1fda5a-ce82-44a7-a678-67c5ac898d47) |
| Pont en H | 1,36€ | Pont en H double 1.5A  7V max | [Farnell 2115235] (http://fr.farnell.com/texas-instruments/drv8835dssr/driver-motor-dual-h-bridge-12son/dp/2115235) |
| LED RGB | 1.85$ for 8 | APA102 bande LED RBG 5V | [aliexpress](https://fr.aliexpress.com/item/1M-APA102-5050-full-color-led-pixel-strip-IP65-waterproof-30pcs-APA102-5050-LED-M-with/32699550360.html?isOrigTitle=true) |
| Roue codeuse | 0.21€ + 0.13€ HT | LED IR radiale + Phototransistor IR 3mm | [Farnell 2449720](http://fr.farnell.com/kingbright/km-4457f3c/ir-emitter-1-6v-940nm-thd/dp/2449720), [Farnell 1716708](http://fr.farnell.com/multicomp/oft-3301/phototransistor-3-0mm-round/dp/1716708) |
| Magnétomètre | 1.10€ | MAG3110 magnétomètre 3 axes | [Digikey](http://www.digikey.fr/product-detail/fr/freescale-semiconductor-nxp/MAG3110FCR1/MAG3110FCR1CT-ND/3524267) |
| Module RF | 19.49€ | Module DWM1000 UWB communication et localisation | [Digikey](http://www.digikey.fr/product-detail/fr/decawave-limited/DWM1000/1479-1002-1-ND/4805335) |
| IC chargeur de batterie | 0,848 € | TI BQ2057CTS : 15V input, 4.2V / 2A charge, TSSOP-8 |[Farnell](http://fr.farnell.com/texas-instruments/bq2057cts/chargeur-batterie-li-ion-pol-2a/dp/2492081) |
| Transistor IC |  0,739 €  | FZT788B  Transistor simple bipolaire (BJT), PNP, 15 V, 100 MHz, 2 W, -3 A, 500 hFE | [Farnell](http://fr.farnell.com/diodes-inc/fzt788b/transistor-pnp-boitier-sot-223/dp/9526625)
|Alimentation | | EN ATTENTE DU COURS | |
|Fusible Alimentation| | | |


### Commentaires d'Alexis

- Pour les batteries, quand on regarde les évaluations des batteries de ce même vendeur, par exemple : http://bit.ly/2e0GdgD qui sont des batteries de 9900mAh et qui en fait ne font que 1000mAh, je suis un peu inquiet !
- Comment comptez-vous faire les roues codeuses ?

### Réponses de Paul
- Pour ce qui est des roues codeuses Arnaud a pensé à faire un système ingénieux avec à base de LED infrarouge et capteur infrarouge qui permettrait de compter les pics de lumières sur le capteur (fluctuations faite par des ailettes sur un pignon de roue).