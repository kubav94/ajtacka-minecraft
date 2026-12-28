### @diffs false
### @hideIteration true

# Úkol 9: Pozorovatelna

```template
#
```

```ghost
def on_chat():
    blocks.fill(PLANKS_SPRUCE, pos(3, -1, -3), pos(9, 3, 3), FillOperation.HOLLOW)
    blocks.fill(GLASS, pos(5, 1, -3), pos(7, 1, -3), FillOperation.REPLACE)
    blocks.fill(AIR, pos(3, 0, 0), pos(3, 1, 0), FillOperation.REPLACE)
    blocks.place(SEA_LANTERN, pos(6, 3, 0))
player.on_chat("ukryt", on_chat)
```

## Úkol 9: Pozorovatelna @showdialog

**Ben:** Valerian bude čekat u skrýše se skrytou kamerou, kterou jsem vytiskl na 3D tiskárně. Ve zdi uličky září zlatá cihla: tam je klíč.

Postav mu pozorovatelnu. Stoupni si na žlutou dlaždici: program staví podle tvé pozice (~ ~ ~). Jeden dutý kvádr ze smrkových prken, okno do uličky, dveře a světlo ve střeše. Chatový příkaz: ukryt

## Krok 1 z 6

Začni psát program:

- `def on_chat():` – sem patří program, řádky uvnitř začínají čtyřmi mezerami
- `player.on_chat("ukryt", on_chat)` – úplně vlevo, bez mezer: program se spustí, když napíšeš do chatu ukryt

Programuješ v jazyce Python. Opisuj přesně: velká a malá písmena, závorky i mezery na začátku řádku. Žárovka 💡 ukáže celý program po tomhle kroku.

```python
def on_chat():
    pass
player.on_chat("ukryt", on_chat)
```

## Krok 2 z 6

Doplň do programu:

- `blocks.fill(PLANKS_SPRUCE, pos(3, -1, -3), pos(9, 3, 3), FillOperation.REPLACE)` – vyplní bloky od prvního rohu do druhého

Celý program po tomhle kroku: žárovka 💡

```python
def on_chat():
    blocks.fill(PLANKS_SPRUCE, pos(3, -1, -3), pos(9, 3, 3), FillOperation.REPLACE)
player.on_chat("ukryt", on_chat)
```

## Krok 3 z 6

Uprav program, změnily se tyhle řádky:

- `blocks.fill(PLANKS_SPRUCE, pos(3, -1, -3), pos(9, 3, 3), FillOperation.HOLLOW)` – vyplní bloky od prvního rohu do druhého

Celý program po tomhle kroku: žárovka 💡

```python
def on_chat():
    blocks.fill(PLANKS_SPRUCE, pos(3, -1, -3), pos(9, 3, 3), FillOperation.HOLLOW)
player.on_chat("ukryt", on_chat)
```

## Krok 4 z 6

Doplň do programu:

- `blocks.fill(GLASS, pos(5, 1, -3), pos(7, 1, -3), FillOperation.REPLACE)` – vyplní bloky od prvního rohu do druhého

Celý program po tomhle kroku: žárovka 💡

```python
def on_chat():
    blocks.fill(PLANKS_SPRUCE, pos(3, -1, -3), pos(9, 3, 3), FillOperation.HOLLOW)
    blocks.fill(GLASS, pos(5, 1, -3), pos(7, 1, -3), FillOperation.REPLACE)
player.on_chat("ukryt", on_chat)
```

## Krok 5 z 6

Doplň do programu:

- `blocks.fill(AIR, pos(3, 0, 0), pos(3, 1, 0), FillOperation.REPLACE)` – vyplní bloky od prvního rohu do druhého

Celý program po tomhle kroku: žárovka 💡

```python
def on_chat():
    blocks.fill(PLANKS_SPRUCE, pos(3, -1, -3), pos(9, 3, 3), FillOperation.HOLLOW)
    blocks.fill(GLASS, pos(5, 1, -3), pos(7, 1, -3), FillOperation.REPLACE)
    blocks.fill(AIR, pos(3, 0, 0), pos(3, 1, 0), FillOperation.REPLACE)
player.on_chat("ukryt", on_chat)
```

## Krok 6 z 6

Doplň do programu:

- `blocks.place(SEA_LANTERN, pos(6, 3, 0))` – položí jeden blok na dané místo

Celý program po tomhle kroku: žárovka 💡

```python
def on_chat():
    blocks.fill(PLANKS_SPRUCE, pos(3, -1, -3), pos(9, 3, 3), FillOperation.HOLLOW)
    blocks.fill(GLASS, pos(5, 1, -3), pos(7, 1, -3), FillOperation.REPLACE)
    blocks.fill(AIR, pos(3, 0, 0), pos(3, 1, 0), FillOperation.REPLACE)
    blocks.place(SEA_LANTERN, pos(6, 3, 0))
player.on_chat("ukryt", on_chat)
```

## Celý program

Klikni na žárovku 💡: takhle vypadá hotový program. Porovnej ho se svým řádek po řádku. Červeně podtržené místo = překlep. Potom klikni na **Další**.

```python
def on_chat():
    blocks.fill(PLANKS_SPRUCE, pos(3, -1, -3), pos(9, 3, 3), FillOperation.HOLLOW)
    blocks.fill(GLASS, pos(5, 1, -3), pos(7, 1, -3), FillOperation.REPLACE)
    blocks.fill(AIR, pos(3, 0, 0), pos(3, 1, 0), FillOperation.REPLACE)
    blocks.place(SEA_LANTERN, pos(6, 3, 0))
player.on_chat("ukryt", on_chat)
```

## Vyzkoušej to ve světě

1. Klikni na zelené ▶ vpravo dole.
2. Zavři Code Builder (Esc).
3. Napiš do chatu **ukryt**.

Nic se nestalo? Znovu ▶ a příkaz. Špatný program běží taky, svět sám řekne, co nesedí.

Stojí dřevěná pozorovatelna s oknem do uličky, dveřmi k tobě a světlem ve střeše. Staví se v růžovém rámečku na zemi.

Dveře zůstaly zavřené? U postavy (Ben) vyber „Zkontroluj můj úkol“.
