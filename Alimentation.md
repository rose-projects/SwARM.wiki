# SwARM
#### Swaggy Artistic Robots Matrix.

## Alimentation

### Source
Batterie Li-Ion 1 élément 2050mAh, décharge 2A max., charge 1A max.
([Farnell 2401856](http://fr.farnell.com/bak/103456a-1s-3m/batterie-lithium-ion-3-7v-2050/dp/2401856))

### Rail 3,3V

|élément|Imax (mA)|
|-------|----|
| MCU STM32F302 | 100 (48 @72MHz + I/O source/sink) |
| Module Decawave DWM1000 | 64 |
| 2x roue codeuse | 4 (total) |
| IMU MPU-9250 | 3.7 |
| Pont-en-H DRV8835DSSR | 2 |
| LED IR | 100 |
| **TOTAL** | **273.7** |

### Rail 5V

|élément|Imax (mA)|
|-------|----|
| 2x Moteurs |300 (chaque) => 600 |
| 8x LED RGB APA102 | 55 (chaque) => 440 |
| **TOTAL** | **1040** |

### Proposition de structure

Compte-tenu des tensions requises, l'architecture suivante sera la plus efficace : 

* Régulateur buck-boost entre la batterie et le rail 3.3V
* Régulateur boost entre la batterie et le rail 5V