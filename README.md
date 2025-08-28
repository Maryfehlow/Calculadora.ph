# calculadora.py
from colorama import init, Fore, Style
import time

init(autoreset=True)

rosa = Fore.MAGENTA + Style.BRIGHT
negrito = Style.BRIGHT
reset = Style.RESET_ALL

def cabecalho():
    print(rosa + "\n" + "" * 40)
    print(rosa + f"{'CALCULADORA ROSA':^40}")
    print(rosa + " n" * 40 + "\n")
    time.sleep(0.5)

def menu():
    print(rosa + "Selecione uma operação:")
    print(rosa + "[1] + Adição")
    print(rosa + "[2] - Subtração")
    print(rosa + "[3] ✖ Multiplicação")
    print(rosa + "[4] * Divisão")
    print(rosa + "[0] ❌ Sair")
    print()

def calcular(opcao, n1, n2):
    if opcao == "1":
        return n1 + n2
    elif opcao == "2":
        return n1 - n2
    elif opcao == "3":
        return n1 * n2
    elif opcao == "4":
        if n2 == 0:
            return "Erro: Divisão por zero!"
        return n1 / n2
    else:
        return "Opção inválida!"

def main():
    while True:
        cabecalho()
        menu()
        opcao = input(rosa + "Digite a opção desejada: ").strip()

        if opcao == "0":
            print(rosa + "\nEncerrando a Calculadora Rosa... Até logo! 💕")
            break

        try:
            n1 = float(input(rosa + "Digite o primeiro número: "))
            n2 = float(input(rosa + "Digite o segundo número: "))
        except ValueError:
            print(Fore.RED + "Por favor, insira valores numéricos válidos!\n")
            time.sleep(1.5)
            continue

        resultado = calcular(opcao, n1, n2)
        print(rosa + f"\nResultado: {resultado}\n")
        time.sleep(2)

if __name__ == "__main__":
    main()
