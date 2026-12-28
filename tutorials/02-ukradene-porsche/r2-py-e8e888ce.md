### @diffs false
### @hideIteration true

# Úkol 3: Které stopy jsou pravé

```template
#
```

```ghost
def on_chat():
    for i in range(9):
        agent.move(FORWARD, 1)
        if agent.inspect(AgentInspection.BLOCK, DOWN) == GOLD_BLOCK:
            agent.destroy(DOWN)
player.on_chat("hledej", on_chat)
```

## Úkol 3: Které stopy jsou pravé @showdialog

**Ben:** Valerian našel modré auto, ale SPZ je jiná. Zloděj ji vyměnil. Jenže na zemi zůstaly stopy: zlaté dlaždice jsou nálepky ze Zootropolis, které zloději spadly. Železné jsou obyčejné dlaždice.

Agent projde 9 dlaždic. Pod každou se podívá: když je pod ním zlato, sebere ho jako důkaz. Železo nechá ležet. Chatový příkaz: hledej

## Krok 1 z 4

Začni psát program:

- `def on_chat():` – sem patří program, řádky uvnitř začínají čtyřmi mezerami
- `player.on_chat("hledej", on_chat)` – úplně vlevo, bez mezer: program se spustí, když napíšeš do chatu hledej

Programuješ v jazyce Python. Opisuj přesně: velká a malá písmena, závorky i mezery na začátku řádku. Žárovka 💡 ukáže celý program po tomhle kroku.

```python
def on_chat():
    pass
player.on_chat("hledej", on_chat)
```

## Krok 2 z 4

Doplň do programu:

- `for i in range(9):` – zopakuje odsazené řádky 9×
- `agent.move(FORWARD, 1)` – Agent jde vpřed, počet kroků: 1

Celý program po tomhle kroku: žárovka 💡

```python
def on_chat():
    for i in range(9):
        agent.move(FORWARD, 1)
player.on_chat("hledej", on_chat)
```

## Krok 3 z 4

Doplň do programu:

- `if agent.inspect(AgentInspection.BLOCK, DOWN) == GOLD_BLOCK:` – když podmínka platí, provede odsazené řádky

Celý program po tomhle kroku: žárovka 💡

```python
def on_chat():
    for i in range(9):
        agent.move(FORWARD, 1)
        if agent.inspect(AgentInspection.BLOCK, DOWN) == GOLD_BLOCK:
            pass
player.on_chat("hledej", on_chat)
```

## Krok 4 z 4

Doplň do programu:

- `agent.destroy(DOWN)` – Agent zničí blok dolů

Celý program po tomhle kroku: žárovka 💡

```python
def on_chat():
    for i in range(9):
        agent.move(FORWARD, 1)
        if agent.inspect(AgentInspection.BLOCK, DOWN) == GOLD_BLOCK:
            agent.destroy(DOWN)
player.on_chat("hledej", on_chat)
```

## Celý program

Klikni na žárovku 💡: takhle vypadá hotový program. Porovnej ho se svým řádek po řádku. Červeně podtržené místo = překlep. Potom klikni na **Další**.

```python
def on_chat():
    for i in range(9):
        agent.move(FORWARD, 1)
        if agent.inspect(AgentInspection.BLOCK, DOWN) == GOLD_BLOCK:
            agent.destroy(DOWN)
player.on_chat("hledej", on_chat)
```

## Vyzkoušej to ve světě

1. Klikni na zelené ▶ vpravo dole.
2. Zavři Code Builder (Esc).
3. Napiš do chatu **hledej**.

Nic se nestalo? Znovu ▶ a příkaz. Špatný program běží taky, svět sám řekne, co nesedí.

Zlaté dlaždice zmizely, železné zůstaly.

Agent se spletl? U postavy (Ben) vyber „Obnovit úkol“.

Dveře zůstaly zavřené? U postavy (Ben) vyber „Zkontroluj můj úkol“.
