### @diffs false
### @hideIteration true

# Úkol 20: Velká zkouška

```template
#
```

```ghost
def vez(vyska):
    for i in range(vyska):
        agent.place(DOWN)
        agent.move(UP, 1)

def on_chat():
    agent.set_item(PLANKS_OAK, 64, 1)
    for i in range(10):
        agent.move(FORWARD, 1)
        if agent.inspect(AgentInspection.BLOCK, DOWN) == GOLD_BLOCK:
            agent.destroy(DOWN)
        elif agent.inspect(AgentInspection.BLOCK, DOWN) == AIR:
            agent.place(DOWN)
    agent.move(FORWARD, 1)
    vez(3)
player.on_chat("zkouska", on_chat)
```

## Úkol 20: Velká zkouška @showdialog

**Valerian Drake:** Valerian Drake. Poslední zkouška. Agent má projít trať, jak se patří: zlato (důkaz) sebrat, díry zalátat, železo nechat. A na konci, kde je jedna díra navíc, postavit věž o výšce 3, aby ji bylo vidět z dálky.

Děláš to v cyklu s podmínkami a funkcí vez(vyska). Chatový příkaz: zkouska

## Krok 1 z 4

Začni psát program:

- `def vez(vyska):` – vlastní funkce vez, dostane: vyska
- `for i in range(vyska):` – zopakuje odsazené řádky vyska×
- `agent.place(DOWN)` – Agent položí blok dolů
- `agent.move(UP, 1)` – Agent jde nahoru, počet kroků: 1

Programuješ v jazyce Python. Opisuj přesně: velká a malá písmena, závorky i mezery na začátku řádku. Žárovka 💡 ukáže celý program po tomhle kroku.

```python
def vez(vyska):
    for i in range(vyska):
        agent.place(DOWN)
        agent.move(UP, 1)
```

## Krok 2 z 4

Doplň do programu:

- `def on_chat():` – sem patří program, řádky uvnitř začínají čtyřmi mezerami
- `agent.set_item(PLANKS_OAK, 64, 1)` – Agent dostane do kapsy 1 bloky PLANKS_OAK, kusů: 64
- `for i in range(10):` – zopakuje odsazené řádky 10×
- `agent.move(FORWARD, 1)` – Agent jde vpřed, počet kroků: 1
- `player.on_chat("zkouska", on_chat)` – úplně vlevo, bez mezer: program se spustí, když napíšeš do chatu zkouska

Celý program po tomhle kroku: žárovka 💡

```python
def vez(vyska):
    for i in range(vyska):
        agent.place(DOWN)
        agent.move(UP, 1)

def on_chat():
    agent.set_item(PLANKS_OAK, 64, 1)
    for i in range(10):
        agent.move(FORWARD, 1)
player.on_chat("zkouska", on_chat)
```

## Krok 3 z 4

Doplň do programu:

- `if agent.inspect(AgentInspection.BLOCK, DOWN) == GOLD_BLOCK:` – když podmínka platí, provede odsazené řádky, jinak ty za else
- `agent.destroy(DOWN)` – Agent zničí blok dolů
- `elif agent.inspect(AgentInspection.BLOCK, DOWN) == AIR:` – další možnost, když předchozí podmínka neplatila
- `agent.place(DOWN)` – Agent položí blok dolů

Celý program po tomhle kroku: žárovka 💡

```python
def vez(vyska):
    for i in range(vyska):
        agent.place(DOWN)
        agent.move(UP, 1)

def on_chat():
    agent.set_item(PLANKS_OAK, 64, 1)
    for i in range(10):
        agent.move(FORWARD, 1)
        if agent.inspect(AgentInspection.BLOCK, DOWN) == GOLD_BLOCK:
            agent.destroy(DOWN)
        elif agent.inspect(AgentInspection.BLOCK, DOWN) == AIR:
            agent.place(DOWN)
player.on_chat("zkouska", on_chat)
```

## Krok 4 z 4

Doplň do programu:

- `agent.move(FORWARD, 1)` – Agent jde vpřed, počet kroků: 1
- `vez(3)` – zavolá funkci vez

Celý program po tomhle kroku: žárovka 💡

```python
def vez(vyska):
    for i in range(vyska):
        agent.place(DOWN)
        agent.move(UP, 1)

def on_chat():
    agent.set_item(PLANKS_OAK, 64, 1)
    for i in range(10):
        agent.move(FORWARD, 1)
        if agent.inspect(AgentInspection.BLOCK, DOWN) == GOLD_BLOCK:
            agent.destroy(DOWN)
        elif agent.inspect(AgentInspection.BLOCK, DOWN) == AIR:
            agent.place(DOWN)
    agent.move(FORWARD, 1)
    vez(3)
player.on_chat("zkouska", on_chat)
```

## Celý program

Klikni na žárovku 💡: takhle vypadá hotový program. Porovnej ho se svým řádek po řádku. Červeně podtržené místo = překlep. Potom klikni na **Další**.

```python
def vez(vyska):
    for i in range(vyska):
        agent.place(DOWN)
        agent.move(UP, 1)

def on_chat():
    agent.set_item(PLANKS_OAK, 64, 1)
    for i in range(10):
        agent.move(FORWARD, 1)
        if agent.inspect(AgentInspection.BLOCK, DOWN) == GOLD_BLOCK:
            agent.destroy(DOWN)
        elif agent.inspect(AgentInspection.BLOCK, DOWN) == AIR:
            agent.place(DOWN)
    agent.move(FORWARD, 1)
    vez(3)
player.on_chat("zkouska", on_chat)
```

## Vyzkoušej to ve světě

1. Klikni na zelené ▶ vpravo dole.
2. Zavři Code Builder (Esc).
3. Napiš do chatu **zkouska**.

Nic se nestalo? Znovu ▶ a příkaz. Špatný program běží taky, svět sám řekne, co nesedí.

Trať je hotová a na konci stojí věž o výšce 3. Staví se v růžovém rámečku na zemi.

Agent se spletl? U postavy (Valerian Drake) vyber „Obnovit úkol“.

Dveře zůstaly zavřené? U postavy (Valerian Drake) vyber „Zkontroluj můj úkol“.
