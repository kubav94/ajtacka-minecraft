### @diffs false
### @hideIteration true

# Úkol 10: Červené knihy

```template
#
```

```ghost
def on_chat():
    barvy = ["cervena", "modra", "cervena", "zelena", "cervena", "cervena"]
    strany = [503, 620, 502, 700, 640, 310]
    for index in range(6):
        if barvy[index] == "cervena" and strany[index] > 502:
            blocks.place(BOOKSHELF, world(148 + index, -60, -4))
player.on_chat("knihy", on_chat)
```

## Úkol 10: Červené knihy @showdialog

**Valerian Drake:** Zelený klíč otevřel knihovnu. Hlas z televize říkal: heslo je na straně 503 a knihy mají barvu kříže ze žlutého pokoje. Kniha tedy musí být červená a zároveň mít víc než 502 stran.

Na stole leží šest knih. Barvy máš v jednom seznamu, počty stran v druhém. Projdi je všechny a označ jen ty, které splňují obojí.

Stiskni C a naprogramuj to. Chatový příkaz: knihy

## Krok 1 z 6

Začni psát program:

- `def on_chat():` – sem patří program, řádky uvnitř začínají čtyřmi mezerami
- `player.on_chat("knihy", on_chat)` – úplně vlevo, bez mezer: program se spustí, když napíšeš do chatu knihy

Programuješ v jazyce Python. Opisuj přesně: velká a malá písmena, závorky i mezery na začátku řádku. Žárovka 💡 ukáže celý program po tomhle kroku.

```python
def on_chat():
    pass
player.on_chat("knihy", on_chat)
```

## Krok 2 z 6

Doplň do programu:

- `barvy = ["cervena", "modra", "cervena", "zelena", "cervena", "cervena"]` – seznam barvy; první položka má číslo 0

Celý program po tomhle kroku: žárovka 💡

```python
def on_chat():
    barvy = ["cervena", "modra", "cervena", "zelena", "cervena", "cervena"]
player.on_chat("knihy", on_chat)
```

## Krok 3 z 6

Doplň do programu:

- `strany = [503, 620, 502, 700, 640, 310]` – seznam strany; první položka má číslo 0

Celý program po tomhle kroku: žárovka 💡

```python
def on_chat():
    barvy = ["cervena", "modra", "cervena", "zelena", "cervena", "cervena"]
    strany = [503, 620, 502, 700, 640, 310]
player.on_chat("knihy", on_chat)
```

## Krok 4 z 6

Doplň do programu:

- `for index in range(6):` – zopakuje odsazené řádky 6×

Celý program po tomhle kroku: žárovka 💡

```python
def on_chat():
    barvy = ["cervena", "modra", "cervena", "zelena", "cervena", "cervena"]
    strany = [503, 620, 502, 700, 640, 310]
    for index in range(6):
        pass
player.on_chat("knihy", on_chat)
```

## Krok 5 z 6

Doplň do programu:

- `if barvy[index] == "cervena" and strany[index] > 502:` – když podmínka platí, provede odsazené řádky

Celý program po tomhle kroku: žárovka 💡

```python
def on_chat():
    barvy = ["cervena", "modra", "cervena", "zelena", "cervena", "cervena"]
    strany = [503, 620, 502, 700, 640, 310]
    for index in range(6):
        if barvy[index] == "cervena" and strany[index] > 502:
            pass
player.on_chat("knihy", on_chat)
```

## Krok 6 z 6

Doplň do programu:

- `blocks.place(BOOKSHELF, world(148 + index, -60, -4))` – položí jeden blok na dané místo

Celý program po tomhle kroku: žárovka 💡

```python
def on_chat():
    barvy = ["cervena", "modra", "cervena", "zelena", "cervena", "cervena"]
    strany = [503, 620, 502, 700, 640, 310]
    for index in range(6):
        if barvy[index] == "cervena" and strany[index] > 502:
            blocks.place(BOOKSHELF, world(148 + index, -60, -4))
player.on_chat("knihy", on_chat)
```

## Celý program

Klikni na žárovku 💡: takhle vypadá hotový program. Porovnej ho se svým řádek po řádku. Červeně podtržené místo = překlep. Potom klikni na **Další**.

```python
def on_chat():
    barvy = ["cervena", "modra", "cervena", "zelena", "cervena", "cervena"]
    strany = [503, 620, 502, 700, 640, 310]
    for index in range(6):
        if barvy[index] == "cervena" and strany[index] > 502:
            blocks.place(BOOKSHELF, world(148 + index, -60, -4))
player.on_chat("knihy", on_chat)
```

## Vyzkoušej to ve světě

1. Klikni na zelené ▶ vpravo dole.
2. Zavři Code Builder (Esc).
3. Napiš do chatu **knihy**.

Nic se nestalo? Znovu ▶ a příkaz. Špatný program běží taky, svět sám řekne, co nesedí.

Na zemi leží dvě knihovny: na prvním a na pátém místě. Staví se v růžovém rámečku na zemi.

Dveře zůstaly zavřené? U postavy (Valerian Drake) vyber „Zkontroluj můj úkol“.
