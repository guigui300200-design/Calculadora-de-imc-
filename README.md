# Calculadora de IMC (Índice de Massa Corporal)

## Descrição
Este programa em Python solicita ao usuário o nome, peso e altura, calcula o Índice de Massa Corporal (IMC) e imprime o resultado junto com uma classificação simples do estado corporal.

## Como usar
1. Execute o programa.
2. Digite seu nome quando solicitado.
3. Digite seu peso em quilogramas.
4. Digite sua altura em metros.
5. Veja o resultado do IMC e a classificação correspondente:
   - Abaixo de 18.5: ABAIXO DO PESO
   - Entre 18.5 e 24.9: PESO NORMAL
   - Acima de 24.9: OBESIDADE

## Código

```python
nome = input("digite seu nome")
peso = float(input("digite seu peso"))
altura = float(input("digite sua altura"))

imc = peso /( altura * altura)

print(f"O nome dele é : {nome} e o imc é: {imc: .2f}")

if imc < 18.5:
    print("ABAIXO DO PESO💀💀")
elif imc < 24.9:
    print("PESO NORMAL😁😁")
else: 
    print("OBESIDADE🍔🍔")
