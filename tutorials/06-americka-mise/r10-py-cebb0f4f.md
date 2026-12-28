### @diffs false
### @hideIteration true

# Úkol 11: Zlatý klíč

```template
#
```

```ghost
def on_chat():
    delka = 1
    for index in range(4):
        blocks.fill(GOLD_BLOCK, world(164, -60, -6 + index), world(163 + delka, -60, -6 + index), FillOperation.REPLACE)
        delka = delka * 2
player.on_chat("klic", on_chat)
```

## Úkol 11: Zlatý klíč @showdialog

**Profesor Books:** Vítejte na Harvardu, Caitlyn a Bene. Jsem profesor Books. Tady je klíč od kanceláře profesora McKeeho, jen si ho musíte sami vyrobit podle plánku.

Klíč má čtyři řady. První je dlouhá 1 blok a každá další je dvakrát delší než ta před ní: 1, 2, 4, 8.

Stiskni C a naprogramuj to. Chatový příkaz: klic

## Krok 1 z 5

Začni psát program:

- `def on_chat():` – sem patří program, řádky uvnitř začínají čtyřmi mezerami
- `player.on_chat("klic", on_chat)` – úplně vlevo, bez mezer: program se spustí, když napíšeš do chatu klic

Programuješ v jazyce Python. Opisuj přesně: velká a malá písmena, závorky i mezery na začátku řádku. Žárovka 💡 ukáže celý program po tomhle kroku.

```python
def on_chat():
    pass
player.on_chat("klic", on_chat)
```

## Krok 2 z 5

Doplň do programu:

- `delka = 1` – proměnná delka dostane hodnotu 1

Celý program po tomhle kroku: žárovka 💡

```python
def on_chat():
    delka = 1
player.on_chat("klic", on_chat)
```

## Krok 3 z 5

Doplň do programu:

- `for index in range(4):` – zopakuje odsazené řádky 4×

Celý program po tomhle kroku: žárovka 💡

```python
def on_chat():
    delka = 1
    for index in range(4):
        pass
player.on_chat("klic", on_chat)
```

## Krok 4 z 5

Doplň do programu:

- `blocks.fill(GOLD_BLOCK, world(164, -60, -6 + index), world(163 + delka, -60, -6 + index), FillOperation.REPLACE)` – vyplní bloky od prvního rohu do druhého

Celý program po tomhle kroku: žárovka 💡

```python
def on_chat():
    delka = 1
    for index in range(4):
        blocks.fill(GOLD_BLOCK, world(164, -60, -6 + index), world(163 + delka, -60, -6 + index), FillOperation.REPLACE)
player.on_chat("klic", on_chat)
```

## Krok 5 z 5

Doplň do programu:

- `delka = delka * 2` – výsledek se uloží do proměnné delka

Celý program po tomhle kroku: žárovka 💡

```python
def on_chat():
    delka = 1
    for index in range(4):
        blocks.fill(GOLD_BLOCK, world(164, -60, -6 + index), world(163 + delka, -60, -6 + index), FillOperation.REPLACE)
        delka = delka * 2
player.on_chat("klic", on_chat)
```

## Celý program

Klikni na žárovku 💡: takhle vypadá hotový program. Porovnej ho se svým řádek po řádku. Červeně podtržené místo = překlep. Potom klikni na **Další**.

```python
def on_chat():
    delka = 1
    for index in range(4):
        blocks.fill(GOLD_BLOCK, world(164, -60, -6 + index), world(163 + delka, -60, -6 + index), FillOperation.REPLACE)
        delka = delka * 2
player.on_chat("klic", on_chat)
```

## Vyzkoušej to ve světě

1. Klikni na zelené ▶ vpravo dole.
2. Zavři Code Builder (Esc).
3. Napiš do chatu **klic**.

Nic se nestalo? Znovu ▶ a příkaz. Špatný program běží taky, svět sám řekne, co nesedí.

Na trávníku leží zlatý klíč, každá řada je dvakrát delší. Staví se v růžovém rámečku na zemi.

Dveře zůstaly zavřené? U postavy (Profesor Books) vyber „Zkontroluj můj úkol“.
