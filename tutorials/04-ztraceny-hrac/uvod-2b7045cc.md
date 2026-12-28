### @diffs false
### @hideIteration true

# Úkol 1: Tabule „Co víme?“

```template
//
```

```ghost
player.onChat("tabule", function () {
    let prezdivka = "FOX"
    let cislo = 94
    blocks.print(prezdivka, GOLD_BLOCK, world(11, -54, -7), SOUTH)
    blocks.print("" + cislo, GOLD_BLOCK, world(11, -60, -7), SOUTH)
})
```

## Úkol 1: Tabule „Co víme?“ @showdialog

**Valerian Drake:** Sobota 25. 5., ráno. Volal klient, říká si Immortal. Jeho herní kamarád Fox94 se odmlčel. Pak přišla zvláštní SMS: prý odjíždí na neurčito do Jižní Ameriky.

Napíšeme na tabuli, co víme. Velkým písmem, ať to vidí celý tým. Přezdívku a číslo si ulož do dvou proměnných a vytiskni je ze zlatých bloků nad černou čárou na zemi: FOX nahoru, 94 pod to. Chatový příkaz: tabule

## Krok 1 z 8

Kategorie **Hráč** (modrá): přetáhni „když je v chatu příkaz“ na plochu. Do bílého okénka napiš **tabule**.

Klikni na žárovku 💡: ukáže, jak má program po tomhle kroku vypadat. Zavřeš ji křížkem. Až to budeš mít, klikni na **Další**.

```blocks
player.onChat("tabule", function () {
})
```

## Krok 2 z 8

Proměnná je pojmenovaná krabička na údaj. Otevři kategorii **Proměnné** (červená) a klikni na tlačítko **Vytvořit proměnnou…**. Do okna napiš **prezdivka** a klikni na **OK**. V kategorii se objeví nové bloky: přetáhni „nastav prezdivka na 0“ dovnitř bloku chatu.

Obrázek programu: žárovka 💡

```blocks
let prezdivka = 0
player.onChat("tabule", function () {
    prezdivka = 0
})
```

## Krok 3 z 8

Teď do krabičky vložíme text. Klikni na **Pokročilé** (dole v panelu) a pak na kategorii **Text**. Přetáhni první blok, prázdné bílé okénko s uvozovkami „ " " “, a pusť ho na nulu v bloku „nastav prezdivka na 0“. Klikni do okénka a napiš **FOX** (velkými písmeny).

Obrázek programu: žárovka 💡

```blocks
player.onChat("tabule", function () {
    let prezdivka = "FOX"
})
```

## Krok 4 z 8

Druhá krabička na číslo: v **Proměnné** znovu klikni na **Vytvořit proměnnou…**, napiš **cislo** a **OK**. Přetáhni „nastav cislo na 0“ pod první blok „nastav“ (když v roletce stojí jiné jméno, vyber v ní **cislo**). Klikni na nulu a přepiš ji na **94**. Číslo nepotřebuje uvozovky.

Obrázek programu: žárovka 💡

```blocks
player.onChat("tabule", function () {
    let prezdivka = "FOX"
    let cislo = 94
})
```

## Krok 5 z 8

Kategorie **Bloky**: přetáhni „tiskni … z … na … podél …“ pod „nastav cislo“. Do prvního okénka vlož kulatý blok **prezdivka** z Proměnných. V roletce bloku vyber **Zlatý blok**.

Obrázek programu: žárovka 💡

```blocks
player.onChat("tabule", function () {
    let prezdivka = "FOX"
    let cislo = 94
    blocks.print(prezdivka, GOLD_BLOCK, pos(0, 0, 0), SOUTH)
})
```

## Krok 6 z 8

Okénko „na“ obsahuje „~0 ~0 ~0“. Vyměň ho za blok **svět 0 0 0** z kategorie **Pozice** a čísla přepiš na **11 -54 -7**. Poslední roletku nech na **jih**.

Obrázek programu: žárovka 💡

```blocks
player.onChat("tabule", function () {
    let prezdivka = "FOX"
    let cislo = 94
    blocks.print(prezdivka, GOLD_BLOCK, world(11, -54, -7), SOUTH)
})
```

## Krok 7 z 8

Klikni pravým tlačítkem na blok „tiskni“ → **Duplikovat** a kopii dej pod něj. Do textového okénka kopie vlož místo prezdivka proměnnou **cislo**. Blok „tiskni“ si číslo sám převede na text.

Obrázek programu: žárovka 💡

```blocks
player.onChat("tabule", function () {
    let prezdivka = "FOX"
    let cislo = 94
    blocks.print(prezdivka, GOLD_BLOCK, world(11, -54, -7), SOUTH)
    blocks.print("" + cislo, GOLD_BLOCK, world(11, -54, -7), SOUTH)
})
```

## Krok 8 z 8

V druhém „tiskni“ změň výšku (prostřední číslo) na **-60**. Číslo 94 bude pod nápisem FOX.

Obrázek programu: žárovka 💡

```blocks
player.onChat("tabule", function () {
    let prezdivka = "FOX"
    let cislo = 94
    blocks.print(prezdivka, GOLD_BLOCK, world(11, -54, -7), SOUTH)
    blocks.print("" + cislo, GOLD_BLOCK, world(11, -60, -7), SOUTH)
})
```

## Celý program

Klikni na žárovku 💡: takhle vypadá hotový program. Porovnej ho se svým a pak klikni na **Další**.

```blocks
player.onChat("tabule", function () {
    let prezdivka = "FOX"
    let cislo = 94
    blocks.print(prezdivka, GOLD_BLOCK, world(11, -54, -7), SOUTH)
    blocks.print("" + cislo, GOLD_BLOCK, world(11, -60, -7), SOUTH)
})
```

## Vyzkoušej to ve světě

1. Klikni na zelené ▶ vpravo dole.
2. Zavři Code Builder (Esc).
3. Napiš do chatu **tabule**.

Nic se nestalo? Znovu ▶ a příkaz. Špatný program běží taky, svět sám řekne, co nesedí.

Nad černou čárou stojí velký zlatý nápis FOX a pod ním 94. Staví se v růžovém rámečku na zemi.

Dveře zůstaly zavřené? Promluv si s postavou (Valerian Drake) a vyber „Zkontroluj můj úkol“. Řekne ti, co ještě chybí.
