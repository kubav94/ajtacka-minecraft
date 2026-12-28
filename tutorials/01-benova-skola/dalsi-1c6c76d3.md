### @diffs false
### @hideIteration true

# Lekce 6: Tři majáky

```template
//
```

```ghost
function majak (x: number, z: number) {
    blocks.fill(SEA_LANTERN, world(x, -60, z), world(x, -58, z), FillOperation.Replace)
}
player.onChat("majaky", function () {
    majak(84, -4)
    majak(88, 4)
    majak(92, -4)
})
```

## Lekce 6: Tři majáky @showdialog

**Ben:** Poslední lekce. Na modré dlaždice potřebujeme tři stejné majáky, každý jsou tři mořské lucerny nad sebou.

Mohl bys napsat třikrát to samé. Programátor si ale napíše vlastní funkci „majak“ s parametry x a z a pak ji jen třikrát zavolá: majak(84, -4), majak(88, 4), majak(92, -4). Funkce vyplní sloupec od výšky -60 do -58. Chatový příkaz: majaky

## Krok 1 z 4

V kategorii Funkce klikni na „Vytvořit funkci…“, pojmenuj ji majak a přidej dva parametry typu Číslo: x a z.

Klikni na žárovku 💡: ukáže, jak má program po tomhle kroku vypadat. Zavřeš ji křížkem. Až to budeš mít, klikni na **Další**.

```blocks
function majak (x: number, z: number) {
}
```

## Krok 2 z 4

Do funkce vlož „vyplň Mořská lucerna z svět (x, -60, z) do svět (x, -58, z)“ z kategorie Bloky. x a z přetáhni z hlavičky funkce.

Obrázek programu: žárovka 💡

```blocks
function majak (x: number, z: number) {
    blocks.fill(SEA_LANTERN, world(x, -60, z), world(x, -58, z), FillOperation.Replace)
}
```

## Krok 3 z 4

Vlož „když je v chatu příkaz“ s textem majaky a do něj z kategorie Funkce „vykonej majak“ s čísly 84 a -4.

Obrázek programu: žárovka 💡

```blocks
function majak (x: number, z: number) {
    blocks.fill(SEA_LANTERN, world(x, -60, z), world(x, -58, z), FillOperation.Replace)
}
player.onChat("majaky", function () {
    majak(84, -4)
})
```

## Krok 4 z 4

Přidej ještě dvakrát „vykonej majak“: s čísly 88 a 4, pak 92 a -4. Jedna funkce, tři majáky.

Obrázek programu: žárovka 💡

```blocks
function majak (x: number, z: number) {
    blocks.fill(SEA_LANTERN, world(x, -60, z), world(x, -58, z), FillOperation.Replace)
}
player.onChat("majaky", function () {
    majak(84, -4)
    majak(88, 4)
    majak(92, -4)
})
```

## Celý program

Klikni na žárovku 💡: takhle vypadá hotový program. Porovnej ho se svým a pak klikni na **Další**.

```blocks
function majak (x: number, z: number) {
    blocks.fill(SEA_LANTERN, world(x, -60, z), world(x, -58, z), FillOperation.Replace)
}
player.onChat("majaky", function () {
    majak(84, -4)
    majak(88, 4)
    majak(92, -4)
})
```

## Vyzkoušej to ve světě

1. Klikni na zelené ▶ vpravo dole.
2. Zavři Code Builder (Esc).
3. Napiš do chatu **majaky**.

Nic se nestalo? Znovu ▶ a příkaz. Špatný program běží taky, svět sám řekne, co nesedí.

Na všech třech modrých dlaždicích stojí sloupec ze tří bloků. Staví se v růžovém rámečku na zemi.

Agent se spletl? Promluv si s postavou (Ben) a vyber „Obnovit úkol“. Agent se vrátí na světle modré dlaždici u vchodu.

Dveře zůstaly zavřené? Promluv si s postavou (Ben) a vyber „Zkontroluj můj úkol“. Řekne ti, co ještě chybí.
