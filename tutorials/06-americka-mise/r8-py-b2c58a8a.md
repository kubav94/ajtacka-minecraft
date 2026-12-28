### @diffs false
### @hideIteration true

# Úkol 9: Galerie Chelsea

```template
#
```

```ghost
def on_chat():
    barvy = [BLUE_CONCRETE, YELLOW_CONCRETE, RED_CONCRETE]
    for index in range(3):
        blocks.fill(barvy[index], world(132 + index, -60 + index, -5), world(140 - index, -56 - index, -5), FillOperation.REPLACE)
player.on_chat("obraz", on_chat)
```

## Úkol 9: Galerie Chelsea @showdialog

**Valerian Drake:** Galerie Chelsea. Recepční říká, že vypadám jako detektiv z filmu. Pomůže nám, ale na oplátku chce opravit obraz: z plátna zbyl jen prázdný stojan.

Obraz jsou tři obdélníky na sobě. Velký modrý, na něm menší žlutý a uprostřed červený. Každý je z každé strany o jeden blok menší.

Stiskni C a naprogramuj to. Chatový příkaz: obraz

## Krok 1 z 5

Začni psát program:

- `def on_chat():` – sem patří program, řádky uvnitř začínají čtyřmi mezerami
- `player.on_chat("obraz", on_chat)` – úplně vlevo, bez mezer: program se spustí, když napíšeš do chatu obraz

Programuješ v jazyce Python. Opisuj přesně: velká a malá písmena, závorky i mezery na začátku řádku. Žárovka 💡 ukáže celý program po tomhle kroku.

```python
def on_chat():
    pass
player.on_chat("obraz", on_chat)
```

## Krok 2 z 5

Doplň do programu:

- `barvy = [BLUE_CONCRETE, YELLOW_CONCRETE, RED_CONCRETE]` – seznam barvy; první položka má číslo 0

Celý program po tomhle kroku: žárovka 💡

```python
def on_chat():
    barvy = [BLUE_CONCRETE, YELLOW_CONCRETE, RED_CONCRETE]
player.on_chat("obraz", on_chat)
```

## Krok 3 z 5

Doplň do programu:

- `for index in range(3):` – zopakuje odsazené řádky 3×

Celý program po tomhle kroku: žárovka 💡

```python
def on_chat():
    barvy = [BLUE_CONCRETE, YELLOW_CONCRETE, RED_CONCRETE]
    for index in range(3):
        pass
player.on_chat("obraz", on_chat)
```

## Krok 4 z 5

Doplň do programu:

- `blocks.fill(barvy[index], world(132 + index, -60 + index, -5), world(140, -56, -5), FillOperation.REPLACE)` – vyplní bloky od prvního rohu do druhého

Celý program po tomhle kroku: žárovka 💡

```python
def on_chat():
    barvy = [BLUE_CONCRETE, YELLOW_CONCRETE, RED_CONCRETE]
    for index in range(3):
        blocks.fill(barvy[index], world(132 + index, -60 + index, -5), world(140, -56, -5), FillOperation.REPLACE)
player.on_chat("obraz", on_chat)
```

## Krok 5 z 5

Uprav program, změnily se tyhle řádky:

- `blocks.fill(barvy[index], world(132 + index, -60 + index, -5), world(140 - index, -56 - index, -5), FillOperation.REPLACE)` – vyplní bloky od prvního rohu do druhého

Celý program po tomhle kroku: žárovka 💡

```python
def on_chat():
    barvy = [BLUE_CONCRETE, YELLOW_CONCRETE, RED_CONCRETE]
    for index in range(3):
        blocks.fill(barvy[index], world(132 + index, -60 + index, -5), world(140 - index, -56 - index, -5), FillOperation.REPLACE)
player.on_chat("obraz", on_chat)
```

## Celý program

Klikni na žárovku 💡: takhle vypadá hotový program. Porovnej ho se svým řádek po řádku. Červeně podtržené místo = překlep. Potom klikni na **Další**.

```python
def on_chat():
    barvy = [BLUE_CONCRETE, YELLOW_CONCRETE, RED_CONCRETE]
    for index in range(3):
        blocks.fill(barvy[index], world(132 + index, -60 + index, -5), world(140 - index, -56 - index, -5), FillOperation.REPLACE)
player.on_chat("obraz", on_chat)
```

## Vyzkoušej to ve světě

1. Klikni na zelené ▶ vpravo dole.
2. Zavři Code Builder (Esc).
3. Napiš do chatu **obraz**.

Nic se nestalo? Znovu ▶ a příkaz. Špatný program běží taky, svět sám řekne, co nesedí.

Na stojanu je modrý obraz se žlutým rámem uvnitř a červeným středem. Staví se v růžovém rámečku na zemi.

Dveře zůstaly zavřené? U postavy (Valerian Drake) vyber „Zkontroluj můj úkol“.
