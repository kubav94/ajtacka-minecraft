### @diffs false
### @hideIteration true

# Lekce 5: Pravé a falešné stopy

```template
#
```

```ghost
def on_chat():
    for i in range(10):
        agent.move(FORWARD, 1)
        if agent.inspect(AgentInspection.BLOCK, DOWN) == GOLD_BLOCK:
            agent.destroy(DOWN)
player.on_chat("stopy", on_chat)
```

## Lekce 5: Pravé a falešné stopy @showdialog

**Sofie:** Detektiv nesmí brát všechno. Strejda říká: „Stačí se pořádně dívat.“

V řadě je 10 dlaždic. Zlaté jsou pravé stopy, železné jsou falešné. Agent už čeká na světle modré dlaždici u vchodu, otočený na východ. Postaví ho tam svět sám. Projde řadu dlaždic na východ. Na každém kroku se podívá pod sebe. JE-LI tam zlato, stopu sebere (zničí blok). Železo nechá být! Chatový příkaz: stopy

## Krok 1 z 5

Začni psát program:

- `def on_chat():` – sem patří program, řádky uvnitř začínají čtyřmi mezerami
- `player.on_chat("stopy", on_chat)` – úplně vlevo, bez mezer: program se spustí, když napíšeš do chatu stopy

Programuješ v jazyce Python. Opisuj přesně: velká a malá písmena, závorky i mezery na začátku řádku. Žárovka 💡 ukáže celý program po tomhle kroku.

```python
def on_chat():
    pass
player.on_chat("stopy", on_chat)
```

## Krok 2 z 5

Doplň do programu:

- `for i in range(10):` – zopakuje odsazené řádky 10×
- `agent.move(FORWARD, 1)` – Agent jde vpřed, počet kroků: 1

Celý program po tomhle kroku: žárovka 💡

```python
def on_chat():
    for i in range(10):
        agent.move(FORWARD, 1)
player.on_chat("stopy", on_chat)
```

## Krok 3 z 5

Doplň do programu:

- `if True:` – když podmínka platí, provede odsazené řádky

Celý program po tomhle kroku: žárovka 💡

```python
def on_chat():
    for i in range(10):
        agent.move(FORWARD, 1)
        if True:
            pass
player.on_chat("stopy", on_chat)
```

## Krok 4 z 5

Uprav program, změnily se tyhle řádky:

- `if agent.inspect(AgentInspection.BLOCK, DOWN) == GOLD_BLOCK:` – když podmínka platí, provede odsazené řádky

Celý program po tomhle kroku: žárovka 💡

```python
def on_chat():
    for i in range(10):
        agent.move(FORWARD, 1)
        if agent.inspect(AgentInspection.BLOCK, DOWN) == GOLD_BLOCK:
            pass
player.on_chat("stopy", on_chat)
```

## Krok 5 z 5

Doplň do programu:

- `agent.destroy(DOWN)` – Agent zničí blok dolů

Celý program po tomhle kroku: žárovka 💡

```python
def on_chat():
    for i in range(10):
        agent.move(FORWARD, 1)
        if agent.inspect(AgentInspection.BLOCK, DOWN) == GOLD_BLOCK:
            agent.destroy(DOWN)
player.on_chat("stopy", on_chat)
```

## Celý program

Klikni na žárovku 💡: takhle vypadá hotový program. Porovnej ho se svým řádek po řádku. Červeně podtržené místo = překlep. Potom klikni na **Další**.

```python
def on_chat():
    for i in range(10):
        agent.move(FORWARD, 1)
        if agent.inspect(AgentInspection.BLOCK, DOWN) == GOLD_BLOCK:
            agent.destroy(DOWN)
player.on_chat("stopy", on_chat)
```

## Vyzkoušej to ve světě

1. Klikni na zelené ▶ vpravo dole.
2. Zavři Code Builder (Esc).
3. Napiš do chatu **stopy**.

Nic se nestalo? Znovu ▶ a příkaz. Špatný program běží taky, svět sám řekne, co nesedí.

Všechny zlaté dlaždice zmizely a všech 5 železných zůstalo.

Agent se spletl? U postavy (Sofie) vyber „Obnovit úkol“.

Dveře zůstaly zavřené? U postavy (Sofie) vyber „Zkontroluj můj úkol“.
