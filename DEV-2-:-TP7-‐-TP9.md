## Lien pour le code fraction.py :
https://github.com/servaisg/dev2-tp7-tp9/blob/main/fraction.py

## Lien pour le code fraction_test.py : 
https://github.com/servaisg/dev2-tp7-tp9/blob/main/fraction_tests.py

## Lien pour la video TP : 
https://youtu.be/Z0NmURELtZg

## Tableau excel avec les valeurs de tests identifiées pour chaque méthode : 

### Fraction Class Tests

| Description | Initial Situation | Expected Result |
| :--- | :--- | :--- |
| **Test constructor** | `Fraction(6, 9)` | Numerator = 2, Denominator = 3 |
| Test negative numerator | `Fraction(-4, 8)` | Numerator = -1, Denominator = 2 |
| Test negative denominator | `Fraction(3, -6)` | Numerator = -1, Denominator = 2 |
| Test double negative | `Fraction(-5, -10)` | Numerator = 1, Denominator = 2 |
| Test zero numerator | `Fraction(0, 7)` | Numerator = 0, Denominator = 1 |
| Test non-integer input | `Fraction(1.5, 2)` | Exception raised: `TypeError` |
| Test zero denominator | `Fraction(1, 0)` | Exception raised: `ZeroDivisionError` |
| **Test string representation** | `str(Fraction(3, 4))` | `"3/4"` |
| Test string representation | `str(Fraction(6, 3))` | `"2"` |
| Test string representation | `str(Fraction(-5, 10))` | `"-1/2"` |
| Test string representation | `str(Fraction(0, 5))` | `"0"` |
| **Test mixed number conversion** | `Fraction(7, 3).as_mixed_number()` | `"2 1/3"` |
| Test mixed number conversion | `Fraction(-11, 4).as_mixed_number()` | `"-2 3/4"` |
| Test mixed number conversion | `Fraction(5, 5).as_mixed_number()` | `"1"` |
| Test mixed number conversion | `Fraction(1, 2).as_mixed_number()` | `"1/2"` |
| **Test addition and division** | `Fraction(1, 2) + Fraction(1, 4)` | Numerator = 3, Denominator = 4 |
| Test addition with integer | `Fraction(1, 2) + 1` | Numerator = 3, Denominator = 2 |
| Test division of fractions | `Fraction(3, 5) / Fraction(2, 3)` | Numerator = 9, Denominator = 10 |
| Test division by integer | `Fraction(3, 5) / 3` | Numerator = 1, Denominator = 5 |
| Test division by zero | `Fraction(1, 2) / 0` | Exception raised: `ZeroDivisionError` |
| **Test equality (`==`)** | `Fraction(1, 2) == Fraction(2, 4)` | `TRUE` |
| Test equality with integer | `Fraction(4, 2) == 2` | `TRUE` |
| Test inequality | `Fraction(1, 2) == Fraction(3, 5)` | `FALSE` |
| **Test `is_integer()`** | `Fraction(10, 5).is_integer()` | `TRUE` |
| Test `is_integer()` | `Fraction(5, 2).is_integer()` | `FALSE` |
| **Test `is_proper()`** | `Fraction(1, 2).is_proper()` | `TRUE` |
| Test `is_proper()` | `Fraction(4, 3).is_proper()` | `FALSE` |
| **Test `is_adjacent_to()`** | `Fraction(1, 2).is_adjacent_to(Fraction(1, 3))` | `TRUE` |
| Test `is_adjacent_to()` | `Fraction(1, 2).is_adjacent_to(Fraction(1, 5))` | `FALSE` |
| Test `is_adjacent_to()` error | `Fraction(1, 2).is_adjacent_to(1)` | Exception raised: `TypeError` |
