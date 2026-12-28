### @diffs false
### @hideIteration true

# Úkol 1: Světla na letišti

```template
//
```

```ghost
player.onChat("pristani", function () {
    for (let index = 0; index <= 9; index++) {
        if (index % 2 == 0) {
            blocks.place(SEA_LANTERN, world(4 + index, -60, -4))
        } else {
            blocks.place(BLACK_CONCRETE, world(4 + index, -60, -4))
        }
    }
})
```

## Úkol 1: Světla na letišti @showdialog

**Valerian Drake:** Vítej v New Yorku! Letíme po stopě pana Nobodyho, který utekl z vazby. Letiště hlásí poruchu: přistávací dráha nesvítí a další letadla nevidí, kam sednout.

Dráha má deset míst. Na sudých svítí Mořská lucerna, na lichých leží Černý beton. Jak program pozná sudé číslo? Vydělí ho dvěma a podívá se, jestli zbyde nula.

Stiskni C a naprogramuj to. Chatový příkaz: pristani

## Krok 1 z 5

Kategorie **Hráč**: přetáhni „když je v chatu příkaz“ na plochu. Do bílého okénka napiš **pristani**.

Klikni na žárovku 💡: ukáže, jak má program po tomhle kroku vypadat. Zavřeš ji křížkem. Až to budeš mít, klikni na **Další**.

```blocks
player.onChat("pristani", function () {
})
```

## Krok 2 z 5

Kategorie **Smyčky**: vlož „pro **index** od 0 do **9**“. V bloku je napsané „pořadí“: klikni na to slovo, vyber **Nová proměnná…** a napiš **index**.

Obrázek programu: žárovka 💡

```blocks
player.onChat("pristani", function () {
    for (let index = 0; index < 10; index++) {
    }
})
```

## Krok 3 z 5

Kategorie **Logika**: do cyklu vlož „když … tak … jinak“. Do podmínky dej porovnání „0 = 0“ a vlevo do něj z **Matematiky** blok „zbytek po dělení“: **index** děleno **2**. Vpravo nech **0**.

Obrázek programu: žárovka 💡

```blocks
player.onChat("pristani", function () {
    for (let index = 0; index <= 9; index++) {
        if (index % 2 == 0) {
        }
    }
})
```

## Krok 4 z 5

Do části „tak“ dej z kategorie **Bloky** „umísti **Mořská lucerna**“. Pozici s vlnovkami ~ vyměň za blok **svět** (kategorie **Pozice**): **4 + index**, **-60**, **-4**.

Obrázek programu: žárovka 💡

```blocks
player.onChat("pristani", function () {
    for (let index = 0; index <= 9; index++) {
        if (index % 2 == 0) {
            blocks.place(SEA_LANTERN, world(4 + index, -60, -4))
        }
    }
})
```

## Krok 5 z 5

Do části „jinak“ dej „umísti **Černý beton**“ na stejné místo: **svět 4 + index, -60, -4**.

Obrázek programu: žárovka 💡

```blocks
player.onChat("pristani", function () {
    for (let index = 0; index <= 9; index++) {
        if (index % 2 == 0) {
            blocks.place(SEA_LANTERN, world(4 + index, -60, -4))
        } else {
            blocks.place(BLACK_CONCRETE, world(4 + index, -60, -4))
        }
    }
})
```

## Celý program

Klikni na žárovku 💡: takhle vypadá hotový program. Porovnej ho se svým a pak klikni na **Další**.

```blocks
player.onChat("pristani", function () {
    for (let index = 0; index <= 9; index++) {
        if (index % 2 == 0) {
            blocks.place(SEA_LANTERN, world(4 + index, -60, -4))
        } else {
            blocks.place(BLACK_CONCRETE, world(4 + index, -60, -4))
        }
    }
})
```

## Vyzkoušej to ve světě

1. Klikni na zelené ▶ vpravo dole.
2. Zavři Code Builder (Esc).
3. Napiš do chatu **pristani**.

Nic se nestalo? Znovu ▶ a příkaz. Špatný program běží taky, svět sám řekne, co nesedí.

Na zemi leží deset bloků a pravidelně se střídá světlo a černá. Staví se v růžovém rámečku na zemi.

Dveře zůstaly zavřené? Promluv si s postavou (Valerian Drake) a vyber „Zkontroluj můj úkol“. Řekne ti, co ještě chybí.
