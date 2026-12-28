### @diffs false
### @hideIteration true

# Úkol 8: Úschovna na Penn Station

```template
//
```

```ghost
let kde = 0
player.onChat("skrinka", function () {
    let skrinky = [12, 35, 8, 47, 21, 60, 3, 19]
    kde = 0
    for (let index = 0; index <= 7; index++) {
        if (skrinky[index] == 47) {
            kde = index
        }
    }
    blocks.place(GOLD_BLOCK, world(116 + kde, -60, -4))
})
```

## Úkol 8: Úschovna na Penn Station @showdialog

**Sofie:** Penn Station, úschovna zavazadel. Viděla jsem, jak si tu dva lidé předali obálku. Zmizela ve skříňce číslo 47. Jenže čísla tu nejdou po řadě!

Projdi seznam čísel a zapamatuj si, na kterém místě je 47. Na to místo před skříňky polož zlatý blok.

Stiskni C a naprogramuj to. Chatový příkaz: skrinka

## Krok 1 z 5

Kategorie **Hráč**: přetáhni „když je v chatu příkaz“ na plochu. Do bílého okénka napiš **skrinka**.

Klikni na žárovku 💡: ukáže, jak má program po tomhle kroku vypadat. Zavřeš ji křížkem. Až to budeš mít, klikni na **Další**.

```blocks
player.onChat("skrinka", function () {
})
```

## Krok 2 z 5

Vytvoř proměnnou **skrinky** a vlož „nastav skrinky na“. Z kategorie **Seznamy** do ní dej blok **seznam**, tlačítkem **+** přidej místa a doplň 8 čísel: **12 35 8 47 21 60 3 19**. Přidej proměnnou **kde** a nastav ji na **0**.

Obrázek programu: žárovka 💡

```blocks
let kde = 0
player.onChat("skrinka", function () {
    let skrinky = [12, 35, 8, 47, 21, 60, 3, 19]
    kde = 0
})
```

## Krok 3 z 5

Kategorie **Smyčky**: vlož „pro **index** od 0 do **7**“. V bloku je napsané „pořadí“: klikni na to slovo, vyber **Nová proměnná…** a napiš **index**.

Obrázek programu: žárovka 💡

```blocks
let kde = 0
player.onChat("skrinka", function () {
    let skrinky = [12, 35, 8, 47, 21, 60, 3, 19]
    kde = 0
    for (let index = 0; index < 8; index++) {
    }
})
```

## Krok 4 z 5

Do cyklu „když“ s podmínkou „**skrinky** prvek **index**“ **= 47**. Dovnitř „nastav **kde** na **index**“.

Obrázek programu: žárovka 💡

```blocks
let kde = 0
player.onChat("skrinka", function () {
    let skrinky = [12, 35, 8, 47, 21, 60, 3, 19]
    kde = 0
    for (let index = 0; index <= 7; index++) {
        if (skrinky[index] == 47) {
            kde = index
        }
    }
})
```

## Krok 5 z 5

Pod cyklus (ne do něj) „umísti **Zlatý blok**“ na **svět 116 + kde, -60, -4**.

Obrázek programu: žárovka 💡

```blocks
let kde = 0
player.onChat("skrinka", function () {
    let skrinky = [12, 35, 8, 47, 21, 60, 3, 19]
    kde = 0
    for (let index = 0; index <= 7; index++) {
        if (skrinky[index] == 47) {
            kde = index
        }
    }
    blocks.place(GOLD_BLOCK, world(116 + kde, -60, -4))
})
```

## Celý program

Klikni na žárovku 💡: takhle vypadá hotový program. Porovnej ho se svým a pak klikni na **Další**.

```blocks
let kde = 0
player.onChat("skrinka", function () {
    let skrinky = [12, 35, 8, 47, 21, 60, 3, 19]
    kde = 0
    for (let index = 0; index <= 7; index++) {
        if (skrinky[index] == 47) {
            kde = index
        }
    }
    blocks.place(GOLD_BLOCK, world(116 + kde, -60, -4))
})
```

## Vyzkoušej to ve světě

1. Klikni na zelené ▶ vpravo dole.
2. Zavři Code Builder (Esc).
3. Napiš do chatu **skrinka**.

Nic se nestalo? Znovu ▶ a příkaz. Špatný program běží taky, svět sám řekne, co nesedí.

Zlatý blok leží před čtvrtou skříňkou. Staví se v růžovém rámečku na zemi.

Dveře zůstaly zavřené? Promluv si s postavou (Sofie) a vyber „Zkontroluj můj úkol“. Řekne ti, co ještě chybí.
