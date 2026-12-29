### @diffs false
### @hideIteration true

# Úkol 9: Baterka v brašně

```template
#
```

```ghost
def on_chat():
    klice = ["mapa", "baterka", "notes"]
    veci = [BOOKSHELF, SEA_LANTERN, WHITE_CONCRETE]
    for index in range(3):
        if klice[index] == "baterka":
            blocks.fill(veci[index], world(132, -60, -4), world(138, -60, -4), FillOperation.REPLACE)
player.on_chat("brasna", on_chat)
```

## Úkol 9: Baterka v brašně @showdialog

**Valerian Drake:** Tady není vidět ani na krok! Naštěstí mám brašnu a v ní baterku. Jen ji najít.

Brašna je slovník: řekneš klíč, třeba baterka, a dostaneš věc. V MakeCode ho uděláme ze dvou seznamů. V jednom jsou jména, v druhém na stejném místě věci. Najdi jméno baterka a rozsviť!

Stiskni C a naprogramuj to. Chatový příkaz: brasna

## Krok 1 z 6

Začni psát program:

- `def on_chat():` – sem patří program, řádky uvnitř začínají čtyřmi mezerami
- `player.on_chat("brasna", on_chat)` – úplně vlevo, bez mezer: program se spustí, když napíšeš do chatu brasna

Programuješ v jazyce Python. Opisuj přesně: velká a malá písmena, závorky i mezery na začátku řádku. Žárovka 💡 ukáže celý program po tomhle kroku.

```python
def on_chat():
    pass
player.on_chat("brasna", on_chat)
```

## Krok 2 z 6

Doplň do programu:

- `klice = ["mapa", "baterka", "notes"]` – seznam klice; první položka má číslo 0

Celý program po tomhle kroku: žárovka 💡

```python
def on_chat():
    klice = ["mapa", "baterka", "notes"]
player.on_chat("brasna", on_chat)
```

## Krok 3 z 6

Doplň do programu:

- `veci = [BOOKSHELF, SEA_LANTERN, WHITE_CONCRETE]` – seznam veci; první položka má číslo 0

Celý program po tomhle kroku: žárovka 💡

```python
def on_chat():
    klice = ["mapa", "baterka", "notes"]
    veci = [BOOKSHELF, SEA_LANTERN, WHITE_CONCRETE]
player.on_chat("brasna", on_chat)
```

## Krok 4 z 6

Doplň do programu:

- `for index in range(3):` – zopakuje odsazené řádky 3×

Celý program po tomhle kroku: žárovka 💡

```python
def on_chat():
    klice = ["mapa", "baterka", "notes"]
    veci = [BOOKSHELF, SEA_LANTERN, WHITE_CONCRETE]
    for index in range(3):
        pass
player.on_chat("brasna", on_chat)
```

## Krok 5 z 6

Doplň do programu:

- `if klice[index] == "baterka":` – když podmínka platí, provede odsazené řádky

Celý program po tomhle kroku: žárovka 💡

```python
def on_chat():
    klice = ["mapa", "baterka", "notes"]
    veci = [BOOKSHELF, SEA_LANTERN, WHITE_CONCRETE]
    for index in range(3):
        if klice[index] == "baterka":
            pass
player.on_chat("brasna", on_chat)
```

## Krok 6 z 6

Doplň do programu:

- `blocks.fill(veci[index], world(132, -60, -4), world(138, -60, -4), FillOperation.REPLACE)` – vyplní bloky od prvního rohu do druhého

Celý program po tomhle kroku: žárovka 💡

```python
def on_chat():
    klice = ["mapa", "baterka", "notes"]
    veci = [BOOKSHELF, SEA_LANTERN, WHITE_CONCRETE]
    for index in range(3):
        if klice[index] == "baterka":
            blocks.fill(veci[index], world(132, -60, -4), world(138, -60, -4), FillOperation.REPLACE)
player.on_chat("brasna", on_chat)
```

## Celý program

Klikni na žárovku 💡: takhle vypadá hotový program. Porovnej ho se svým řádek po řádku. Červeně podtržené místo = překlep. Potom klikni na **Další**.

```python
def on_chat():
    klice = ["mapa", "baterka", "notes"]
    veci = [BOOKSHELF, SEA_LANTERN, WHITE_CONCRETE]
    for index in range(3):
        if klice[index] == "baterka":
            blocks.fill(veci[index], world(132, -60, -4), world(138, -60, -4), FillOperation.REPLACE)
player.on_chat("brasna", on_chat)
```

## Vyzkoušej to ve světě

1. Klikni na zelené ▶ vpravo dole.
2. Zavři Code Builder (Esc).
3. Napiš do chatu **brasna**.

Nic se nestalo? Znovu ▶ a příkaz. Špatný program běží taky, svět sám řekne, co nesedí.

V místnosti svítí řada luceren. Staví se v růžovém rámečku na zemi.

Dveře zůstaly zavřené? U postavy (Valerian Drake) vyber „Zkontroluj můj úkol“.
