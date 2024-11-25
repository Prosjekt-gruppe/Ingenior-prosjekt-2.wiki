# Teoretisk løsning
## Komponenter
|Komponent|Navn|Bruk|
|:---------:|:---:|:-----:|
|Motor|Generisk vibrasjons motor|Vibrasjon|
|NFC sensor|RFID Mini RC522|NFC avlesning|
|Time to flight|VL53L1X|Avstands måling|
|ESP32|ESP32-S3|MCU|

## Overordnet finksjonsdiagram
![image](https://github.com/user-attachments/assets/c294dbef-eb23-49ce-938a-6c0d3ad9677d)

## Krets diagram
![image](https://github.com/user-attachments/assets/f2be53a7-ca32-40a0-aab8-f937f95e860a)


## Tegning av sensor og motorplassering
|Symbol|Funksjon|
|-|-|
|Svart sirkel|Motor|
|Svart firekant|Avstands sensor|

![image](https://github.com/user-attachments/assets/c98a0234-d9b2-4b19-9a01-7485ced1e7c5)


# Fysisk oppbyggning av Sko

## Fargekode
<table>
<tr><th>Enkel kabler </th><th>Kabel par</th></tr>
<tr><td>

|Farge|Funksjon|
|-|-|
|Rød|5V|
|Svart|GND|
|Orange|3.3V|
|Hvit|Signal til transistor|
|Orange*|Motor 1|
|Gul|Motor 2|
|Grønn|Motor 3|
|Blå|Motor 4|
|Lilla|Motor 5|

</td><td>

|Farge|Funksjon|
|-|-|
|TBD|Avstand sensor 1|
|Svart|Avstand sensor 2|
|Orange|Avstand sensor 3|
|Hvit|NFC Avleser|

</td></tr> </table>

## Resultat
![Prototype sko](https://github.com/user-attachments/assets/e11cec77-a8a2-482b-9d2b-333411ee2dd8)