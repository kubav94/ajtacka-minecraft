### @diffs false
### @hideIteration true

# Úkol 2: Hlas z klávesnice

```template
#
```

```ghost
def on_chat():
    pocet = 5
    for index in range(pocet):
        blocks.place(SEA_LANTERN, world(20 + index, -60, -4))
player.on_chat("zadej", on_chat)
```

## Úkol 2: Hlas z klávesnice @showdialog

**Sofie:** Druhé kolo pohovoru: zadávání z klávesnice. V Pythonu na to je input. V Minecraftu je naším vstupem chat: napíšeš slovo a program se spustí.

Ulož do proměnné pocet číslo 5 a nech cyklus rozsvítit přesně tolik luceren. Když pak změníš jediné číslo, změní se všechno.

Stiskni C a naprogramuj to. Chatový příkaz: zadej

## Krok 1 z 4

Začni psát program:

- `def on_chat():` – sem patří program, řádky uvnitř začínají čtyřmi mezerami
- `player.on_chat("zadej", on_chat)` – úplně vlevo, bez mezer: program se spustí, když napíšeš do chatu zadej

Programuješ v jazyce Python. Opisuj přesně: velká a malá písmena, závorky i mezery na začátku řádku. Žárovka 💡 ukáže celý program po tomhle kroku.

```python
def on_chat():
    pass
player.on_chat("zadej", on_chat)
```

## Krok 2 z 4

Doplň do programu:

- `pocet = 5` – proměnná pocet dostane hodnotu 5

Celý program po tomhle kroku: žárovka 💡

```python
def on_chat():
    pocet = 5
player.on_chat("zadej", on_chat)
```

## Krok 3 z 4

Doplň do programu:

- `for index in range(pocet):` – zopakuje odsazené řádky pocet×

Celý program po tomhle kroku: žárovka 💡

```python
def on_chat():
    pocet = 5
    for index in range(pocet):
        pass
player.on_chat("zadej", on_chat)
```

## Krok 4 z 4

Doplň do programu:

- `blocks.place(SEA_LANTERN, world(20 + index, -60, -4))` – položí jeden blok na dané místo

Celý program po tomhle kroku: žárovka 💡

```python
def on_chat():
    pocet = 5
    for index in range(pocet):
        blocks.place(SEA_LANTERN, world(20 + index, -60, -4))
player.on_chat("zadej", on_chat)
```

## Celý program

Klikni na žárovku 💡: takhle vypadá hotový program. Porovnej ho se svým řádek po řádku. Červeně podtržené místo = překlep. Potom klikni na **Další**.

```python
def on_chat():
    pocet = 5
    for index in range(pocet):
        blocks.place(SEA_LANTERN, world(20 + index, -60, -4))
player.on_chat("zadej", on_chat)
```

## Vyzkoušej to ve světě

1. Klikni na zelené ▶ vpravo dole.
2. Zavři Code Builder (Esc).
3. Napiš do chatu **zadej**.

Nic se nestalo? Znovu ▶ a příkaz. Špatný program běží taky, svět sám řekne, co nesedí.

Na zemi svítí pět luceren v řadě. Staví se v růžovém rámečku na zemi.

Dveře zůstaly zavřené? U postavy (Sofie) vyber „Zkontroluj můj úkol“.
