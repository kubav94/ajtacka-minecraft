### @diffs false
### @hideIteration true

# Úkol 8: Znaky ze zdi

```template
#
```

```ghost
def on_chat():
    abeceda = "ABCDEFGHIKLMNOPQRSTUVWXYZ"
    znaky = [10, 13, 20, 2, 8, 7, 10, 0, 20]
    slovo = ""
    for index in range(9):
        slovo = slovo + abeceda.char_at(znaky[index])
    player.execute("title @s title " + slovo)
    player.execute("tag @s add " + slovo)
player.on_chat("preklad", on_chat)
```

## Úkol 8: Znaky ze zdi @showdialog

**Valerian Drake:** Třináctá komnata pana McKeeho! Jako kluk jsem sem nesměl ani nakouknout. Na zdi visí tabulka: každý znak má číslo a písmeno.

Znaky z pyramidy jsem přepsal na čísla: 10, 13, 20, 2, 8, 7, 10, 0, 20. Najdi ke každému písmeno a slož zprávu. Pozor, v téhle abecedě chybí J.

Stiskni C a naprogramuj to. Chatový příkaz: preklad

## Krok 1 z 6

Začni psát program:

- `def on_chat():` – sem patří program, řádky uvnitř začínají čtyřmi mezerami
- `player.on_chat("preklad", on_chat)` – úplně vlevo, bez mezer: program se spustí, když napíšeš do chatu preklad

Programuješ v jazyce Python. Opisuj přesně: velká a malá písmena, závorky i mezery na začátku řádku. Žárovka 💡 ukáže celý program po tomhle kroku.

```python
def on_chat():
    pass
player.on_chat("preklad", on_chat)
```

## Krok 2 z 6

Doplň do programu:

- `abeceda = "ABCDEFGHIKLMNOPQRSTUVWXYZ"` – proměnná abeceda dostane hodnotu "ABCDEFGHIKLMNOPQRSTUVWXYZ"

Celý program po tomhle kroku: žárovka 💡

```python
def on_chat():
    abeceda = "ABCDEFGHIKLMNOPQRSTUVWXYZ"
player.on_chat("preklad", on_chat)
```

## Krok 3 z 6

Doplň do programu:

- `znaky = [10, 13, 20, 2, 8, 7, 10, 0, 20]` – seznam znaky; první položka má číslo 0

Celý program po tomhle kroku: žárovka 💡

```python
def on_chat():
    abeceda = "ABCDEFGHIKLMNOPQRSTUVWXYZ"
    znaky = [10, 13, 20, 2, 8, 7, 10, 0, 20]
player.on_chat("preklad", on_chat)
```

## Krok 4 z 6

Doplň do programu:

- `slovo = ""` – proměnná slovo dostane hodnotu ""
- `for index in range(9):` – zopakuje odsazené řádky 9×

Celý program po tomhle kroku: žárovka 💡

```python
def on_chat():
    abeceda = "ABCDEFGHIKLMNOPQRSTUVWXYZ"
    znaky = [10, 13, 20, 2, 8, 7, 10, 0, 20]
    slovo = ""
    for index in range(9):
        pass
player.on_chat("preklad", on_chat)
```

## Krok 5 z 6

Doplň do programu:

- `slovo = slovo + abeceda.char_at(znaky[index])` – výsledek se uloží do proměnné slovo

Celý program po tomhle kroku: žárovka 💡

```python
def on_chat():
    abeceda = "ABCDEFGHIKLMNOPQRSTUVWXYZ"
    znaky = [10, 13, 20, 2, 8, 7, 10, 0, 20]
    slovo = ""
    for index in range(9):
        slovo = slovo + abeceda.char_at(znaky[index])
player.on_chat("preklad", on_chat)
```

## Krok 6 z 6

Doplň do programu:

- `player.execute("title @s title " + slovo)` – spustí příkaz hry
- `player.execute("tag @s add " + slovo)` – spustí příkaz hry

Celý program po tomhle kroku: žárovka 💡

```python
def on_chat():
    abeceda = "ABCDEFGHIKLMNOPQRSTUVWXYZ"
    znaky = [10, 13, 20, 2, 8, 7, 10, 0, 20]
    slovo = ""
    for index in range(9):
        slovo = slovo + abeceda.char_at(znaky[index])
    player.execute("title @s title " + slovo)
    player.execute("tag @s add " + slovo)
player.on_chat("preklad", on_chat)
```

## Celý program

Klikni na žárovku 💡: takhle vypadá hotový program. Porovnej ho se svým řádek po řádku. Červeně podtržené místo = překlep. Potom klikni na **Další**.

```python
def on_chat():
    abeceda = "ABCDEFGHIKLMNOPQRSTUVWXYZ"
    znaky = [10, 13, 20, 2, 8, 7, 10, 0, 20]
    slovo = ""
    for index in range(9):
        slovo = slovo + abeceda.char_at(znaky[index])
    player.execute("title @s title " + slovo)
    player.execute("tag @s add " + slovo)
player.on_chat("preklad", on_chat)
```

## Vyzkoušej to ve světě

1. Klikni na zelené ▶ vpravo dole.
2. Zavři Code Builder (Esc).
3. Napiš do chatu **preklad**.

Nic se nestalo? Znovu ▶ a příkaz. Špatný program běží taky, svět sám řekne, co nesedí.

Na obrazovce se objevilo LOVCIHLAV.

Dveře zůstaly zavřené? U postavy (Valerian Drake) vyber „Zkontroluj můj úkol“.
