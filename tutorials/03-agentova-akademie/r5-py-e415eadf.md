### @diffs false
### @hideIteration true

# Úkol 6: Schody k terase

```template
#
```

```ghost
def on_chat():
    for i in range(3):
        agent.move(UP, 1)
        agent.move(FORWARD, 1)
player.on_chat("vystup", on_chat)
```

## Úkol 6: Schody k terase @showdialog

**Ben:** Garáže mají terasu, kam se jde po schodech. Schod je vždycky nahoru a kousek dopředu. Cyklus „opakuj 3krát“ udělá všechny tři stejně.

Agent má vystoupat po třech schodech a postavit se na zelenou značku nahoře. Chatový příkaz: vystup

## Krok 1 z 3

Začni psát program:

- `def on_chat():` – sem patří program, řádky uvnitř začínají čtyřmi mezerami
- `player.on_chat("vystup", on_chat)` – úplně vlevo, bez mezer: program se spustí, když napíšeš do chatu vystup

Programuješ v jazyce Python. Opisuj přesně: velká a malá písmena, závorky i mezery na začátku řádku. Žárovka 💡 ukáže celý program po tomhle kroku.

```python
def on_chat():
    pass
player.on_chat("vystup", on_chat)
```

## Krok 2 z 3

Doplň do programu:

- `for i in range(3):` – zopakuje odsazené řádky 3×

Celý program po tomhle kroku: žárovka 💡

```python
def on_chat():
    for i in range(3):
        pass
player.on_chat("vystup", on_chat)
```

## Krok 3 z 3

Doplň do programu:

- `agent.move(UP, 1)` – Agent jde nahoru, počet kroků: 1
- `agent.move(FORWARD, 1)` – Agent jde vpřed, počet kroků: 1

Celý program po tomhle kroku: žárovka 💡

```python
def on_chat():
    for i in range(3):
        agent.move(UP, 1)
        agent.move(FORWARD, 1)
player.on_chat("vystup", on_chat)
```

## Celý program

Klikni na žárovku 💡: takhle vypadá hotový program. Porovnej ho se svým řádek po řádku. Červeně podtržené místo = překlep. Potom klikni na **Další**.

```python
def on_chat():
    for i in range(3):
        agent.move(UP, 1)
        agent.move(FORWARD, 1)
player.on_chat("vystup", on_chat)
```

## Vyzkoušej to ve světě

1. Klikni na zelené ▶ vpravo dole.
2. Zavři Code Builder (Esc).
3. Napiš do chatu **vystup**.

Nic se nestalo? Znovu ▶ a příkaz. Špatný program běží taky, svět sám řekne, co nesedí.

Agent stojí nahoře na zelené značce.

Agent se spletl? U postavy (Ben) vyber „Obnovit úkol“.

Dveře zůstaly zavřené? U postavy (Ben) vyber „Zkontroluj můj úkol“.
