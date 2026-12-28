### @diffs false
### @hideIteration true

# Úkol 7: Model domu

```template
//
```

```ghost
function patro (y: number) {
    blocks.fill(WHITE_CONCRETE, world(101, y, -3), world(107, y + 2, 3), FillOperation.Hollow)
    blocks.fill(GLASS, world(101, y + 1, -2), world(101, y + 1, 2), FillOperation.Replace)
}
player.onChat("dum", function () {
    patro(-60)
    patro(-57)
    patro(-54)
    patro(-51)
    blocks.place(SEA_LANTERN, world(101, -50, 2))
})
```

## Úkol 7: Model domu @showdialog

**Sofie:** Ben z pár fotek určil byt i patro: Fox bydlí ve 4. patře vpravo. Postavíme si model domu, ať to Valerian vidí.

Všechna patra vypadají stejně: dutý bílý kvádr a pruh oken. Napiš funkci patro(y) a zavolej ji čtyřikrát, pokaždé o 3 bloky výš. Nakonec rozsviť Foxovo okno: Mořská lucerna ve 4. patře vpravo. Chatový příkaz: dum

## Krok 1 z 7

Kategorie **Funkce**: „Vytvořit funkci…“. Klikni na **Číslo** (přidá parametr) a parametr přejmenuj na **y**. Funkci pojmenuj **patro** a klikni Hotovo.

Klikni na žárovku 💡: ukáže, jak má program po tomhle kroku vypadat. Zavřeš ji křížkem. Až to budeš mít, klikni na **Další**.

```blocks
function patro (y: number) {
}
```

## Krok 2 z 7

Do funkce dej z **Bloků** „vyplň“: **Bílý beton** ze **svět 101 y -3** do **svět 107 y+2 3**. Parametr **y** přetáhneš z hlavičky funkce, **y+2** složíš z Matematiky „0 + 0“.

Obrázek programu: žárovka 💡

```blocks
function patro (y: number) {
    blocks.fill(WHITE_CONCRETE, world(101, y, -3), world(107, y + 2, 3), FillOperation.Replace)
}
```

## Krok 3 z 7

Poslední roletku bloku „vyplň“ přepni z „nahraď“ na **dutý**. Uvnitř patra zůstane vzduch.

Obrázek programu: žárovka 💡

```blocks
function patro (y: number) {
    blocks.fill(WHITE_CONCRETE, world(101, y, -3), world(107, y + 2, 3), FillOperation.Hollow)
}
```

## Krok 4 z 7

Pod to druhé „vyplň“: **Sklo** ze **svět 101 y+1 -2** do **svět 101 y+1 2**. To jsou okna.

Obrázek programu: žárovka 💡

```blocks
function patro (y: number) {
    blocks.fill(WHITE_CONCRETE, world(101, y, -3), world(107, y + 2, 3), FillOperation.Hollow)
    blocks.fill(GLASS, world(101, y + 1, -2), world(101, y + 1, 2), FillOperation.Replace)
}
```

## Krok 5 z 7

Kategorie **Hráč**: „když je v chatu příkaz“ **dum**. Do něj z **Funkcí** „zavolej patro“ s číslem **-60**.

Obrázek programu: žárovka 💡

```blocks
function patro (y: number) {
    blocks.fill(WHITE_CONCRETE, world(101, y, -3), world(107, y + 2, 3), FillOperation.Hollow)
    blocks.fill(GLASS, world(101, y + 1, -2), world(101, y + 1, 2), FillOperation.Replace)
}
player.onChat("dum", function () {
    patro(-60)
})
```

## Krok 6 z 7

Duplikuj „zavolej patro“ ještě třikrát: **-57**, **-54** a **-51**. Čtyři patra jako Foxův dům.

Obrázek programu: žárovka 💡

```blocks
function patro (y: number) {
    blocks.fill(WHITE_CONCRETE, world(101, y, -3), world(107, y + 2, 3), FillOperation.Hollow)
    blocks.fill(GLASS, world(101, y + 1, -2), world(101, y + 1, 2), FillOperation.Replace)
}
player.onChat("dum", function () {
    patro(-60)
    patro(-57)
    patro(-54)
    patro(-51)
})
```

## Krok 7 z 7

Nakonec z **Bloků** „umísti **Mořská lucerna** na **svět 101 -50 2**“: Foxovo okno ve 4. patře vpravo svítí.

Obrázek programu: žárovka 💡

```blocks
function patro (y: number) {
    blocks.fill(WHITE_CONCRETE, world(101, y, -3), world(107, y + 2, 3), FillOperation.Hollow)
    blocks.fill(GLASS, world(101, y + 1, -2), world(101, y + 1, 2), FillOperation.Replace)
}
player.onChat("dum", function () {
    patro(-60)
    patro(-57)
    patro(-54)
    patro(-51)
    blocks.place(SEA_LANTERN, world(101, -50, 2))
})
```

## Celý program

Klikni na žárovku 💡: takhle vypadá hotový program. Porovnej ho se svým a pak klikni na **Další**.

```blocks
function patro (y: number) {
    blocks.fill(WHITE_CONCRETE, world(101, y, -3), world(107, y + 2, 3), FillOperation.Hollow)
    blocks.fill(GLASS, world(101, y + 1, -2), world(101, y + 1, 2), FillOperation.Replace)
}
player.onChat("dum", function () {
    patro(-60)
    patro(-57)
    patro(-54)
    patro(-51)
    blocks.place(SEA_LANTERN, world(101, -50, 2))
})
```

## Vyzkoušej to ve světě

1. Klikni na zelené ▶ vpravo dole.
2. Zavři Code Builder (Esc).
3. Napiš do chatu **dum**.

Nic se nestalo? Znovu ▶ a příkaz. Špatný program běží taky, svět sám řekne, co nesedí.

Stojí čtyřpatrový bílý dům s okny a ve 4. patře vpravo svítí okno.

Dveře zůstaly zavřené? Promluv si s postavou (Sofie) a vyber „Zkontroluj můj úkol“. Řekne ti, co ještě chybí.
