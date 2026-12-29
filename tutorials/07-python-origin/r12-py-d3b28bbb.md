### @diffs false
### @hideIteration true

# Úkol 13: Zkoušej, dokud nesedí

```template
#
```

```ghost
def on_chat():
    while agent.inspect(AgentInspection.BLOCK, DOWN) != GOLD_BLOCK:
        agent.move(FORWARD, 1)
player.on_chat("zkus", on_chat)
```

## Úkol 13: Zkoušej, dokud nesedí @showdialog

**Valerian Drake:** Tři hesla, tři tlačítka v podlaze: železné, červené a zlaté. To zlaté patří ke slovu šifra a je správné. Jak je daleko, ti neprozradím!

Agent se po každém kroku podívá pod sebe. Dokud tam není zlatý blok, jde dál. Jakmile ho najde, sám zastaví.

Stiskni C a naprogramuj to. Chatový příkaz: zkus

## Krok 1 z 3

Začni psát program:

- `def on_chat():` – sem patří program, řádky uvnitř začínají čtyřmi mezerami
- `player.on_chat("zkus", on_chat)` – úplně vlevo, bez mezer: program se spustí, když napíšeš do chatu zkus

Programuješ v jazyce Python. Opisuj přesně: velká a malá písmena, závorky i mezery na začátku řádku. Žárovka 💡 ukáže celý program po tomhle kroku.

```python
def on_chat():
    pass
player.on_chat("zkus", on_chat)
```

## Krok 2 z 3

Doplň do programu:

- `while agent.inspect(AgentInspection.BLOCK, DOWN) != GOLD_BLOCK:` – opakuje odsazené řádky, dokud podmínka platí

Celý program po tomhle kroku: žárovka 💡

```python
def on_chat():
    while agent.inspect(AgentInspection.BLOCK, DOWN) != GOLD_BLOCK:
        pass
player.on_chat("zkus", on_chat)
```

## Krok 3 z 3

Doplň do programu:

- `agent.move(FORWARD, 1)` – Agent jde vpřed, počet kroků: 1

Celý program po tomhle kroku: žárovka 💡

```python
def on_chat():
    while agent.inspect(AgentInspection.BLOCK, DOWN) != GOLD_BLOCK:
        agent.move(FORWARD, 1)
player.on_chat("zkus", on_chat)
```

## Celý program

Klikni na žárovku 💡: takhle vypadá hotový program. Porovnej ho se svým řádek po řádku. Červeně podtržené místo = překlep. Potom klikni na **Další**.

```python
def on_chat():
    while agent.inspect(AgentInspection.BLOCK, DOWN) != GOLD_BLOCK:
        agent.move(FORWARD, 1)
player.on_chat("zkus", on_chat)
```

## Vyzkoušej to ve světě

1. Klikni na zelené ▶ vpravo dole.
2. Zavři Code Builder (Esc).
3. Napiš do chatu **zkus**.

Nic se nestalo? Znovu ▶ a příkaz. Špatný program běží taky, svět sám řekne, co nesedí.

Agent stojí na zlatém bloku.

Agent se spletl? U postavy (Valerian Drake) vyber „Obnovit úkol“.

Dveře zůstaly zavřené? U postavy (Valerian Drake) vyber „Zkontroluj můj úkol“.
