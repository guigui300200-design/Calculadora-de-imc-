# Calculadora-de-imc-
Calculadora de IMC com Classificação
Este programa em Python solicita ao usuário seu nome, peso e altura, calcula o IMC (Índice de Massa Corporal), classifica o resultado em categorias e exibe a mensagem com emojis.

Como funciona
O usuário informa:

Nome

Peso (em kg)

Altura (em metros)

O programa calcula o IMC usando a fórmula:

𝐼
𝑀
𝐶
=
𝑝
𝑒
𝑠
𝑜
𝑎
𝑙
𝑡
𝑢
𝑟
𝑎
2
IMC= 
altura 
2
 
peso
​
 
Classifica o IMC em:

Abaixo do peso (IMC < 18.5)

Peso normal (18.5 ≤ IMC < 24.9)

Obesidade (IMC ≥ 24.9)

Exibe o resultado da classificação junto com o nome e o IMC formatado com duas casas decimais.

Exemplo de uso
yaml
Copiar
Editar
digite seu nome: Maria
digite seu peso: 65
digite sua altura: 1.68
PESO NORMAL😁😁
O nome dele é : Maria e o imc é:  23.03
Código
python
Copiar
Editar
nome = input("digite seu nome")
peso = float(input("digite seu peso"))
altura = float(input("digite sua altura"))

imc = peso / (altura * altura)

if imc < 18.5:
    print("ABAIXO DO PESO💀💀")
elif imc < 24.9:
    print("PESO NORMAL😁😁")
else:
    print("OBESIDADE🍔🍔")

print(f"O nome dele é : {nome} e o imc é: {imc: .2f}")
