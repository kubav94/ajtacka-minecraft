### @diffs false
### @hideIteration true

# Úkol 4: Hádanka Sfingy

```template
#
```

```ghost
def on_chat():
    pocet = 0
    for i in range(12):
        agent.move(FORWARD, 1)
        if agent.inspect(AgentInspection.BLOCK, DOWN) == LAPIS_LAZULI_BLOCK:
            pocet += 1
    blocks.fill(LAPIS_LAZULI_BLOCK, world(60, -60, 5), world(60, -61 + pocet, 5), FillOperation.REPLACE)
player.on_chat("sfinga", on_chat)
```

## Úkol 4: Hádanka Sfingy @showdialog

**Caitlyn McKee:** Jsem Caitlyn McKee. Můj otec, historik, tu léta zkoumal staré symboly. V deníku má poznámku: „Spočítej modré kameny u Sfingy. Číslo ukáže cestu dovnitř.“

Před tebou je dvanáct kamenů v řadě. Agent po nich přejde a modré lapisy spočítá do proměnné. Potom postav na žlutou dlaždici sloup z lapisů, vysoký přesně tolik bloků.

Stiskni C a naprogramuj to. Chatový příkaz: sfinga

## Krok 1 z 5

Začni psát program:

- `def on_chat():` – sem patří program, řádky uvnitř začínají čtyřmi mezerami
- `player.on_chat("sfinga", on_chat)` – úplně vlevo, bez mezer: program se spustí, když napíšeš do chatu sfinga

Programuješ v jazyce Python. Opisuj přesně: velká a malá písmena, závorky i mezery na začátku řádku. Žárovka 💡 ukáže celý program po tomhle kroku.

```python
def on_chat():
    pass
player.on_chat("sfinga", on_chat)
```

## Krok 2 z 5

Doplň do programu:

- `pocet = 0` – proměnná pocet dostane hodnotu 0

Celý program po tomhle kroku: žárovka 💡

```python
def on_chat():
    pocet = 0
player.on_chat("sfinga", on_chat)
```

## Krok 3 z 5

Doplň do programu:

- `for i in range(12):` – zopakuje odsazené řádky 12×
- `agent.move(FORWARD, 1)` – Agent jde vpřed, počet kroků: 1

Celý program po tomhle kroku: žárovka 💡

```python
def on_chat():
    pocet = 0
    for i in range(12):
        agent.move(FORWARD, 1)
player.on_chat("sfinga", on_chat)
```

## Krok 4 z 5

Doplň do programu:

- `if agent.inspect(AgentInspection.BLOCK, DOWN) == LAPIS_LAZULI_BLOCK:` – když podmínka platí, provede odsazené řádky
- `pocet += 1` – proměnná pocet se zvětší o 1

Celý program po tomhle kroku: žárovka 💡

```python
def on_chat():
    pocet = 0
    for i in range(12):
        agent.move(FORWARD, 1)
        if agent.inspect(AgentInspection.BLOCK, DOWN) == LAPIS_LAZULI_BLOCK:
            pocet += 1
player.on_chat("sfinga", on_chat)
```

## Krok 5 z 5

Doplň do programu:

- `blocks.fill(LAPIS_LAZULI_BLOCK, world(60, -60, 5), world(60, -61 + pocet, 5), FillOperation.REPLACE)` – vyplní bloky od prvního rohu do druhého

Celý program po tomhle kroku: žárovka 💡

```python
def on_chat():
    pocet = 0
    for i in range(12):
        agent.move(FORWARD, 1)
        if agent.inspect(AgentInspection.BLOCK, DOWN) == LAPIS_LAZULI_BLOCK:
            pocet += 1
    blocks.fill(LAPIS_LAZULI_BLOCK, world(60, -60, 5), world(60, -61 + pocet, 5), FillOperation.REPLACE)
player.on_chat("sfinga", on_chat)
```

## Celý program

Klikni na žárovku 💡: takhle vypadá hotový program. Porovnej ho se svým řádek po řádku. Červeně podtržené místo = překlep. Potom klikni na **Další**.

```python
def on_chat():
    pocet = 0
    for i in range(12):
        agent.move(FORWARD, 1)
        if agent.inspect(AgentInspection.BLOCK, DOWN) == LAPIS_LAZULI_BLOCK:
            pocet += 1
    blocks.fill(LAPIS_LAZULI_BLOCK, world(60, -60, 5), world(60, -61 + pocet, 5), FillOperation.REPLACE)
player.on_chat("sfinga", on_chat)
```

## Vyzkoušej to ve světě

1. Klikni na zelené ▶ vpravo dole.
2. Zavři Code Builder (Esc).
3. Napiš do chatu **sfinga**.

Nic se nestalo? Znovu ▶ a příkaz. Špatný program běží taky, svět sám řekne, co nesedí.

Na žluté dlaždici stojí modrý sloup, vysoký tolik bloků, kolik je v řadě modrých kamenů. Staví se v růžovém rámečku na zemi.

Agent se spletl? U postavy (Caitlyn McKee) vyber „Obnovit úkol“.

Dveře zůstaly zavřené? U postavy (Caitlyn McKee) vyber „Zkontroluj můj úkol“.
