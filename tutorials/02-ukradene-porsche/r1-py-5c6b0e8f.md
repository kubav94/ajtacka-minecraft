### @diffs false
### @hideIteration true

# Úkol 2: Výmoly před garážemi

```template
#
```

```ghost
def on_chat():
    agent.set_item(PLANKS_OAK, 64, 1)
    for i in range(3):
        agent.move(FORWARD, 3)
        agent.place(DOWN)
player.on_chat("oprav", on_chat)
```

## Úkol 2: Výmoly před garážemi @showdialog

**Sofie:** Před třemi garážemi jsou v silnici tři díry. Valerian by si v nich ulomil kolo. Agent je zalátá prkny.

Výmoly jsou vždycky po 3 krocích. Místo abys psal stejné bloky třikrát, použij cyklus: opakuj 3krát „vpřed o 3“ a „umísti dolů“. Chatový příkaz: oprav

## Krok 1 z 4

Začni psát program:

- `def on_chat():` – sem patří program, řádky uvnitř začínají čtyřmi mezerami
- `player.on_chat("oprav", on_chat)` – úplně vlevo, bez mezer: program se spustí, když napíšeš do chatu oprav

Programuješ v jazyce Python. Opisuj přesně: velká a malá písmena, závorky i mezery na začátku řádku. Žárovka 💡 ukáže celý program po tomhle kroku.

```python
def on_chat():
    pass
player.on_chat("oprav", on_chat)
```

## Krok 2 z 4

Doplň do programu:

- `agent.set_item(PLANKS_OAK, 64, 1)` – Agent dostane do kapsy 1 bloky PLANKS_OAK, kusů: 64

Celý program po tomhle kroku: žárovka 💡

```python
def on_chat():
    agent.set_item(PLANKS_OAK, 64, 1)
player.on_chat("oprav", on_chat)
```

## Krok 3 z 4

Doplň do programu:

- `for i in range(3):` – zopakuje odsazené řádky 3×

Celý program po tomhle kroku: žárovka 💡

```python
def on_chat():
    agent.set_item(PLANKS_OAK, 64, 1)
    for i in range(3):
        pass
player.on_chat("oprav", on_chat)
```

## Krok 4 z 4

Doplň do programu:

- `agent.move(FORWARD, 3)` – Agent jde vpřed, počet kroků: 3
- `agent.place(DOWN)` – Agent položí blok dolů

Celý program po tomhle kroku: žárovka 💡

```python
def on_chat():
    agent.set_item(PLANKS_OAK, 64, 1)
    for i in range(3):
        agent.move(FORWARD, 3)
        agent.place(DOWN)
player.on_chat("oprav", on_chat)
```

## Celý program

Klikni na žárovku 💡: takhle vypadá hotový program. Porovnej ho se svým řádek po řádku. Červeně podtržené místo = překlep. Potom klikni na **Další**.

```python
def on_chat():
    agent.set_item(PLANKS_OAK, 64, 1)
    for i in range(3):
        agent.move(FORWARD, 3)
        agent.place(DOWN)
player.on_chat("oprav", on_chat)
```

## Vyzkoušej to ve světě

1. Klikni na zelené ▶ vpravo dole.
2. Zavři Code Builder (Esc).
3. Napiš do chatu **oprav**.

Nic se nestalo? Znovu ▶ a příkaz. Špatný program běží taky, svět sám řekne, co nesedí.

Ve všech třech výmolech je blok. Staví se v růžovém rámečku na zemi.

Agent se spletl? U postavy (Sofie) vyber „Obnovit úkol“.

Dveře zůstaly zavřené? U postavy (Sofie) vyber „Zkontroluj můj úkol“.
