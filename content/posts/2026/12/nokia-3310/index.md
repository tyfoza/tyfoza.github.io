---
title: "Nokia 3310"
date: 2026-12-02T00:43:12+01:00
cover:
    image: "adapter1.webp"
tags: ["Bastlení"]
draft: false
---

{{< youtube AebqB6SvT4w >}}

Věc, kterou jsem dělal naposledy před čtvrt stoletím. Úkol zněl jasně: Nahrát do telefonu Nokia 3310 alternativní startovací obrázek a jiné logo operátora. 
Procesor telefonu má logickou jedničku na úrovni 2.8 voltů. Je nezbytné použít TTL USB převodník 3.3V (CP2102). 

Se starou Nokií 3310, které umí pouze síť 2G (GSM) na frekvencích 900 a 1800 MHz si pořád zavoláme. Operátoři jsou povinni udržet 2G síť funkční do června 2028. Co bude dál, se uvidí. Pravděpodobně dojde během dalších let k postupnému útlumu. Na starou síť stále spoléhá obrovské množství průmyslových a bezpečnostních zařízení – třeba nouzové komunikátory ve výtazích, starší zabezpečovací systémy objektů, dálkové odečty energií, platební terminály nebo automatické tísňové volání v autech (eCall).

{{< obr400 "adapter1.webp" "" >}} 

[model](https://www.printables.com/model/995212-mbusfbus-programming-adapter-for-nokia-3310-and-re) adaptéru k tisku

{{< obr400 "pinout.webp" "pinout pro pogo piny" >}} 

Na linuxu dobře posloužil `gammu`, který je forkem z roku 2002 původního projektu `gnokia`.

```bash
convert vstup.png \
    -resize 84x48 \
    -gravity center \
    -background white \
    -extent 84x48 \
    -threshold 50% \
    -monochrome \
    BMP3:startup.bmp
```
{{< obr600 "nokia1.webp" "naposledy jsem tvořil nápis pixel po pixelu ve fontmakeru na Atari" >}}

```bash
gammu setbitmap STARTUP startup.bmp
```

```bash
gammu identify
gammu networkinfo
```
Čeští operátoři (včetně virtuálních operátorů v jejich síti) používají tyto tři kódy:

`"230 01"` – T-Mobile CZ / Paegas (včetně Kaktus, Mobil.cz)

`"230 02"` – O2 CZ / Eurotel (včetně Bleskmobil)

`"230 03"` – Vodafone CZ / Oskar (včetně Sazkamobil)


```bash
convert vstup.png \
    -resize 72x14 \
    -gravity center \
    -background white \
    -extent 72x14 \
    -threshold 50% \
    -monochrome \
    BMP3:operator.bmp
```
{{< obr600 "nokia2.webp" "" >}}
```bash
gammu setbitmap OPERATOR operator.bmp "230 03"
```


resetovat a otestovat
```bash
gammu reset SOFT
```
