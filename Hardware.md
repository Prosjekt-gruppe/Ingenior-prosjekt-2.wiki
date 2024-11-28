# Teoretisk løsning
## Komponenter
|Komponent|Navn|Bruk|
|:---------:|:---:|:-----:|
|Motor|Generisk vibrasjons motor|Vibrasjon|
|NFC sensor|RFID Mini RC522|NFC avlesning|
|Time to flight|VL53L1X|Avstands måling|
|ESP32|ESP32-S3|MCU|

## Overordnet funksjonsdiagram
![image](https://github.com/user-attachments/assets/c294dbef-eb23-49ce-938a-6c0d3ad9677d)

## Krets diagram
![image](https://github.com/user-attachments/assets/f2be53a7-ca32-40a0-aab8-f937f95e860a)


## Tegning av sensor og motorplassering
|Symbol|Funksjon|
|-|-|
|Svart sirkel|Motor|
|Svart firekant|Avstands sensor|

![image](https://github.com/user-attachments/assets/02f11797-0a99-4190-9747-f067445e513e)


# Fysisk oppbyggning av Sko

## Fargekode
<table>
<tr><th>Enkel kabler </th><th>Kabel par</th></tr>
<tr><td>

|Farge|Funksjon|Pin|
|-|-|-|
|Rød|5V||
|Svart|GND||
|Orange|3.3V||
|Hvit|Signal til transistor||
|Orange*|Motor 1|3|
|Gul|Motor 2|4|
|Grønn|Motor 3|5|
|Blå|Motor 4|6|
|Lilla|Motor 5|7|

</td><td>

|Farge|Funksjon|Pin|
|-|-|-|
|TBD|Avstand sensor 1|SDA 8, SCL  9|
|Svart|Avstand sensor 2|SDA 10, SCL  11|
|Orange|Avstand sensor 3|SDA 12, SCL  13|
|Hvit|NFC Avleser||

</td></tr> </table>

## Resultat
![Prototype sko](https://github.com/user-attachments/assets/e11cec77-a8a2-482b-9d2b-333411ee2dd8)