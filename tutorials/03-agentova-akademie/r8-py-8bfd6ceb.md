### @diffs false
### @hideIteration true

# Úkol 9: Jen smaragdy

```template
#
```

```ghost
def on_chat():
    for i in range(8):
        agent.move(FORWARD, 1)
        if agent.inspect(AgentInspection.BLOCK, DOWN) == EMERALD_BLOCK:
            agent.destroy(DOWN)
player.on_chat("smaragdy", on_chat)
```

## Úkol 9: Jen smaragdy @showdialog

**Sofie:** V archivu pod vilou leží v podlaze dlaždice: železné a smaragdové. Smaragdové jsou důkazy a ty chceme. Agent se na každé podívá a podle toho se rozhodne.

Opakuj 8×: vpřed o 1; KDYŽ je pod Agentem smaragd, znič ho. Železo nech být. Chatový příkaz: smaragdy

## Krok 1 z 4

Začni psát program:

- `def on_chat():` – sem patří program, řádky uvnitř začínají čtyřmi mezerami
- `player.on_chat("smaragdy", on_chat)` – úplně vlevo, bez mezer: program se spustí, když napíšeš do chatu smaragdy

Programuješ v jazyce Python. Opisuj přesně: velká a malá písmena, závorky i mezery na začátku řádku. Žárovka 💡 ukáže celý program po tomhle kroku.

```python
def on_chat():
    pass
player.on_chat("smaragdy", on_chat)
```

## Krok 2 z 4

Doplň do programu:

- `for i in range(8):` – zopakuje odsazené řádky 8×
- `agent.move(FORWARD, 1)` – Agent jde vpřed, počet kroků: 1

Celý program po tomhle kroku: žárovka 💡

```python
def on_chat():
    for i in range(8):
        agent.move(FORWARD, 1)
player.on_chat("smaragdy", on_chat)
```

## Krok 3 z 4

Doplň do programu:

- `if agent.inspect(AgentInspection.BLOCK, DOWN) == EMERALD_BLOCK:` – když podmínka platí, provede odsazené řádky

Celý program po tomhle kroku: žárovka 💡

```python
def on_chat():
    for i in range(8):
        agent.move(FORWARD, 1)
        if agent.inspect(AgentInspection.BLOCK, DOWN) == EMERALD_BLOCK:
            pass
player.on_chat("smaragdy", on_chat)
```

## Krok 4 z 4

Doplň do programu:

- `agent.destroy(DOWN)` – Agent zničí blok dolů

Celý program po tomhle kroku: žárovka 💡

```python
def on_chat():
    for i in range(8):
        agent.move(FORWARD, 1)
        if agent.inspect(AgentInspection.BLOCK, DOWN) == EMERALD_BLOCK:
            agent.destroy(DOWN)
player.on_chat("smaragdy", on_chat)
```

## Celý program

Klikni na žárovku 💡: takhle vypadá hotový program. Porovnej ho se svým řádek po řádku. Červeně podtržené místo = překlep. Potom klikni na **Další**.

```python
def on_chat():
    for i in range(8):
        agent.move(FORWARD, 1)
        if agent.inspect(AgentInspection.BLOCK, DOWN) == EMERALD_BLOCK:
            agent.destroy(DOWN)
player.on_chat("smaragdy", on_chat)
```

## Vyzkoušej to ve světě

1. Klikni na zelené ▶ vpravo dole.
2. Zavři Code Builder (Esc).
3. Napiš do chatu **smaragdy**.

Nic se nestalo? Znovu ▶ a příkaz. Špatný program běží taky, svět sám řekne, co nesedí.

Smaragdy zmizely, železo zůstalo.

Agent se spletl? U postavy (Sofie) vyber „Obnovit úkol“.

Dveře zůstaly zavřené? U postavy (Sofie) vyber „Zkontroluj můj úkol“.
