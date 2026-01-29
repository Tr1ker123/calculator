print("Простой калькулятор")

while True:
    num_1 = float(input("Введите первое число: "))
    num_2  = float(input("Введите второе число: "))
    charing = input("Введите оператор(+ - * /): ")

    if charing == "+":
        print(f"{num_1} + {num_2} = {num_1 + num_2}")
    elif charing == "-":
        print(f"{num_1} - {num_2} = {num_1 - num_2}")
    elif charing == "*":
        print(f"{num_1} * {num_2} = {num_1 * num_2}")
    elif charing == "/":
        if num_2 == 0:
            print("На 0 делить нельзя!")
            continue
        elif num_1 != 0:
            print(f"{num_1} / {num_2} = {num_1 / num_2}")
    else:
        print("Неизвестный оператор")
        continue
    a = input("Хотите продолжить?(y/n): ")
    if a == "y":
        continue
    else:
        break
