### @diffs false
### @hideIteration true

# Úkol 5: Lampy v ulici

```template
//
```

```ghost
player.onChat("lampy", function () {
    agent.setItem(GLOWSTONE, 64, 1)
    for (let index = 0; index < 5; index++) {
        agent.move(FORWARD, 2)
        agent.place(DOWN)
    }
})
```

## Úkol 5: Lampy v ulici @showdialog

**Sofie:** Zlodějovo Porsche zmizelo za ulicí u garáží, a tak ji osvětlíme. Do dlažby je vykopáno pět jamek, každá o 2 kroky dál. Do každé patří lucerna: sklo světla (glowstone).

Místo pěti stejných dvojic bloků použij cyklus „opakuj 5krát“. Chatový příkaz: lampy

## Krok 1 z 4

Vlož „když je v chatu příkaz“ s textem lampy.

Klikni na žárovku 💡: ukáže, jak má program po tomhle kroku vypadat. Zavřeš ji křížkem. Až to budeš mít, klikni na **Další**.

```blocks
player.onChat("lampy", function () {
})
```

## Krok 2 z 4

Přidej „agente nastav blok nebo položku“: Svítící kámen, 64, slot 1.

Obrázek programu: žárovka 💡

```blocks
player.onChat("lampy", function () {
    agent.setItem(GLOWSTONE, 64, 1)
})
```

## Krok 3 z 4

Ze Smyček přidej „opakuj 5 krát“ (zatím prázdný).

Obrázek programu: žárovka 💡

```blocks
player.onChat("lampy", function () {
    agent.setItem(GLOWSTONE, 64, 1)
    for (let index = 0; index < 5; index++) {
    }
})
```

## Krok 4 z 4

Do cyklu dej „vpřed o 2“ a „umísti dolů“.

Obrázek programu: žárovka 💡

```blocks
player.onChat("lampy", function () {
    agent.setItem(GLOWSTONE, 64, 1)
    for (let index = 0; index < 5; index++) {
        agent.move(FORWARD, 2)
        agent.place(DOWN)
    }
})
```

## Celý program

Klikni na žárovku 💡: takhle vypadá hotový program. Porovnej ho se svým a pak klikni na **Další**.

```blocks
player.onChat("lampy", function () {
    agent.setItem(GLOWSTONE, 64, 1)
    for (let index = 0; index < 5; index++) {
        agent.move(FORWARD, 2)
        agent.place(DOWN)
    }
})
```

## Vyzkoušej to ve světě

1. Klikni na zelené ▶ vpravo dole.
2. Zavři Code Builder (Esc).
3. Napiš do chatu **lampy**.

Nic se nestalo? Znovu ▶ a příkaz. Špatný program běží taky, svět sám řekne, co nesedí.

Ve všech pěti jamkách svítí lampa.

Agent se spletl? Promluv si s postavou (Sofie) a vyber „Obnovit úkol“. Agent se vrátí na světle modré dlaždici.

Dveře zůstaly zavřené? Promluv si s postavou (Sofie) a vyber „Zkontroluj můj úkol“. Řekne ti, co ještě chybí.
