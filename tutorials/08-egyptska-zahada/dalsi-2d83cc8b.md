### @diffs false
### @hideIteration true

# Úkol 14: Kopie od všeho

```template
//
```

```ghost
function uloz (rada: number) {
    let data = [GOLD_BLOCK, LAPIS_LAZULI_BLOCK, EMERALD_BLOCK, REDSTONE_BLOCK]
    for (let index = 0; index <= 3; index++) {
        blocks.place(data[index], world(213 + index * 2, -60, rada))
    }
}
player.onChat("zaloha", function () {
    uloz(-6)
    uloz(-4)
    uloz(-2)
})
```

## Úkol 14: Kopie od všeho @showdialog

**Valerian Drake:** Jestli to někdo mocný chce ututlat, jedna kopie nestačí. Zálohovat se má vždycky a od všeho!

Naše zpráva jsou čtyři barevné bloky: zlatý, lapis lazuli, smaragdový a ruditový. Napiš funkci uloz, která položí jednu kopii do řady. Pak ji zavolej třikrát, pro tři různá místa.

Stiskni C a naprogramuj to. Chatový příkaz: zaloha

## Krok 1 z 6

Kategorie **Pokročilé → Funkce**: **Vytvořit funkci…** se jménem **uloz**. Přidej parametr **Číslo**, přejmenuj ho na **rada** a klikni na **Hotovo**.

Klikni na žárovku 💡: ukáže, jak má program po tomhle kroku vypadat. Zavřeš ji křížkem. Až to budeš mít, klikni na **Další**.

```blocks
function uloz (rada: number) {
}
player.onChat("zaloha", function () {
})
```

## Krok 2 z 6

Do funkce dej proměnnou **data** = **seznam** se čtyřmi bloky z kategorie Bloky: **Zlatý blok, Lapis Lazuli, Smaragdový blok, Blok ruditu**.

Obrázek programu: žárovka 💡

```blocks
function uloz (rada: number) {
    let data = [GOLD_BLOCK, LAPIS_LAZULI_BLOCK, EMERALD_BLOCK, REDSTONE_BLOCK]
}
player.onChat("zaloha", function () {
})
```

## Krok 3 z 6

Pod to cyklus „pro **index** od 0 do **3**“ a v něm „umísti“ „**data** prvek **index**“ na **svět 213 + index × 2, -60, rada**. Parametr rada přetáhni z hlavičky funkce.

Obrázek programu: žárovka 💡

```blocks
function uloz (rada: number) {
    let data = [GOLD_BLOCK, LAPIS_LAZULI_BLOCK, EMERALD_BLOCK, REDSTONE_BLOCK]
    for (let index = 0; index <= 3; index++) {
        blocks.place(data[index], world(213 + index * 2, -60, rada))
    }
}
player.onChat("zaloha", function () {
})
```

## Krok 4 z 6

Vedle funkce polož z kategorie **Hráč** „když je v chatu příkaz“ a napiš **zaloha**. Dovnitř dej z Funkcí „vykonej **uloz**“ s číslem **-6**.

Obrázek programu: žárovka 💡

```blocks
function uloz (rada: number) {
    let data = [GOLD_BLOCK, LAPIS_LAZULI_BLOCK, EMERALD_BLOCK, REDSTONE_BLOCK]
    for (let index = 0; index <= 3; index++) {
        blocks.place(data[index], world(213 + index * 2, -60, rada))
    }
}
player.onChat("zaloha", function () {
    uloz(-6)
})
```

## Krok 5 z 6

Přidej druhé volání **uloz** s číslem **-4**.

Obrázek programu: žárovka 💡

```blocks
function uloz (rada: number) {
    let data = [GOLD_BLOCK, LAPIS_LAZULI_BLOCK, EMERALD_BLOCK, REDSTONE_BLOCK]
    for (let index = 0; index <= 3; index++) {
        blocks.place(data[index], world(213 + index * 2, -60, rada))
    }
}
player.onChat("zaloha", function () {
    uloz(-6)
    uloz(-4)
})
```

## Krok 6 z 6

A třetí s číslem **-2**.

Obrázek programu: žárovka 💡

```blocks
function uloz (rada: number) {
    let data = [GOLD_BLOCK, LAPIS_LAZULI_BLOCK, EMERALD_BLOCK, REDSTONE_BLOCK]
    for (let index = 0; index <= 3; index++) {
        blocks.place(data[index], world(213 + index * 2, -60, rada))
    }
}
player.onChat("zaloha", function () {
    uloz(-6)
    uloz(-4)
    uloz(-2)
})
```

## Celý program

Klikni na žárovku 💡: takhle vypadá hotový program. Porovnej ho se svým a pak klikni na **Další**.

```blocks
function uloz (rada: number) {
    let data = [GOLD_BLOCK, LAPIS_LAZULI_BLOCK, EMERALD_BLOCK, REDSTONE_BLOCK]
    for (let index = 0; index <= 3; index++) {
        blocks.place(data[index], world(213 + index * 2, -60, rada))
    }
}
player.onChat("zaloha", function () {
    uloz(-6)
    uloz(-4)
    uloz(-2)
})
```

## Vyzkoušej to ve světě

1. Klikni na zelené ▶ vpravo dole.
2. Zavři Code Builder (Esc).
3. Napiš do chatu **zaloha**.

Nic se nestalo? Znovu ▶ a příkaz. Špatný program běží taky, svět sám řekne, co nesedí.

Leží tu tři stejné řady čtyř barevných bloků. Staví se v růžovém rámečku na zemi.

Dveře zůstaly zavřené? Promluv si s postavou (Valerian Drake) a vyber „Zkontroluj můj úkol“. Řekne ti, co ještě chybí.
