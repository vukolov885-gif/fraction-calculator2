# fraction-calculator2
import re
from fractions import Fraction

def calculator():
    print("Калькулятор дробей")
    print("Операции: +, -, *, /, ** (степень)")
    print("Пример: 1/2 + 1/3   |   3/4 ** 2")
    print("Введите 'q' для выхода\n")

    while True:
        expr = input("Введите выражение: ").strip()
        if expr.lower() == 'q':
            break
        try:
            # Оборачиваем числа в Fraction для точного расчёта дробей
            safe_expr = re.sub(r'\b\d+\b', r'Fraction(\g<0>)', expr)
            result = eval(safe_expr, {"__builtins__": {}}, {"Fraction": Fraction})
            
            if isinstance(result, Fraction):
                if result.denominator == 1:
                    print(f"= {result.numerator}\n")
                else:
                    print(f"= {result.numerator}/{result.denominator}")
                    print(f"≈ {float(result):.4f}\n")
            else:
                print(f"= {result}\n")
        except ZeroDivisionError:
            print("Ошибка: деление на ноль\n")
        except Exception:
            print("Ошибка в выражении. Используйте формат 1/2 + 1/3\n")

calculator()
