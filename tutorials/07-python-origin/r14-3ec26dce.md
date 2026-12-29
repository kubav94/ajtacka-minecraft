### @diffs false
### @hideIteration true

# Úkol 15: Tajemství váhy

```template
//
```

```ghost
player.onChat("vaha", function () {
    let spravna = 88904
    let valerian = 89134
    let hledana = valerian - spravna
    let vahy = [56, 230, 16, 120]
    for (let index = 0; index <= 3; index++) {
        if (vahy[index] == hledana) {
            blocks.place(REDSTONE_BLOCK, world(228 + index * 2, -60, -4))
        }
    }
})
```

## Úkol 15: Tajemství váhy @showdialog

**Valerian Drake:** Podlaha je váha! Na zdi je 196 liber, to je 88 904 gramů. Jen s takovou váhou se mříž zvedne. S celou brašnou ale vážím 89 134. Jednu věc musím odložit, a to přesně tu, která váží rozdíl.

Zelený klíč má 56 gramů, baterka 230, modrý klíč 16 a notes 120. Spočítej rozdíl a nech program najít správnou věc.

Stiskni C a naprogramuj to. Chatový příkaz: vaha

## Krok 1 z 6

Kategorie **Hráč**: přetáhni „když je v chatu příkaz“ na plochu. Do bílého okénka napiš **vaha**.

Klikni na žárovku 💡: ukáže, jak má program po tomhle kroku vypadat. Zavřeš ji křížkem. Až to budeš mít, klikni na **Další**.

```blocks
player.onChat("vaha", function () {
})
```

## Krok 2 z 6

Vytvoř proměnné **spravna** a **valerian**. „Nastav **spravna** na **88904**“ a „nastav **valerian** na **89134**“.

Obrázek programu: žárovka 💡

```blocks
player.onChat("vaha", function () {
    let spravna = 88904
    let valerian = 89134
})
```

## Krok 3 z 6

Vytvoř proměnnou **hledana** a nastav ji na rozdíl z **Matematiky**: **valerian − spravna**.

Obrázek programu: žárovka 💡

```blocks
player.onChat("vaha", function () {
    let spravna = 88904
    let valerian = 89134
    let hledana = valerian - spravna
})
```

## Krok 4 z 6

Vytvoř proměnnou **vahy** a vlož „nastav vahy na“. Z kategorie **Seznamy** do ní dej blok **seznam**, tlačítkem **+** přidej místa a doplň 4 čísel: **56, 230, 16, 120**.

Obrázek programu: žárovka 💡

```blocks
player.onChat("vaha", function () {
    let spravna = 88904
    let valerian = 89134
    let hledana = valerian - spravna
    let vahy = [56, 230, 16, 120]
})
```

## Krok 5 z 6

Kategorie **Smyčky**: vlož „pro **index** od 0 do **3**“. V bloku je napsané „pořadí“: klikni na to slovo, vyber **Nová proměnná…** a napiš **index**.

Obrázek programu: žárovka 💡

```blocks
player.onChat("vaha", function () {
    let spravna = 88904
    let valerian = 89134
    let hledana = valerian - spravna
    let vahy = [56, 230, 16, 120]
    for (let index = 0; index < 4; index++) {
    }
})
```

## Krok 6 z 6

Do cyklu „když“ s podmínkou „**vahy** prvek **index**“ **= hledana**. Dovnitř „umísti **Ruditový blok**“ na **svět 228 + index × 2, -60, -4**.

Obrázek programu: žárovka 💡

```blocks
player.onChat("vaha", function () {
    let spravna = 88904
    let valerian = 89134
    let hledana = valerian - spravna
    let vahy = [56, 230, 16, 120]
    for (let index = 0; index <= 3; index++) {
        if (vahy[index] == hledana) {
            blocks.place(REDSTONE_BLOCK, world(228 + index * 2, -60, -4))
        }
    }
})
```

## Celý program

Klikni na žárovku 💡: takhle vypadá hotový program. Porovnej ho se svým a pak klikni na **Další**.

```blocks
player.onChat("vaha", function () {
    let spravna = 88904
    let valerian = 89134
    let hledana = valerian - spravna
    let vahy = [56, 230, 16, 120]
    for (let index = 0; index <= 3; index++) {
        if (vahy[index] == hledana) {
            blocks.place(REDSTONE_BLOCK, world(228 + index * 2, -60, -4))
        }
    }
})
```

## Vyzkoušej to ve světě

1. Klikni na zelené ▶ vpravo dole.
2. Zavři Code Builder (Esc).
3. Napiš do chatu **vaha**.

Nic se nestalo? Znovu ▶ a příkaz. Špatný program běží taky, svět sám řekne, co nesedí.

Ruditový blok leží před baterkou. Staví se v růžovém rámečku na zemi.

Dveře zůstaly zavřené? Promluv si s postavou (Valerian Drake) a vyber „Zkontroluj můj úkol“. Řekne ti, co ještě chybí.
