Sistema de Médias de Notas

Pequeno programa de terminal, escrito em Python, para receber o nome e três notas de cinco alunos, calcular a média aritmética e informar se cada aluno foi aprovado ou reprovado.

## Objetivo

Este projeto é um exercício introdutório de programação. Ele demonstra como:

- receber dados digitados pelo usuário com `input()`;
- converter textos em números decimais com `float()`;
- repetir uma sequência de instruções com `for`;
- calcular uma média aritmética;
- tomar uma decisão com `if` e `else`;
- formatar números com duas casas decimais usando `:.2f`.

## Regras do programa

1. O programa solicita os dados de cinco alunos.
2. Para cada aluno, solicita o nome e três notas.
3. Calcula a média simples das três notas:

   ```text
   média = (nota 1 + nota 2 + nota 3) / 3
   ```

4. Considera aprovado quem obtiver média maior ou igual a `7`.
5. Considera reprovado quem obtiver média menor que `7`.
6. Exibe as notas, a média e a situação de cada aluno no resultado final.

## Requisitos

- Python 3 instalado.
- Um terminal, como PowerShell, Prompt de Comando ou terminal do VS Code.

O programa usa apenas recursos incluídos na instalação padrão do Python; não é necessário instalar bibliotecas externas.

## Como executar

1. Salve o código em um arquivo, por exemplo `sistema_notas.py`.
2. Abra um terminal na pasta onde o arquivo foi salvo.
3. Execute:

   ```bash
   python sistema_notas.py
   ```

   Em alguns sistemas, o comando pode ser:

   ```bash
   python3 sistema_notas.py
   ```

4. Digite o nome e as três notas de cada aluno quando forem solicitados.

## Exemplo de uso

```text
Sistema de Notas
Digite o nome e as 3 notas de 5 alunos

--- Aluno 1 ---
Digite o nome do aluno: Ana
Digite a primeira nota de Ana: 8
Digite a segunda nota de Ana: 7
Digite a terceira nota de Ana: 9
A média de Ana é: 8.00
Situação: Aprovado!
```

As notas devem ser digitadas como números. Como o programa usa `float()`, números decimais devem ser informados com ponto, por exemplo `7.5`.

## Como o código funciona

### Repetição para cinco alunos

```python
for i in range(1, 6):
```

O `range(1, 6)` gera os números de 1 a 5. Assim, o bloco indentado dentro do `for` é executado cinco vezes.

### Entrada do nome e das notas

```python
aluno = input("Digite o nome do aluno: ")
nota1 = float(input(f"Digite a primeira nota de {aluno}: "))
```

`input()` lê o que a pessoa digita. A resposta de `input()` é texto; por isso, `float()` converte as notas para números que podem ser usados no cálculo. A letra `f` antes da string permite incluir o nome do aluno na mensagem.

### Cálculo da média

```python
media = (nota1 + nota2 + nota3) / 3
```

O programa soma as três notas e divide o resultado por três. Isso calcula a média aritmética simples.

### Exibição com duas casas decimais

```python
print(f"A média de {aluno} é: {media:.2f}")
```

O formato `:.2f` exibe o valor com duas casas decimais. Por exemplo, `8` aparece como `8.00`.

### Decisão da situação

```python
if media >= 7:
    print("Situação: Aprovado!")
else:
    print("Situação: Reprovado!")
```

O `if` verifica se a média é pelo menos 7. Se for, mostra aprovação; caso contrário, o `else` mostra reprovação.

## Observação importante sobre o trecho enviado

O código enviado termina com uma seção que tenta percorrer `alunos` e exibir os dados. Para essa parte funcionar, é necessário criar o dicionário antes do laço e guardar os dados de **todos** os alunos. No trecho enviado, `alunos` não foi inicializado e o armazenamento aparece dentro do `else`, então apenas alunos reprovados seriam guardados. Além disso, o campo `situacao` é usado sem receber um valor.

Abaixo está uma versão completa e corrigida que mantém a proposta do exercício e permite exibir os dados de todos os alunos ao final:

```python
print("Sistema de Notas")
print("Digite o nome e as 3 notas de 5 alunos")

alunos = {}

for i in range(1, 6):
    print(f"\n--- Aluno {i} ---")

    aluno = input("Digite o nome do aluno: ")

    nota1 = float(input(f"Digite a primeira nota de {aluno}: "))
    nota2 = float(input(f"Digite a segunda nota de {aluno}: "))
    nota3 = float(input(f"Digite a terceira nota de {aluno}: "))

    media = (nota1 + nota2 + nota3) / 3

    if media >= 7:
        situacao = "Aprovado"
    else:
        situacao = "Reprovado"

    print(f"A média de {aluno} é: {media:.2f}")
    print(f"Situação: {situacao}!")

    alunos[aluno] = {
        "nota1": nota1,
        "nota2": nota2,
        "nota3": nota3,
        "media": media,
        "situacao": situacao
    }

print("\n===== RESULTADO FINAL =====")

for aluno, dados in alunos.items():
    print(f"\nAluno: {aluno}")
    print(f"Nota 1: {dados['nota1']:.2f}")
    print(f"Nota 2: {dados['nota2']:.2f}")
    print(f"Nota 3: {dados['nota3']:.2f}")
    print(f"Média: {dados['media']:.2f}")
    print(f"Situação: {dados['situacao']}")
```

O dicionário `alunos` associa cada nome a outro dicionário com as notas, a média e a situação. O laço final usa `.items()` para percorrer os nomes e seus dados.

## Limitações atuais

- O programa aceita exatamente cinco cadastros por execução.
- Não verifica se o usuário digitou um número válido para as notas; uma entrada como `abc` encerra o programa com erro.
- Não verifica se as notas estão dentro de uma faixa, como 0 a 10.
- Os dados ficam somente na memória enquanto o programa está rodando e não são gravados em arquivo.
- Se dois alunos tiverem exatamente o mesmo nome, um cadastro pode substituir o outro no dicionário. Para evitar isso, pode-se usar uma lista ou uma identificação única.

## Possíveis melhorias

- Validar as notas e aceitar somente valores entre 0 e 10.
- Tratar entradas inválidas sem encerrar o programa.
- Perguntar quantos alunos serão cadastrados.
- Salvar os resultados em CSV ou JSON.
- Exibir um resumo da turma, como quantidade de aprovados e média geral.

## Licença

Este projeto pode ser usado para fins de estudo. Se for publicado como um repositório público, você pode adicionar uma licença, como MIT, conforme desejar.


