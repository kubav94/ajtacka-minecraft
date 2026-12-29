### @diffs false
### @hideIteration true

# Úkol 1: Kufr do Káhiry

```template
#
```

```ghost
def on_chat():
    dny = 4
    trenky = dny + 1
    fusekle = dny * 2
    blocks.fill(WOOL, world(4, -60, -4), world(3 + trenky, -60, -4), FillOperation.REPLACE)
    blocks.fill(BLUE_CONCRETE, world(4, -60, -2), world(3 + fusekle, -60, -2), FillOperation.REPLACE)
player.on_chat("kufr", on_chat)
```

## Úkol 1: Kufr do Káhiry @showdialog

**Valerian Drake:** Jsem v hotelu v Káhiře a mám divný pocit, že jsem si sbalil málo prádla. Zůstanu tu 4 dny.

Na každý den potřebuju jedny trenky a k tomu jedny navíc. Fusekle beru po kusech, na každý den dvě. Nech to spočítat program a vylož všechno do dvou řad: trenky z bílé vlny, fusekle z modrého betonu.

Stiskni C a naprogramuj to. Chatový příkaz: kufr

## Krok 1 z 6

Začni psát program:

- `def on_chat():` – sem patří program, řádky uvnitř začínají čtyřmi mezerami
- `player.on_chat("kufr", on_chat)` – úplně vlevo, bez mezer: program se spustí, když napíšeš do chatu kufr

Programuješ v jazyce Python. Opisuj přesně: velká a malá písmena, závorky i mezery na začátku řádku. Žárovka 💡 ukáže celý program po tomhle kroku.

```python
def on_chat():
    pass
player.on_chat("kufr", on_chat)
```

## Krok 2 z 6

Doplň do programu:

- `dny = 4` – proměnná dny dostane hodnotu 4

Celý program po tomhle kroku: žárovka 💡

```python
def on_chat():
    dny = 4
player.on_chat("kufr", on_chat)
```

## Krok 3 z 6

Doplň do programu:

- `trenky = dny + 1` – výsledek se uloží do proměnné trenky

Celý program po tomhle kroku: žárovka 💡

```python
def on_chat():
    dny = 4
    trenky = dny + 1
player.on_chat("kufr", on_chat)
```

## Krok 4 z 6

Doplň do programu:

- `fusekle = dny * 2` – výsledek se uloží do proměnné fusekle

Celý program po tomhle kroku: žárovka 💡

```python
def on_chat():
    dny = 4
    trenky = dny + 1
    fusekle = dny * 2
player.on_chat("kufr", on_chat)
```

## Krok 5 z 6

Doplň do programu:

- `blocks.fill(WOOL, world(4, -60, -4), world(3 + trenky, -60, -4), FillOperation.REPLACE)` – vyplní bloky od prvního rohu do druhého

Celý program po tomhle kroku: žárovka 💡

```python
def on_chat():
    dny = 4
    trenky = dny + 1
    fusekle = dny * 2
    blocks.fill(WOOL, world(4, -60, -4), world(3 + trenky, -60, -4), FillOperation.REPLACE)
player.on_chat("kufr", on_chat)
```

## Krok 6 z 6

Doplň do programu:

- `blocks.fill(BLUE_CONCRETE, world(4, -60, -2), world(3 + fusekle, -60, -2), FillOperation.REPLACE)` – vyplní bloky od prvního rohu do druhého

Celý program po tomhle kroku: žárovka 💡

```python
def on_chat():
    dny = 4
    trenky = dny + 1
    fusekle = dny * 2
    blocks.fill(WOOL, world(4, -60, -4), world(3 + trenky, -60, -4), FillOperation.REPLACE)
    blocks.fill(BLUE_CONCRETE, world(4, -60, -2), world(3 + fusekle, -60, -2), FillOperation.REPLACE)
player.on_chat("kufr", on_chat)
```

## Celý program

Klikni na žárovku 💡: takhle vypadá hotový program. Porovnej ho se svým řádek po řádku. Červeně podtržené místo = překlep. Potom klikni na **Další**.

```python
def on_chat():
    dny = 4
    trenky = dny + 1
    fusekle = dny * 2
    blocks.fill(WOOL, world(4, -60, -4), world(3 + trenky, -60, -4), FillOperation.REPLACE)
    blocks.fill(BLUE_CONCRETE, world(4, -60, -2), world(3 + fusekle, -60, -2), FillOperation.REPLACE)
player.on_chat("kufr", on_chat)
```

## Vyzkoušej to ve světě

1. Klikni na zelené ▶ vpravo dole.
2. Zavři Code Builder (Esc).
3. Napiš do chatu **kufr**.

Nic se nestalo? Znovu ▶ a příkaz. Špatný program běží taky, svět sám řekne, co nesedí.

Leží tu 5 bílých a 8 modrých bloků. Staví se v růžovém rámečku na zemi.

Dveře zůstaly zavřené? U postavy (Valerian Drake) vyber „Zkontroluj můj úkol“.
