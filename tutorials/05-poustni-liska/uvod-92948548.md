### @diffs false
### @hideIteration true

# Úkol 1: Model pyramidy

```template
//
```

```ghost
player.onChat("pyramida", function () {
    for (let index = 0; index <= 4; index++) {
        blocks.fill(SANDSTONE, world(5 + index, -60 + index, -4 + index), world(13 - index, -60 + index, 4 - index), FillOperation.Replace)
    }
})
```

## Úkol 1: Model pyramidy @showdialog

**Sofie:** Vítej v Káhiře! Bydlíme v hotelu na ostrově Zamalek a máme případ. Jmenuje se Operace Pouštní liška.

Zítra jedeme do Gízy. Postav na písek model pyramidy, ať si naplánujeme cestu. Má pět pater. Každé patro je o 1 výš a ze všech stran o 1 užší, takže špička je jediný blok.

Stiskni C a naprogramuj to. Chatový příkaz: pyramida

## Krok 1 z 5

Kategorie **Hráč**: přetáhni „když je v chatu příkaz“ na plochu. Do bílého okénka napiš **pyramida**.

Klikni na žárovku 💡: ukáže, jak má program po tomhle kroku vypadat. Zavřeš ji křížkem. Až to budeš mít, klikni na **Další**.

```blocks
player.onChat("pyramida", function () {
})
```

## Krok 2 z 5

Kategorie **Smyčky**: dovnitř vlož „pro **index** od 0 do **4**“. Program zopakuje pět pater: 0, 1, 2, 3, 4. V bloku je napsané „pořadí“: klikni na to slovo, vyber **Nová proměnná…** a napiš **index**.

Obrázek programu: žárovka 💡

```blocks
player.onChat("pyramida", function () {
    for (let index = 0; index < 5; index++) {
    }
})
```

## Krok 3 z 5

Kategorie **Bloky**: do cyklu vlož „vyplň“ a vyber **Pískovec**. Obě pozice vyměň za blok **svět** z kategorie **Pozice**: první **5 -60 -4**, druhá **13 -60 4**. To je spodní patro.

Obrázek programu: žárovka 💡

```blocks
player.onChat("pyramida", function () {
    for (let index = 0; index < 5; index++) {
        blocks.fill(SANDSTONE, world(5, -60, -4), world(13, -60, 4), FillOperation.Replace)
    }
})
```

## Krok 4 z 5

První roh se musí posouvat dovnitř a nahoru. Z kategorie **Matematika** vezmi třikrát „0 + 0“ a slož: **5 + index**, **-60 + index**, **-4 + index**. Kulatý blok index najdeš v Proměnných.

Obrázek programu: žárovka 💡

```blocks
player.onChat("pyramida", function () {
    for (let index = 0; index <= 4; index++) {
        blocks.fill(SANDSTONE, world(5 + index, -60 + index, -4 + index), world(13, -60, 4), FillOperation.Replace)
    }
})
```

## Krok 5 z 5

Druhý roh jde proti prvnímu, proto má **minus**: **13 − index**, výška **-60 + index**, **4 − index**. Program je hotový. Před spuštěním odejdi z písku na trávu.

Obrázek programu: žárovka 💡

```blocks
player.onChat("pyramida", function () {
    for (let index = 0; index <= 4; index++) {
        blocks.fill(SANDSTONE, world(5 + index, -60 + index, -4 + index), world(13 - index, -60 + index, 4 - index), FillOperation.Replace)
    }
})
```

## Celý program

Klikni na žárovku 💡: takhle vypadá hotový program. Porovnej ho se svým a pak klikni na **Další**.

```blocks
player.onChat("pyramida", function () {
    for (let index = 0; index <= 4; index++) {
        blocks.fill(SANDSTONE, world(5 + index, -60 + index, -4 + index), world(13 - index, -60 + index, 4 - index), FillOperation.Replace)
    }
})
```

## Vyzkoušej to ve světě

1. Klikni na zelené ▶ vpravo dole.
2. Zavři Code Builder (Esc).
3. Napiš do chatu **pyramida**.

Nic se nestalo? Znovu ▶ a příkaz. Špatný program běží taky, svět sám řekne, co nesedí.

Na písku stojí pyramida z pěti pater a nahoře má špičku z jednoho bloku. Staví se v růžovém rámečku na zemi.

Dveře zůstaly zavřené? Promluv si s postavou (Sofie) a vyber „Zkontroluj můj úkol“. Řekne ti, co ještě chybí.
