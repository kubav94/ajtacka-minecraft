### @diffs false
### @hideIteration true

# Úkol 6: Schránky

```template
#
```

```ghost
def on_chat():
    agent.set_item(LIME_CONCRETE, 64, 1)
    for i in range(12):
        agent.move(FORWARD, 1)
        if agent.inspect(AgentInspection.BLOCK, DOWN) == ORANGE_CONCRETE and agent.inspect(AgentInspection.BLOCK, UP) == AIR:
            agent.place(UP)
player.on_chat("schranky", on_chat)
```

## Úkol 6: Schránky @showdialog

**Sofie:** Chodba domu č. 37. Řada schránek: dole na každé dlaždice, oranžová znamená nálepku s liškou. Nad ní je cedulka se jménem (bílý křemen), nebo nic.

Fox je samotář. Jeho schránka má liščí nálepku A ZÁROVEŇ žádnou cedulku. Agent proletí podél 12 schránek a jen na té pravé položí nad sebe zelený blok. Pozor, nálepku s liškou mají i jiní. Chatový příkaz: schranky

## Krok 1 z 6

Začni psát program:

- `def on_chat():` – sem patří program, řádky uvnitř začínají čtyřmi mezerami
- `player.on_chat("schranky", on_chat)` – úplně vlevo, bez mezer: program se spustí, když napíšeš do chatu schranky

Programuješ v jazyce Python. Opisuj přesně: velká a malá písmena, závorky i mezery na začátku řádku. Žárovka 💡 ukáže celý program po tomhle kroku.

```python
def on_chat():
    pass
player.on_chat("schranky", on_chat)
```

## Krok 2 z 6

Doplň do programu:

- `agent.set_item(LIME_CONCRETE, 64, 1)` – Agent dostane do kapsy 1 bloky LIME_CONCRETE, kusů: 64

Celý program po tomhle kroku: žárovka 💡

```python
def on_chat():
    agent.set_item(LIME_CONCRETE, 64, 1)
player.on_chat("schranky", on_chat)
```

## Krok 3 z 6

Doplň do programu:

- `for i in range(12):` – zopakuje odsazené řádky 12×
- `agent.move(FORWARD, 1)` – Agent jde vpřed, počet kroků: 1

Celý program po tomhle kroku: žárovka 💡

```python
def on_chat():
    agent.set_item(LIME_CONCRETE, 64, 1)
    for i in range(12):
        agent.move(FORWARD, 1)
player.on_chat("schranky", on_chat)
```

## Krok 4 z 6

Doplň do programu:

- `if agent.inspect(AgentInspection.BLOCK, DOWN) == ORANGE_CONCRETE:` – když podmínka platí, provede odsazené řádky

Celý program po tomhle kroku: žárovka 💡

```python
def on_chat():
    agent.set_item(LIME_CONCRETE, 64, 1)
    for i in range(12):
        agent.move(FORWARD, 1)
        if agent.inspect(AgentInspection.BLOCK, DOWN) == ORANGE_CONCRETE:
            pass
player.on_chat("schranky", on_chat)
```

## Krok 5 z 6

Uprav program, změnily se tyhle řádky:

- `if agent.inspect(AgentInspection.BLOCK, DOWN) == ORANGE_CONCRETE and agent.inspect(AgentInspection.BLOCK, UP) == AIR:` – když podmínka platí, provede odsazené řádky

Celý program po tomhle kroku: žárovka 💡

```python
def on_chat():
    agent.set_item(LIME_CONCRETE, 64, 1)
    for i in range(12):
        agent.move(FORWARD, 1)
        if agent.inspect(AgentInspection.BLOCK, DOWN) == ORANGE_CONCRETE and agent.inspect(AgentInspection.BLOCK, UP) == AIR:
            pass
player.on_chat("schranky", on_chat)
```

## Krok 6 z 6

Doplň do programu:

- `agent.place(UP)` – Agent položí blok nahoru

Celý program po tomhle kroku: žárovka 💡

```python
def on_chat():
    agent.set_item(LIME_CONCRETE, 64, 1)
    for i in range(12):
        agent.move(FORWARD, 1)
        if agent.inspect(AgentInspection.BLOCK, DOWN) == ORANGE_CONCRETE and agent.inspect(AgentInspection.BLOCK, UP) == AIR:
            agent.place(UP)
player.on_chat("schranky", on_chat)
```

## Celý program

Klikni na žárovku 💡: takhle vypadá hotový program. Porovnej ho se svým řádek po řádku. Červeně podtržené místo = překlep. Potom klikni na **Další**.

```python
def on_chat():
    agent.set_item(LIME_CONCRETE, 64, 1)
    for i in range(12):
        agent.move(FORWARD, 1)
        if agent.inspect(AgentInspection.BLOCK, DOWN) == ORANGE_CONCRETE and agent.inspect(AgentInspection.BLOCK, UP) == AIR:
            agent.place(UP)
player.on_chat("schranky", on_chat)
```

## Vyzkoušej to ve světě

1. Klikni na zelené ▶ vpravo dole.
2. Zavři Code Builder (Esc).
3. Napiš do chatu **schranky**.

Nic se nestalo? Znovu ▶ a příkaz. Špatný program běží taky, svět sám řekne, co nesedí.

Zelený blok svítí jen nad schránkou číslo 18. Staví se v růžovém rámečku na zemi.

Agent se spletl? U postavy (Sofie) vyber „Obnovit úkol“.

Dveře zůstaly zavřené? U postavy (Sofie) vyber „Zkontroluj můj úkol“.
