### @diffs false
### @hideIteration true

# Úkol 4: Liščí plakát v okně

```template
#
```

```ghost
def on_chat():
    barvy = [ORANGE_CONCRETE, ORANGE_CONCRETE, WHITE_CONCRETE, BLACK_CONCRETE, WHITE_CONCRETE, ORANGE_CONCRETE, BLACK_CONCRETE]
    x = 52
    for barva in barvy:
        blocks.fill(barva, world(x, -59, -7), world(x, -57, -7), FillOperation.REPLACE)
        x += 1
player.on_chat("plakat", on_chat)
```

## Úkol 4: Liščí plakát v okně @showdialog

**Ben:** Za 28 minut máme adresu: U hřiště 1189/37. Na fotkách z Instagramu je v jednom okně liščí plakát. Ten jsi viděl na fotce v pracovně: oranžová, oranžová, bílá, černá, bílá, oranžová, černá.

Postavíme ho do okna makety, ať Valerian pozná, které okno je Foxovo. Barvy ulož do pole, tedy seznamu bloků, a cyklem je postav jednu vedle druhé. Chatový příkaz: plakat

## Krok 1 z 7

Začni psát program:

- `def on_chat():` – sem patří program, řádky uvnitř začínají čtyřmi mezerami
- `player.on_chat("plakat", on_chat)` – úplně vlevo, bez mezer: program se spustí, když napíšeš do chatu plakat

Programuješ v jazyce Python. Opisuj přesně: velká a malá písmena, závorky i mezery na začátku řádku. Žárovka 💡 ukáže celý program po tomhle kroku.

```python
def on_chat():
    pass
player.on_chat("plakat", on_chat)
```

## Krok 2 z 7

Doplň do programu:

- `barvy = [ORANGE_CONCRETE, ORANGE_CONCRETE]` – seznam barvy; první položka má číslo 0

Celý program po tomhle kroku: žárovka 💡

```python
def on_chat():
    barvy = [ORANGE_CONCRETE, ORANGE_CONCRETE]
player.on_chat("plakat", on_chat)
```

## Krok 3 z 7

Uprav program, změnily se tyhle řádky:

- `barvy = [ORANGE_CONCRETE, ORANGE_CONCRETE, WHITE_CONCRETE, BLACK_CONCRETE, WHITE_CONCRETE, ORANGE_CONCRETE, BLACK_CONCRETE]` – seznam barvy; první položka má číslo 0

Celý program po tomhle kroku: žárovka 💡

```python
def on_chat():
    barvy = [ORANGE_CONCRETE, ORANGE_CONCRETE, WHITE_CONCRETE, BLACK_CONCRETE, WHITE_CONCRETE, ORANGE_CONCRETE, BLACK_CONCRETE]
player.on_chat("plakat", on_chat)
```

## Krok 4 z 7

Doplň do programu:

- `x = 52` – proměnná x dostane hodnotu 52

Celý program po tomhle kroku: žárovka 💡

```python
def on_chat():
    barvy = [ORANGE_CONCRETE, ORANGE_CONCRETE, WHITE_CONCRETE, BLACK_CONCRETE, WHITE_CONCRETE, ORANGE_CONCRETE, BLACK_CONCRETE]
    x = 52
player.on_chat("plakat", on_chat)
```

## Krok 5 z 7

Doplň do programu:

- `for barva in barvy:` – projde seznam; v proměnné barva je vždy jedna položka

Celý program po tomhle kroku: žárovka 💡

```python
def on_chat():
    barvy = [ORANGE_CONCRETE, ORANGE_CONCRETE, WHITE_CONCRETE, BLACK_CONCRETE, WHITE_CONCRETE, ORANGE_CONCRETE, BLACK_CONCRETE]
    x = 52
    for barva in barvy:
        pass
player.on_chat("plakat", on_chat)
```

## Krok 6 z 7

Doplň do programu:

- `blocks.fill(barva, world(x, -59, -7), world(x, -57, -7), FillOperation.REPLACE)` – vyplní bloky od prvního rohu do druhého

Celý program po tomhle kroku: žárovka 💡

```python
def on_chat():
    barvy = [ORANGE_CONCRETE, ORANGE_CONCRETE, WHITE_CONCRETE, BLACK_CONCRETE, WHITE_CONCRETE, ORANGE_CONCRETE, BLACK_CONCRETE]
    x = 52
    for barva in barvy:
        blocks.fill(barva, world(x, -59, -7), world(x, -57, -7), FillOperation.REPLACE)
player.on_chat("plakat", on_chat)
```

## Krok 7 z 7

Doplň do programu:

- `x += 1` – proměnná x se zvětší o 1

Celý program po tomhle kroku: žárovka 💡

```python
def on_chat():
    barvy = [ORANGE_CONCRETE, ORANGE_CONCRETE, WHITE_CONCRETE, BLACK_CONCRETE, WHITE_CONCRETE, ORANGE_CONCRETE, BLACK_CONCRETE]
    x = 52
    for barva in barvy:
        blocks.fill(barva, world(x, -59, -7), world(x, -57, -7), FillOperation.REPLACE)
        x += 1
player.on_chat("plakat", on_chat)
```

## Celý program

Klikni na žárovku 💡: takhle vypadá hotový program. Porovnej ho se svým řádek po řádku. Červeně podtržené místo = překlep. Potom klikni na **Další**.

```python
def on_chat():
    barvy = [ORANGE_CONCRETE, ORANGE_CONCRETE, WHITE_CONCRETE, BLACK_CONCRETE, WHITE_CONCRETE, ORANGE_CONCRETE, BLACK_CONCRETE]
    x = 52
    for barva in barvy:
        blocks.fill(barva, world(x, -59, -7), world(x, -57, -7), FillOperation.REPLACE)
        x += 1
player.on_chat("plakat", on_chat)
```

## Vyzkoušej to ve světě

1. Klikni na zelené ▶ vpravo dole.
2. Zavři Code Builder (Esc).
3. Napiš do chatu **plakat**.

Nic se nestalo? Znovu ▶ a příkaz. Špatný program běží taky, svět sám řekne, co nesedí.

V okně stojí plakát: sedm sloupců v pořadí oranžová, oranžová, bílá, černá, bílá, oranžová, černá. Staví se v růžovém rámečku na zemi.

Dveře zůstaly zavřené? U postavy (Ben) vyber „Zkontroluj můj úkol“.
