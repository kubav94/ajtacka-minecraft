### @diffs false
### @hideIteration true

# Úkol 6: Oko podsvětí

```template
#
```

```ghost
def on_chat():
    barvy = [GOLD_BLOCK, LAPIS_LAZULI_BLOCK, ORANGE_CONCRETE, WHITE_CONCRETE, CYAN_CONCRETE]
    for index in range(5):
        blocks.fill(barvy[index], world(83 + index, -59, -7), world(83 + index, -57, -7), FillOperation.REPLACE)
        blocks.fill(barvy[index], world(93 - index, -59, -7), world(93 - index, -57, -7), FillOperation.REPLACE)
player.on_chat("zrcadlo", on_chat)
```

## Úkol 6: Oko podsvětí @showdialog

**Valerian Drake:** Tady to začalo. Kopie zrcadla Oko podsvětí, zlatý rám a uprostřed tvar oka. Pravé zrcadlo hlídá Egyptské muzeum. Tahle kopie je rozbitá a my ji potřebujeme jako návnadu na pana Nobodyho.

Barvy leží na podlaze před rámem. Ulož je do seznamu a doplň levou stranu oka zleva a pravou zprava. V zrcadle je přece všechno obráceně.

Stiskni C a naprogramuj to. Chatový příkaz: zrcadlo

## Krok 1 z 5

Začni psát program:

- `def on_chat():` – sem patří program, řádky uvnitř začínají čtyřmi mezerami
- `player.on_chat("zrcadlo", on_chat)` – úplně vlevo, bez mezer: program se spustí, když napíšeš do chatu zrcadlo

Programuješ v jazyce Python. Opisuj přesně: velká a malá písmena, závorky i mezery na začátku řádku. Žárovka 💡 ukáže celý program po tomhle kroku.

```python
def on_chat():
    pass
player.on_chat("zrcadlo", on_chat)
```

## Krok 2 z 5

Doplň do programu:

- `barvy = [GOLD_BLOCK, LAPIS_LAZULI_BLOCK, ORANGE_CONCRETE, WHITE_CONCRETE, CYAN_CONCRETE]` – seznam barvy; první položka má číslo 0

Celý program po tomhle kroku: žárovka 💡

```python
def on_chat():
    barvy = [GOLD_BLOCK, LAPIS_LAZULI_BLOCK, ORANGE_CONCRETE, WHITE_CONCRETE, CYAN_CONCRETE]
player.on_chat("zrcadlo", on_chat)
```

## Krok 3 z 5

Doplň do programu:

- `for index in range(5):` – zopakuje odsazené řádky 5×

Celý program po tomhle kroku: žárovka 💡

```python
def on_chat():
    barvy = [GOLD_BLOCK, LAPIS_LAZULI_BLOCK, ORANGE_CONCRETE, WHITE_CONCRETE, CYAN_CONCRETE]
    for index in range(5):
        pass
player.on_chat("zrcadlo", on_chat)
```

## Krok 4 z 5

Doplň do programu:

- `blocks.fill(barvy[index], world(83 + index, -59, -7), world(83 + index, -57, -7), FillOperation.REPLACE)` – vyplní bloky od prvního rohu do druhého

Celý program po tomhle kroku: žárovka 💡

```python
def on_chat():
    barvy = [GOLD_BLOCK, LAPIS_LAZULI_BLOCK, ORANGE_CONCRETE, WHITE_CONCRETE, CYAN_CONCRETE]
    for index in range(5):
        blocks.fill(barvy[index], world(83 + index, -59, -7), world(83 + index, -57, -7), FillOperation.REPLACE)
player.on_chat("zrcadlo", on_chat)
```

## Krok 5 z 5

Doplň do programu:

- `blocks.fill(barvy[index], world(93 - index, -59, -7), world(93 - index, -57, -7), FillOperation.REPLACE)` – vyplní bloky od prvního rohu do druhého

Celý program po tomhle kroku: žárovka 💡

```python
def on_chat():
    barvy = [GOLD_BLOCK, LAPIS_LAZULI_BLOCK, ORANGE_CONCRETE, WHITE_CONCRETE, CYAN_CONCRETE]
    for index in range(5):
        blocks.fill(barvy[index], world(83 + index, -59, -7), world(83 + index, -57, -7), FillOperation.REPLACE)
        blocks.fill(barvy[index], world(93 - index, -59, -7), world(93 - index, -57, -7), FillOperation.REPLACE)
player.on_chat("zrcadlo", on_chat)
```

## Celý program

Klikni na žárovku 💡: takhle vypadá hotový program. Porovnej ho se svým řádek po řádku. Červeně podtržené místo = překlep. Potom klikni na **Další**.

```python
def on_chat():
    barvy = [GOLD_BLOCK, LAPIS_LAZULI_BLOCK, ORANGE_CONCRETE, WHITE_CONCRETE, CYAN_CONCRETE]
    for index in range(5):
        blocks.fill(barvy[index], world(83 + index, -59, -7), world(83 + index, -57, -7), FillOperation.REPLACE)
        blocks.fill(barvy[index], world(93 - index, -59, -7), world(93 - index, -57, -7), FillOperation.REPLACE)
player.on_chat("zrcadlo", on_chat)
```

## Vyzkoušej to ve světě

1. Klikni na zelené ▶ vpravo dole.
2. Zavři Code Builder (Esc).
3. Napiš do chatu **zrcadlo**.

Nic se nestalo? Znovu ▶ a příkaz. Špatný program běží taky, svět sám řekne, co nesedí.

V zlatém rámu je celé oko: vlevo i vpravo stejné barvy a uprostřed černá zornice. Staví se v růžovém rámečku na zemi.

Dveře zůstaly zavřené? U postavy (Valerian Drake) vyber „Zkontroluj můj úkol“.
