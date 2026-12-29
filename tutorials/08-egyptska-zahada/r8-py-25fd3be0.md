### @diffs false
### @hideIteration true

# Úkol 9: Číslo 65

```template
#
```

```ghost
def on_chat():
    cisla = [68, 82, 65, 72, 65]
    slovo = ""
    for cislo in cisla:
        slovo = slovo + String.from_char_code(cislo)
    player.execute("title @s title " + slovo)
    player.execute("tag @s add " + slovo)
player.on_chat("ascii", on_chat)
```

## Úkol 9: Číslo 65 @showdialog

**Valerian Drake:** V knížce Lovci hlav byl schovaný papír se čtyřmi šiframi! První jsou čísla: 68, 82, 65, 72, 65.

Počítač si písmena pamatuje jako čísla. Říká se tomu tabulka ASCII a písmeno A v ní má číslo 65. B je 66, C 67 a tak dál. Přelož je.

Stiskni C a naprogramuj to. Chatový příkaz: ascii

## Krok 1 z 6

Začni psát program:

- `def on_chat():` – sem patří program, řádky uvnitř začínají čtyřmi mezerami
- `player.on_chat("ascii", on_chat)` – úplně vlevo, bez mezer: program se spustí, když napíšeš do chatu ascii

Programuješ v jazyce Python. Opisuj přesně: velká a malá písmena, závorky i mezery na začátku řádku. Žárovka 💡 ukáže celý program po tomhle kroku.

```python
def on_chat():
    pass
player.on_chat("ascii", on_chat)
```

## Krok 2 z 6

Doplň do programu:

- `cisla = [68, 82, 65, 72, 65]` – seznam cisla; první položka má číslo 0

Celý program po tomhle kroku: žárovka 💡

```python
def on_chat():
    cisla = [68, 82, 65, 72, 65]
player.on_chat("ascii", on_chat)
```

## Krok 3 z 6

Doplň do programu:

- `slovo = ""` – proměnná slovo dostane hodnotu ""

Celý program po tomhle kroku: žárovka 💡

```python
def on_chat():
    cisla = [68, 82, 65, 72, 65]
    slovo = ""
player.on_chat("ascii", on_chat)
```

## Krok 4 z 6

Doplň do programu:

- `for cislo in cisla:` – projde seznam; v proměnné cislo je vždy jedna položka

Celý program po tomhle kroku: žárovka 💡

```python
def on_chat():
    cisla = [68, 82, 65, 72, 65]
    slovo = ""
    for cislo in cisla:
        pass
player.on_chat("ascii", on_chat)
```

## Krok 5 z 6

Doplň do programu:

- `slovo = slovo + String.from_char_code(cislo)` – výsledek se uloží do proměnné slovo

Celý program po tomhle kroku: žárovka 💡

```python
def on_chat():
    cisla = [68, 82, 65, 72, 65]
    slovo = ""
    for cislo in cisla:
        slovo = slovo + String.from_char_code(cislo)
player.on_chat("ascii", on_chat)
```

## Krok 6 z 6

Doplň do programu:

- `player.execute("title @s title " + slovo)` – spustí příkaz hry
- `player.execute("tag @s add " + slovo)` – spustí příkaz hry

Celý program po tomhle kroku: žárovka 💡

```python
def on_chat():
    cisla = [68, 82, 65, 72, 65]
    slovo = ""
    for cislo in cisla:
        slovo = slovo + String.from_char_code(cislo)
    player.execute("title @s title " + slovo)
    player.execute("tag @s add " + slovo)
player.on_chat("ascii", on_chat)
```

## Celý program

Klikni na žárovku 💡: takhle vypadá hotový program. Porovnej ho se svým řádek po řádku. Červeně podtržené místo = překlep. Potom klikni na **Další**.

```python
def on_chat():
    cisla = [68, 82, 65, 72, 65]
    slovo = ""
    for cislo in cisla:
        slovo = slovo + String.from_char_code(cislo)
    player.execute("title @s title " + slovo)
    player.execute("tag @s add " + slovo)
player.on_chat("ascii", on_chat)
```

## Vyzkoušej to ve světě

1. Klikni na zelené ▶ vpravo dole.
2. Zavři Code Builder (Esc).
3. Napiš do chatu **ascii**.

Nic se nestalo? Znovu ▶ a příkaz. Špatný program běží taky, svět sám řekne, co nesedí.

Na obrazovce se objevilo pětipísmenné slovo.

Dveře zůstaly zavřené? U postavy (Valerian Drake) vyber „Zkontroluj můj úkol“.
