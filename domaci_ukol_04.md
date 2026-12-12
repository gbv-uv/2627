# Domácí úkol 04


## Úloha 1 – Seznamy

Odevzdejte jako `ukol1.py`.

Začněte tímto seznamem známek:

```python
znamky = [1, 3, 2, 1, 4, 2, 5, 1]
```

Napište program, který postupně:

1. Vypíše počet známek, první a poslední známku (použijte záporný index).
2. Vypíše nejlepší a nejhorší známku a průměr zaokrouhlený na 2 desetinná místa.
3. Přidá na konec známku 2 a odstraní první pětku.
4. Vypíše seznam seřazený vzestupně, počet jedniček a první tři prvky (slicing).

---


## Úloha 2 – Řetězce

Odevzdejte jako `ukol2.py`.

Program načte od uživatele větu pomocí `input()` a vypíše:

1. Počet znaků a počet slov (`split()`).
2. Větu velkými písmeny.
3. Počet samohlásek včetně české diakritiky (á, é, ě, í, ó, ú, ů, ý). Velikost písmen nerozhoduje.
4. Větu pozpátku.
5. Zda je věta palindrom, pokud ignorujeme mezery a velikost písmen. Vyzkoušejte na „Jelenovi pivo nelej“.
6. Větu, ve které jsou mezery nahrazeny pomlčkami.

---


## Úloha 3 – int vs. float

Odevzdejte jako `ukol3.py`.

### a) Odhad a ověření

Bez spuštění odhadněte výsledek a typ každého výrazu. Pak ho ověřte pomocí `print(vyraz, type(vyraz))` a doplňte poslední sloupec. Tabulku zkopírujte do komentáře v souboru `ukol3.py`.

| Výraz | Můj odhad | Typ (odhad) | Skutečnost |
| --- | --- | --- | --- |
| `7 / 2` |  |  |  |
| `7 // 2` |  |  |  |
| `7 % 2` |  |  |  |
| `6 / 3` |  |  |  |
| `2 ** 0.5` |  |  |  |
| `int(3.99)` |  |  |  |
| `int(-3.99)` |  |  |  |
| `-7 // 2` |  |  |  |
| `round(2.5)` |  |  |  |
| `0.1 + 0.2` |  |  |  |
| `0.1 + 0.2 == 0.3` |  |  |  |

### b) Bonbony

Program načte počet žáků a počet bonbonů (celá čísla). Vypíše, kolik bonbonů dostane každý žák, kolik jich zbyde a přesný podíl na 2 desetinná místa (`f"{x:.2f}"`).

### c) Otázka

Jednou až dvěma větami vysvětlete, proč `0.1 + 0.2 == 0.3` vrací `False` a jak desetinná čísla správně porovnávat.

---


## Úloha 4 – Modul math 

Odevzdejte jako `ukol4.py`.

1. Načtěte poloměr kruhu a vypište obvod a obsah zaokrouhlené na 2 desetinná místa (`math.pi`).
2. Načtěte odvěsny pravoúhlého trojúhelníku a vypočítejte přeponu dvěma způsoby: `math.sqrt` a `math.hypot`.
3. Na výlet jede N žáků, autobus má 45 míst. Kolik autobusů je potřeba? Použijte správnou funkci z `math` a vysvětlete, proč nestačí `int()` ani `round()`.
4. Vypište `math.sin` úhlu 30°. Proč výsledek není přesně 0.5? (Nápověda: `math.radians`.)

---

## Úloha 5 – Funkce

Odevzdejte jako `ukol5.py`.

Napište tyto funkce. Funkce výsledek vrací pomocí `return`, nic nevypisuje.

- `je_sude(n)` – vrátí `True`, je-li `n` sudé.
- `prumer(cisla)` – vrátí průměr seznamu; pro prázdný seznam vrátí `0.0`.
- `celsius_na_fahrenheit(c)` – převod podle vzorce F = C × 9/5 + 32.
- `znamka_z_bodu(body, max_body=50)` – vrátí známku 1–5 podle procent: alespoň 90 % → 1, 75 % → 2, 50 % → 3, 30 % → 4, jinak 5.

Na konec souboru vložte tyto testy. Program je hotový, když proběhne bez chyby.

```python
assert je_sude(4) is True
assert je_sude(7) is False
assert prumer([1, 2, 3, 4]) == 2.5
assert prumer([]) == 0.0
assert celsius_na_fahrenheit(100) == 212.0
assert celsius_na_fahrenheit(-40) == -40.0
assert znamka_z_bodu(50) == 1
assert znamka_z_bodu(40) == 2
assert znamka_z_bodu(25) == 3
assert znamka_z_bodu(15) == 4
assert znamka_z_bodu(14) == 5
assert znamka_z_bodu(10, max_body=10) == 1
print("Všechny testy prošly.")
```

---

## Úloha 6 – vykreslení funkce sinus do konzole

Odevzdejte jako `ukol6.py`.

Napište program, který do konzole vytiskne sinusovku od shora dolů. Pro generování daného počtu mezer můžete využít násobení `mezery = ' ' * 5`.


```text
                    #
                       #
                           #
                              #
                                 #
                                   #
                                     #
                                       #
                                        #
                                        #
                                        #
                                       #
                                     #
                                   #
                                 #
                              #
                           #
                       #
                    #
                 #
             #
          #
       #
     #
   #
 #
#
#
#
 #
   #
     #
       #
          #
             #
                 #
```
