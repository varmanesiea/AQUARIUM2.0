# AQUARIUM2.0

PoC aquarium connecté : régulation température (PID + résistance + pompe), oxygénation (bulleur), suivi web temps réel.

## Équipe

- Isham HANEEFA
- Maxime OSORIO
- Virgin RAVEENDRAN
- Sadek MADANI-FRIEDLANDER

## Matériel

- ESP32 DevKit v1
- 2x BME280 (I2C, 0x76 pour eau, 0x77 pour air)
- 1x servo moteur SG90
- 5x LEDs + résistances 220Ω
- Résistance chauffe + pompe centrifuge + bulleur (relais ou MOSFET)
- Alim 5V externe

## Brochage

| Composant | GPIO |
| --- | ---: |
| BME280 SDA | 21 |
| BME280 SCL | 22 |
| Chauffe (PWM) | 25 |
| Pompe | 26 |
| Bulleur | 27 |
| Servo | 18 |
| LED1 Système | 13 |
| LED2 Chauffe | 19 |
| LED3 Pompe | 14 |
| LED4 Bulleur | 32 |
| LED5 Alarme | 33 |

## Les 4 fonctions

- Capteur température → PID → chauffe PWM + pompe centrifuge
- Capteur + modèle Benson-Krause → calcul O2 dissous → bulleur (hystérésis)
- Envoi temps réel sur interface web (WebSocket)
- Boucle PID pour la température

## Build & flash

```sh
pio run --target uploadfs
pio run --target upload
pio device monitor
```

## Consommation

| Mode | Puissance |
| --- | ---: |
| Veille ESP32 + capteurs | 0.8 W |
| + bulleur | 3.8 W |
| + chauffe + pompe | ~15 W |
| Pic max | ~33 W |
