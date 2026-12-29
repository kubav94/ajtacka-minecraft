### @diffs false
### @hideIteration true

# Úkol 2: Seznam informací

```template
#
```

```ghost
def on_chat():
    informace = [11]
    informace.append(8)
    informace.append(5)
    informace.append(6)
    informace.append(1)
    blocks.fill(GOLD_BLOCK, world(20, -60, -4), world(19 + len(informace), -60, -4), FillOperation.REPLACE)
player.on_chat("seznam", on_chat)
```

## Úkol 2: Seznam informací @showdialog

**Valerian Drake:** Seznam je jako skříň, která má víc šuplíků. Do prvního jsem dal 11, protože je jedenáct hodin. V pokoji jsme našli čtyři čísla: 8, 5, 6 a 1.

Přidej je na konec seznamu, jedno po druhém. Pak postav zlatou řadu tak dlouhou, kolik má seznam položek. Uvidíme, jestli jsi na nic nezapomněl.

Stiskni C a naprogramuj to. Chatový příkaz: seznam

## Krok 1 z 6

Začni psát program:

- `def on_chat():` – sem patří program, řádky uvnitř začínají čtyřmi mezerami
- `player.on_chat("seznam", on_chat)` – úplně vlevo, bez mezer: program se spustí, když napíšeš do chatu seznam

Programuješ v jazyce Python. Opisuj přesně: velká a malá písmena, závorky i mezery na začátku řádku. Žárovka 💡 ukáže celý program po tomhle kroku.

```python
def on_chat():
    pass
player.on_chat("seznam", on_chat)
```

## Krok 2 z 6

Doplň do programu:

- `informace = [11]` – seznam informace; první položka má číslo 0

Celý program po tomhle kroku: žárovka 💡

```python
def on_chat():
    informace = [11]
player.on_chat("seznam", on_chat)
```

## Krok 3 z 6

Doplň do programu:

- `informace.append(8)` – přidá 8 na konec seznamu informace

Celý program po tomhle kroku: žárovka 💡

```python
def on_chat():
    informace = [11]
    informace.append(8)
player.on_chat("seznam", on_chat)
```

## Krok 4 z 6

Doplň do programu:

- `informace.append(5)` – přidá 5 na konec seznamu informace

Celý program po tomhle kroku: žárovka 💡

```python
def on_chat():
    informace = [11]
    informace.append(8)
    informace.append(5)
player.on_chat("seznam", on_chat)
```

## Krok 5 z 6

Doplň do programu:

- `informace.append(6)` – přidá 6 na konec seznamu informace
- `informace.append(1)` – přidá 1 na konec seznamu informace

Celý program po tomhle kroku: žárovka 💡

```python
def on_chat():
    informace = [11]
    informace.append(8)
    informace.append(5)
    informace.append(6)
    informace.append(1)
player.on_chat("seznam", on_chat)
```

## Krok 6 z 6

Doplň do programu:

- `blocks.fill(GOLD_BLOCK, world(20, -60, -4), world(19 + len(informace), -60, -4), FillOperation.REPLACE)` – vyplní bloky od prvního rohu do druhého

Celý program po tomhle kroku: žárovka 💡

```python
def on_chat():
    informace = [11]
    informace.append(8)
    informace.append(5)
    informace.append(6)
    informace.append(1)
    blocks.fill(GOLD_BLOCK, world(20, -60, -4), world(19 + len(informace), -60, -4), FillOperation.REPLACE)
player.on_chat("seznam", on_chat)
```

## Celý program

Klikni na žárovku 💡: takhle vypadá hotový program. Porovnej ho se svým řádek po řádku. Červeně podtržené místo = překlep. Potom klikni na **Další**.

```python
def on_chat():
    informace = [11]
    informace.append(8)
    informace.append(5)
    informace.append(6)
    informace.append(1)
    blocks.fill(GOLD_BLOCK, world(20, -60, -4), world(19 + len(informace), -60, -4), FillOperation.REPLACE)
player.on_chat("seznam", on_chat)
```

## Vyzkoušej to ve světě

1. Klikni na zelené ▶ vpravo dole.
2. Zavři Code Builder (Esc).
3. Napiš do chatu **seznam**.

Nic se nestalo? Znovu ▶ a příkaz. Špatný program běží taky, svět sám řekne, co nesedí.

Na zemi leží pět zlatých bloků. Staví se v růžovém rámečku na zemi.

Dveře zůstaly zavřené? U postavy (Valerian Drake) vyber „Zkontroluj můj úkol“.
