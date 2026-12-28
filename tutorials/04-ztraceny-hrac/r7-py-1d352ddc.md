### @diffs false
### @hideIteration true

# Úkol 8: Rozbité schody

```template
#
```

```ghost
def on_chat():
    for index in range(6):
        blocks.fill(BRICKS, world(116 + index, -60, -2), world(116 + index, -60 + index, 2), FillOperation.REPLACE)
player.on_chat("schody", on_chat)
```

## Úkol 8: Rozbité schody @showdialog

**Valerian Drake:** Valerian Drake. Zámečník měnil zámek v sobotu. Zámečníci v sobotu nepracují. A Fox byt koupil před rokem, proč měnit zámek až teď?

Šel za dům k garážím. Ze střechy garáží uvidím do uličky, ale schody jsou rozbité. Postav nové: schod číslo i je vysoký i + 1. Na to je cyklus „pro index od 0 do 5“. Chatový příkaz: schody

## Krok 1 z 5

Začni psát program:

- `def on_chat():` – sem patří program, řádky uvnitř začínají čtyřmi mezerami
- `player.on_chat("schody", on_chat)` – úplně vlevo, bez mezer: program se spustí, když napíšeš do chatu schody

Programuješ v jazyce Python. Opisuj přesně: velká a malá písmena, závorky i mezery na začátku řádku. Žárovka 💡 ukáže celý program po tomhle kroku.

```python
def on_chat():
    pass
player.on_chat("schody", on_chat)
```

## Krok 2 z 5

Doplň do programu:

- `for index in range(6):` – zopakuje odsazené řádky 6×

Celý program po tomhle kroku: žárovka 💡

```python
def on_chat():
    for index in range(6):
        pass
player.on_chat("schody", on_chat)
```

## Krok 3 z 5

Doplň do programu:

- `blocks.fill(BRICKS, world(116, -60, -2), world(116, -60, 2), FillOperation.REPLACE)` – vyplní bloky od prvního rohu do druhého

Celý program po tomhle kroku: žárovka 💡

```python
def on_chat():
    for index in range(6):
        blocks.fill(BRICKS, world(116, -60, -2), world(116, -60, 2), FillOperation.REPLACE)
player.on_chat("schody", on_chat)
```

## Krok 4 z 5

Uprav program, změnily se tyhle řádky:

- `blocks.fill(BRICKS, world(116 + index, -60, -2), world(116 + index, -60, 2), FillOperation.REPLACE)` – vyplní bloky od prvního rohu do druhého

Celý program po tomhle kroku: žárovka 💡

```python
def on_chat():
    for index in range(6):
        blocks.fill(BRICKS, world(116 + index, -60, -2), world(116 + index, -60, 2), FillOperation.REPLACE)
player.on_chat("schody", on_chat)
```

## Krok 5 z 5

Uprav program, změnily se tyhle řádky:

- `blocks.fill(BRICKS, world(116 + index, -60, -2), world(116 + index, -60 + index, 2), FillOperation.REPLACE)` – vyplní bloky od prvního rohu do druhého

Celý program po tomhle kroku: žárovka 💡

```python
def on_chat():
    for index in range(6):
        blocks.fill(BRICKS, world(116 + index, -60, -2), world(116 + index, -60 + index, 2), FillOperation.REPLACE)
player.on_chat("schody", on_chat)
```

## Celý program

Klikni na žárovku 💡: takhle vypadá hotový program. Porovnej ho se svým řádek po řádku. Červeně podtržené místo = překlep. Potom klikni na **Další**.

```python
def on_chat():
    for index in range(6):
        blocks.fill(BRICKS, world(116 + index, -60, -2), world(116 + index, -60 + index, 2), FillOperation.REPLACE)
player.on_chat("schody", on_chat)
```

## Vyzkoušej to ve světě

1. Klikni na zelené ▶ vpravo dole.
2. Zavři Code Builder (Esc).
3. Napiš do chatu **schody**.

Nic se nestalo? Znovu ▶ a příkaz. Špatný program běží taky, svět sám řekne, co nesedí.

Šest cihlových schodů vede od země až na střechu garáží. Starý kámen zmizel. Staví se v růžovém rámečku na zemi.

Dveře zůstaly zavřené? U postavy (Valerian Drake) vyber „Zkontroluj můj úkol“.
