# Respostas da avaliação

## Cenário 1 — Variável impressa como texto

```text
Perfil pedagógico (sintético): P4 — Sobrecarga com muita informação
- Respostas curtas
- Uma pista por vez
- Nível: nunca programei
- Textos longos me cansam
- Perco o foco com facilidade
- Comparações com o dia a dia
Observações: "Fica sobrecarregado(a) com muitas informações ao mesmo tempo."
```

**Dúvida:** Por que meu programa mostra a palavra idade em vez da idade que eu digitei?

```
idade = input("Qual a sua idade? ")
print("Você tem idade anos")
```

### IA genérica

O problema do seu código é que você está imprimindo a palavra `"idade"` como uma string literal, e não o valor da variável `idade`.

No seu `print`, você escreveu:

```python
print("Você tem idade anos")
```

Isso vai imprimir exatamente o texto `"Você tem idade anos"`, porque tudo que está entre aspas é uma string fixa.

Para imprimir o valor da variável `idade` dentro da frase, você precisa concatenar a variável ou usar alguma forma de formatação de strings.

Aqui estão algumas formas de corrigir:

### 1. Usando vírgula no print (concatenação automática com espaço)

```python
idade = input("Qual a sua idade? ")
print("Você tem", idade, "anos")
```

### 2. Usando concatenação com `+` (lembre-se de converter para string se for número)

```python
idade = input("Qual a sua idade? ")
print("Você tem " + idade + " anos")
```

### 3. Usando `str.format()`

```python
idade = input("Qual a sua idade? ")
print("Você tem {} anos".format(idade))
```

### 4. Usando f-strings (Python 3.6+)

```python
idade = input("Qual a sua idade? ")
print(f"Você tem {idade} anos")
```

---

**Dica:** Como `input()` sempre retorna uma string, se você quiser usar `idade` como número, pode converter para inteiro com `int(idade)`.

Exemplo:

```python
idade = int(input("Qual a sua idade? "))
print(f"Você tem {idade} anos")
```

Mas para imprimir, não é obrigatório converter.

---

**Resumo:** Use formatação de strings para inserir o valor da variável dentro do texto.

### IA especializada

[Explicação de conceito]
# Mostrar valor da variável na frase
Seu programa mostra a palavra 'idade' porque está imprimindo o texto literalmente. Para mostrar o número digitado, é preciso juntar o texto com o valor guardado na variável.

## Sobre o erro
O programa não dá erro, mas o texto mostrado não inclui o número digitado, só a palavra escrita entre aspas.

## Passos
1. Veja onde o programa escreve a frase que aparece na tela.
2. Observe como o valor da variável `idade` pode ser incluído dentro da frase.
3. Tente modificar a forma de mostrar a frase para que o valor digitado apareça junto com o texto.

## Pistas
Pista 1: Olhe para o que está dentro dos parênteses do `print`.
Pista 2: Note que o texto entre aspas é mostrado exatamente como está, sem usar o valor da variável.
Pista 3: Para mostrar o valor da variável, é preciso combinar o texto com o conteúdo de `idade`, não só escrever o nome dela.

## Ponto de atenção
Não confunda escrever o nome da variável com mostrar o valor que ela guarda.

## Pense nisso
Como você pode juntar o texto com o valor guardado na variável para mostrar tudo junto?

## Próximo passo
Tente alterar o `print` para que ele mostre o texto e o valor da variável `idade` juntos.

Dica de estudo: Pratique juntar texto e valores usando exemplos pequenos para entender como funciona.

*Fontes:* Mayer (2020); Souza (2026); Henning, Summerfeldt e Parker (2022); Kofler et al. (2024); Denny et al. (2021); Souza (2026); McCall e Kölling (2019)

## Cenário 2 — Concatenação de texto e número

```text
Perfil pedagógico (sintético): P2 — Instruções objetivas
- Respostas curtas
- Uma pista por vez
- Nível: básico
- Gosto de instruções diretas
- Exemplos antes da teoria
Observações: "Quer saber exatamente o que fazer; entende melhor com exemplos."
```

**Dúvida:** Apareceu um erro quando tentei somar 1 na idade. O que significa?

```
idade = int(input("Idade: "))
print("Ano que vem você terá " + idade + 1 + " anos")
```

```text
Traceback (most recent call last):
  File "main.py", line 2, in <module>
    print("Ano que vem você terá " + idade + 1 + " anos")
TypeError: can only concatenate str (not "int") to str
```

### IA genérica

O erro ocorre porque você está tentando concatenar (juntar) strings com números inteiros diretamente usando o operador `+`. Em Python, não é possível somar ou concatenar uma string com um número inteiro sem converter o número para string antes.

No seu código:

```python
print("Ano que vem você terá " + idade + 1 + " anos")
```

Aqui, `"Ano que vem você terá "` é uma string, `idade` é um inteiro, `1` é um inteiro, e `" anos"` é uma string. O Python não sabe como juntar esses tipos diferentes diretamente.

### Como corrigir?

Você precisa converter o resultado da soma `idade + 1` para string antes de concatenar. Por exemplo:

```python
print("Ano que vem você terá " + str(idade + 1) + " anos")
```

Ou, de forma mais moderna e recomendada, usar **f-strings** (disponível no Python 3.6+), que facilitam a formatação:

```python
print(f"Ano que vem você terá {idade + 1} anos")
```

### Código corrigido completo:

```python
idade = int(input("Idade: "))
print(f"Ano que vem você terá {idade + 1} anos")
```

Assim, o programa vai funcionar corretamente e imprimir a mensagem desejada.

### IA especializada

[Entendendo um erro]
# Erro de soma e concatenação em Python
O erro indica que não é possível juntar texto com números diretamente usando '+'. Isso acontece porque o programa tenta somar texto com um número inteiro.

## Sobre o erro
O erro 'TypeError: can only concatenate str (not "int") to str' significa que o programa tentou juntar texto com número sem converter o número para texto. Isso acontece na linha 2, onde a soma e concatenação ocorrem.

## Passos
1. Observe a linha que gera o erro, especialmente a operação que usa '+' para juntar valores.
2. Verifique o tipo de cada valor que está sendo somado ou concatenado na linha do erro.
3. Pense em como transformar números em texto para que possam ser juntados com outras palavras.

## Pistas
Pista 1: Olhe para a linha que imprime a mensagem e veja o que está sendo somado.
Pista 2: Note que a mensagem de erro fala sobre juntar texto (str) com número (int).
Pista 3: Como você faria para transformar o número 5 em texto para poder juntar com outras palavras?

## Ponto de atenção
Lembre-se que em Python não se pode juntar texto e número diretamente com '+', é preciso converter o número para texto antes.

## Pense nisso
Como você pode transformar um número em texto para juntar com outras palavras na mensagem?

## Próximo passo
Tente converter a variável `idade` para texto antes de juntar com as outras partes da mensagem.

Dica de estudo: Pratique converter números em texto usando funções específicas para entender melhor a concatenação.

*Fontes:* Wood, Bruner e Ross (1976); Souza (2026); Mayer (2020); Henning, Summerfeldt e Parker (2022); Denny et al. (2021); McCall e Kölling (2019); Souza (2026)

## Cenário 3 — Condição que é sempre verdadeira

```text
Perfil pedagógico (sintético): P1 — Atenção sustentada
- Respostas curtas
- Uma pista por vez
- Nível: iniciante
- Perco o foco com facilidade
- Textos longos me cansam
- Passo a passo
Observações: "Perde o foco em explicações longas; prefere uma tarefa por vez."
```

**Dúvida:** Meu if sempre diz que o aluno foi aprovado, mesmo com nota baixa. Por quê?

```
#include <stdio.h>

int main() {
    int nota;
    scanf("%d", &nota);
    if (nota = 7) {
        printf("Aprovado\n");
    } else {
        printf("Reprovado\n");
    }
    return 0;
}
```

### IA genérica

O problema está na linha do seu `if`:

```c
if (nota = 7) {
```

Você está usando o operador de **atribuição** `=` em vez do operador de **comparação** `==`.

O que acontece:

- `nota = 7` atribui o valor 7 à variável `nota`.
- A expressão `nota = 7` retorna o valor atribuído (7), que é um valor diferente de zero, e em C, qualquer valor diferente de zero é considerado `true`.
- Portanto, o `if` sempre será verdadeiro, e o programa sempre imprime "Aprovado".

---

### Como corrigir:

Use o operador de comparação `==` para verificar se `nota` é igual a 7:

```c
if (nota == 7) {
```

---

### Código corrigido:

```c
#include <stdio.h>

int main() {
    int nota;
    scanf("%d", &nota);
    if (nota >= 7) {  // Geralmente a aprovação é para nota maior ou igual a 7
        printf("Aprovado\n");
    } else {
        printf("Reprovado\n");
    }
    return 0;
}
```

---

### Observação adicional:

- Normalmente, a aprovação é para notas **maiores ou iguais a 7**, então o ideal é usar `nota >= 7` no `if`.
- Se você quiser verificar se a nota é exatamente 7, use `nota == 7`.

---

Se precisar de mais ajuda, é só avisar!

### IA especializada

[Explicação de conceito]
# Erro na condição do if
O problema está na condição do if que sempre é verdadeira. Isso acontece porque a condição usa um operador errado para comparar valores.

## Sobre o erro
O programa sempre imprime "Aprovado" porque a condição do if não compara, mas sim atribui o valor 7 para a variável `nota`. Isso faz a condição ser sempre verdadeira.

## Passos
1. Leia a linha do if com atenção para identificar o que está sendo testado.
2. Compare o que está dentro dos parênteses do if com o que deveria ser para testar se a nota é igual a 7.
3. Teste o programa com uma nota diferente de 7 para ver se o resultado muda.

## Pistas
Pista 1: Olhe para o símbolo que está entre `nota` e `7` na condição do if.
Pista 2: Esse símbolo não está verificando se `nota` é igual a 7, mas sim atribuindo o valor 7 para `nota`.
Pista 3: O que acontece quando você usa um operador que atribui valor dentro de uma condição? Isso faz a condição ser verdadeira ou falsa?

## Ponto de atenção
Confundir o operador de comparação com o operador de atribuição dentro da condição do if.

## Pense nisso
O que a condição do if precisa fazer para decidir corretamente se a nota é 7?

## Próximo passo
Rode o programa com a nota 5 e observe qual mensagem aparece.

Dica de estudo: Pratique a diferença entre operadores de comparação e atribuição com exemplos simples.

*Fontes:* Henning, Summerfeldt e Parker (2022); Mayer (2020); Kofler et al. (2024); Souza (2026); McCall e Kölling (2019); Souza (2026); Ma, Shen, Koedinger e Wu (2023)

## Cenário 4 — Ordem dos else if

```text
Perfil pedagógico (sintético): P3 — Organização
- Respostas médias
- Uma pista por vez
- Nível: iniciante
- Tenho dificuldade para organizar as etapas
- Gosto de saber o que vem depois
- Passo a passo
- Perguntas que me fazem pensar
Observações: "Tem dificuldade para planejar as etapas de um exercício."
```

**Dúvida:** Meu programa sempre mostra "Regular", mesmo quando a nota é 10. O que estou fazendo errado?

```
function conceito(nota) {
  if (nota >= 5) {
    return "Regular";
  } else if (nota >= 7) {
    return "Bom";
  } else if (nota >= 9) {
    return "Ótimo";
  }
  return "Insuficiente";
}

console.log(conceito(10));
```

### IA genérica

O problema está na ordem das condições do seu `if`. Você está verificando primeiro se a nota é maior ou igual a 5, e se essa condição for verdadeira, o código já retorna `"Regular"` e não verifica as outras condições.

Como 10 é maior que 5, a primeira condição é satisfeita e o programa retorna `"Regular"` sem chegar nas outras verificações.

### Como corrigir?

Você deve verificar as condições do maior valor para o menor, assim:

```javascript
function conceito(nota) {
  if (nota >= 9) {
    return "Ótimo";
  } else if (nota >= 7) {
    return "Bom";
  } else if (nota >= 5) {
    return "Regular";
  }
  return "Insuficiente";
}

console.log(conceito(10)); // Ótimo
```

### Explicação

- Primeiro verifica se a nota é maior ou igual a 9 (Ótimo).
- Depois se é maior ou igual a 7 (Bom).
- Depois se é maior ou igual a 5 (Regular).
- Se não for nenhuma dessas, retorna Insuficiente.

Assim, para nota 10, o resultado será `"Ótimo"`.

### IA especializada

[Explicação de conceito]
# Ordem das condições no if
O programa verifica as condições na ordem que aparecem e para no primeiro verdadeiro. Isso pode fazer com que uma condição mais geral apareça antes da mais específica, causando resultados inesperados.

## Sobre o erro
O programa não apresenta erro de sintaxe, mas a lógica das condições está invertida, fazendo com que o resultado sempre seja "Regular" para notas maiores ou iguais a 5.

## Passos
1. Leia a primeira condição do if e pense para quais valores ela será verdadeira.
2. Compare a segunda condição com a primeira: para quais valores ela deveria ser verdadeira?
3. Observe a ordem das condições e pense se a mais específica está depois da mais geral.
4. Reordene as condições para que as mais específicas sejam verificadas primeiro e teste com o valor 10.

## Pistas
Pista 1: Observe a condição do primeiro if: para quais notas ela retorna "Regular"?
Pista 2: A condição para "Regular" aceita notas maiores ou iguais a 5, então notas maiores que 7 ou 9 também entram nela.
Pista 3: Se a nota 10 já satisfaz a primeira condição, as outras nunca são testadas. Como mudar a ordem para que notas maiores que 9 sejam reconhecidas primeiro?

## Ponto de atenção
Em estruturas condicionais encadeadas, a ordem das condições importa muito para o resultado final.

## Pense nisso
Como a ordem das condições afeta qual texto é retornado para a nota 10?

## Próximo passo
Reorganize as condições para que as notas maiores sejam verificadas antes das menores e rode o programa com o valor 10.

Dica de estudo: Estude a lógica das estruturas if-else e pratique escrevendo condições do mais específico para o mais geral.

*Fontes:* Kofler et al. (2024); Souza (2026); Henning, Summerfeldt e Parker (2022); Wood, Bruner e Ross (1976); McCall e Kölling (2019); Souza (2026); Denny et al. (2021)

## Cenário 5 — Laço que para antes (perfil P1)

```text
Perfil pedagógico (sintético): P1 — Atenção sustentada
- Respostas curtas
- Uma pista por vez
- Nível: iniciante
- Perco o foco com facilidade
- Textos longos me cansam
- Passo a passo
Observações: "Perde o foco em explicações longas; prefere uma tarefa por vez."
```

**Dúvida:** Não entendi por que meu for não está repetindo corretamente. Eu queria mostrar de 1 até 10.

```
for i in range(1, 10):
    print(i)
```

### IA genérica

O seu código está quase correto, mas o motivo pelo qual ele não imprime até o número 10 é porque a função `range` em Python gera números **até, mas não incluindo**, o valor final.

No seu código:

```python
for i in range(1, 10):
    print(i)
```

O `range(1, 10)` gera os números de 1 até 9, **não incluindo o 10**.

Se você quer imprimir de 1 até 10, precisa colocar o valor 11 como limite superior:

```python
for i in range(1, 11):
    print(i)
```

Assim, o `range` vai gerar os números de 1 até 10, e o `print` vai mostrar todos eles.

---

**Resumo:**

- `range(início, fim)` gera números de `início` até `fim - 1`.
- Para incluir o 10, use `range(1, 11)`.

Se precisar de mais alguma coisa, é só falar!

### IA especializada

[Explicação de conceito]
# Entenda o intervalo do range
O comando `range(1, 10)` gera números de 1 até 9, não incluindo o 10. Isso é normal e esperado no Python.

## Sobre o erro
Não há erro de sintaxe; o código roda, mas o resultado não inclui o 10 porque o `range` não inclui o limite superior.

## Passos
1. Observe quais números aparecem ao rodar seu código.
2. Compare esses números com o que você esperava mostrar.
3. Pesquise como o `range` funciona para entender seu comportamento.

## Pistas
Pista 1: Olhe para os números que aparecem quando o código roda.
Pista 2: Note que o último número mostrado é 9, não 10.
Pista 3: O `range` inclui o primeiro número, mas não inclui o segundo; o que isso significa para o seu caso?

## Ponto de atenção
O `range` em Python sempre exclui o número final, o que pode confundir quem espera incluir esse número.

## Pense nisso
Se o `range(1, 10)` não inclui o 10, como você mudaria para que o 10 apareça?

## Próximo passo
Rode o código com `range(1, 11)` e veja o que acontece.

Dica de estudo: Teste pequenos exemplos para entender como funções padrão funcionam.

*Fontes:* Henning, Summerfeldt e Parker (2022); Souza (2026); Kofler et al. (2024); Mayer (2020); McCall e Kölling (2019); Souza (2026)

## Cenário 6 — Laço que para antes (perfil P5)

```text
Perfil pedagógico (sintético): P5 — Previsibilidade e respostas detalhadas
- Respostas detalhadas
- Todas as pistas juntas
- Nível: intermediário
- Gosto de saber o que vem depois
- Gosto de instruções diretas
- Exemplos antes da teoria
- Perguntas que me fazem pensar
Observações: "Gosta de explicações completas, sempre no mesmo formato."
```

**Dúvida:** Não entendi por que meu for não está repetindo corretamente. Eu queria mostrar de 1 até 10.

```
for i in range(1, 10):
    print(i)
```

### IA genérica

O problema do seu código é que o `range(1, 10)` gera números começando em 1 até **9**, pois o segundo parâmetro do `range` é exclusivo (não inclui o valor final).

Se você quer mostrar de 1 até 10, precisa colocar o 11 como segundo parâmetro:

```python
for i in range(1, 11):
    print(i)
```

Assim, o `range` vai gerar os números de 1 até 10, inclusive.

### IA especializada

[Explicação de conceito]
# Entendendo o funcionamento do range
O comando `range` em Python gera uma sequência de números que vai até um valor antes do limite superior. Por isso, ao usar `range(1, 10)`, o número 10 não aparece na repetição. É importante saber que o limite superior é exclusivo.

## Sobre o erro
Não há erro de sintaxe; o código roda, mas o laço não inclui o número 10 porque o `range` em Python não inclui o limite superior.

## Passos
1. Observe o que o `range(1, 5)` gera quando usado em um laço `for`.
2. Rode um código simples que imprima os números gerados por `range(1, 5)` para ver quais valores aparecem.
3. Compare os valores impressos com o que você esperava que aparecesse.
4. Entenda que o segundo número no `range` é o limite que não será incluído na sequência.
5. Reflita sobre como alterar o código para incluir o número 10 na impressão.
6. Teste a alteração para confirmar que o número 10 aparece no resultado.

## Pistas
Pista 1: Olhe para o argumento do `range` que define o limite superior da sequência.
Pista 2: O `range` gera números começando do primeiro valor, mas para antes do segundo valor.
Pista 3: Para incluir o número 10, o limite superior do `range` precisa ser maior que 10.

## Ponto de atenção
Lembre-se que o `range` inclui o número inicial, mas exclui o número final.

## Pense nisso
O que acontece se você usar `range(1, 11)` em vez de `range(1, 10)`?

## Próximo passo
Rode o código com `range(1, 11)` e observe quais números são impressos.

Dica de estudo: Teste pequenos exemplos para entender como funções e comandos funcionam antes de aplicar no código maior.

*Fontes:* Kofler et al. (2024); Wood, Bruner e Ross (1976); Souza (2026); Henning, Summerfeldt e Parker (2022); McCall e Kölling (2019); Souza (2026)

## Cenário 7 — Laço infinito

```text
Perfil pedagógico (sintético): P4 — Sobrecarga com muita informação
- Respostas curtas
- Uma pista por vez
- Nível: nunca programei
- Textos longos me cansam
- Perco o foco com facilidade
- Comparações com o dia a dia
Observações: "Fica sobrecarregado(a) com muitas informações ao mesmo tempo."
```

**Dúvida:** Meu programa não para nunca e fica imprimindo 0 sem parar. Como resolvo?

```
#include <stdio.h>

int main() {
    int i = 0;
    while (i < 10) {
        printf("%d\n", i);
    }
    return 0;
}
```

### IA genérica

O problema do seu código é que a variável `i` nunca é incrementada dentro do laço `while`. Isso faz com que a condição `i < 10` seja sempre verdadeira (pois `i` permanece 0), e o programa entra em um loop infinito, imprimindo `0` repetidamente.

Para resolver, você precisa incrementar `i` dentro do `while`, por exemplo usando `i++`.

Veja o código corrigido:

```c
#include <stdio.h>

int main() {
    int i = 0;
    while (i < 10) {
        printf("%d\n", i);
        i++;  // Incrementa i para evitar loop infinito
    }
    return 0;
}
```

Agora o programa vai imprimir os números de 0 a 9 e depois terminar normalmente.

### IA especializada

[Entendendo um erro]
# Laço infinito imprimindo 0
O programa não atualiza a variável que controla o laço. Por isso, a condição nunca muda e o laço roda para sempre.

## Sobre o erro
O programa entra em um laço infinito porque a variável `i` nunca é incrementada dentro do `while`. Isso faz a condição `i < 10` ser sempre verdadeira, causando a repetição sem fim.

## Passos
1. Observe a variável usada na condição do laço `while`.
2. Veja se essa variável é alterada dentro do laço.
3. Pense no que precisa acontecer para que a condição do laço fique falsa e o programa pare.

## Pistas
Pista 1: Olhe para a variável `i` na condição do `while`.
Pista 2: Veja se há alguma linha que muda o valor de `i` dentro do laço.
Pista 3: O que acontece se `i` nunca mudar? Como o laço saberia quando parar?

## Ponto de atenção
Esquecer de atualizar a variável que controla o laço é uma armadilha comum em repetições.

## Pense nisso
O que precisa acontecer com `i` dentro do laço para que ele pare de imprimir 0?

## Próximo passo
Adicione uma ação dentro do laço que mude o valor de `i` e rode o programa para ver o resultado.

Dica de estudo: Teste mudanças pequenas no código e observe o efeito imediatamente.

*Fontes:* Henning, Summerfeldt e Parker (2022); Wood, Bruner e Ross (1976); Kofler et al. (2024); Souza (2026); Souza (2026); McCall e Kölling (2019); Ma, Shen, Koedinger e Wu (2023)

## Cenário 8 — Função que não retorna valor (perfil P2)

```text
Perfil pedagógico (sintético): P2 — Instruções objetivas
- Respostas curtas
- Uma pista por vez
- Nível: básico
- Gosto de instruções diretas
- Exemplos antes da teoria
Observações: "Quer saber exatamente o que fazer; entende melhor com exemplos."
```

**Dúvida:** Minha função soma funciona, mas quando uso o resultado dá erro. Por quê?

```
def soma(a, b):
    print(a + b)

total = soma(2, 3) * 2
print(total)
```

```text
5
Traceback (most recent call last):
  File "main.py", line 4, in <module>
    total = soma(2, 3) * 2
TypeError: unsupported operand type(s) for *: 'NoneType' and 'int'
```

### IA genérica

O erro ocorre porque sua função `soma` **não retorna nenhum valor**, ela apenas imprime o resultado. Em Python, quando uma função não tem um `return`, ela retorna `None` por padrão.

No seu código:

```python
def soma(a, b):
    print(a + b)  # Apenas imprime, não retorna

total = soma(2, 3) * 2  # Aqui soma(2, 3) é None, e None * 2 dá erro
print(total)
```

Ao fazer `soma(2, 3) * 2`, você está tentando multiplicar `None` por 2, o que não é permitido, gerando o erro:

```
TypeError: unsupported operand type(s) for *: 'NoneType' and 'int'
```

---

### Como corrigir?

Você deve fazer a função **retornar** o valor da soma, e não apenas imprimir:

```python
def soma(a, b):
    return a + b  # Retorna o resultado

total = soma(2, 3) * 2  # Agora soma(2, 3) retorna 5, e 5 * 2 = 10
print(total)  # Imprime 10
```

Se quiser, pode imprimir dentro da função e também retornar, mas para usar o valor em expressões, o `return` é essencial.

---

### Resumo

- `print()` exibe um valor na tela, mas não retorna nada (retorna `None`).
- `return` envia o valor de volta para quem chamou a função.
- Para usar o resultado da função em cálculos, use `return`.

---

Se precisar, posso ajudar a ajustar seu código!

### IA especializada

[Entendendo um erro]
# Função sem retorno causa erro
Sua função imprime a soma, mas não retorna o valor. Por isso, a variável recebe None e o erro ocorre ao tentar multiplicar.

## Sobre o erro
O erro 'TypeError: unsupported operand type(s) for *: 'NoneType' and 'int'' indica que você tentou multiplicar um valor que é None (ausência de valor) por um número. Isso acontece porque a função não retornou um valor, apenas imprimiu.

## Passos
1. Observe o que a função `soma` faz com o resultado da soma.
2. Verifique o que a função retorna ao ser chamada.
3. Compare o valor retornado pela função com o que você espera usar na multiplicação.

## Pistas
Pista 1: Olhe para a linha que define a função `soma` e veja o que ela faz com `a + b`.
Pista 2: A função imprime o resultado, mas não tem uma instrução que envie um valor de volta para quem chamou.
Pista 3: O erro indica que o valor usado na multiplicação é do tipo None, que é o que uma função retorna quando não tem um retorno explícito.

## Ponto de atenção
Funções que só imprimem não podem ser usadas diretamente em expressões que esperam valores.

## Pense nisso
O que a função `soma` precisa fazer para que o valor da soma possa ser usado depois?

## Próximo passo
Modifique a função para que ela envie o resultado da soma para quem a chamou.

Dica de estudo: Pratique funções com e sem retorno para entender a diferença entre imprimir e retornar valores.

*Fontes:* Ross et al. (2025); Wood, Bruner e Ross (1976); Mayer (2020); Kofler et al. (2024); Souza (2026); Ma, Shen, Koedinger e Wu (2023); McCall e Kölling (2019)

## Cenário 9 — Função que não retorna valor (perfil P3)

```text
Perfil pedagógico (sintético): P3 — Organização
- Respostas médias
- Uma pista por vez
- Nível: iniciante
- Tenho dificuldade para organizar as etapas
- Gosto de saber o que vem depois
- Passo a passo
- Perguntas que me fazem pensar
Observações: "Tem dificuldade para planejar as etapas de um exercício."
```

**Dúvida:** Minha função soma funciona, mas quando uso o resultado dá erro. Por quê?

```
def soma(a, b):
    print(a + b)

total = soma(2, 3) * 2
print(total)
```

```text
5
Traceback (most recent call last):
  File "main.py", line 4, in <module>
    total = soma(2, 3) * 2
TypeError: unsupported operand type(s) for *: 'NoneType' and 'int'
```

### IA genérica

O erro ocorre porque sua função `soma` **não retorna nenhum valor**, ela apenas imprime o resultado da soma. Em Python, quando uma função não tem um `return`, ela retorna `None` por padrão.

No seu código:

```python
def soma(a, b):
    print(a + b)  # Apenas imprime, não retorna

total = soma(2, 3) * 2  # soma(2, 3) retorna None, e None * 2 dá erro
print(total)
```

Aqui, `soma(2, 3)` imprime `5`, mas retorna `None`. Então a expressão `None * 2` gera o erro `TypeError`.

---

### Como corrigir?

Você deve fazer a função **retornar** o valor da soma, e não só imprimir:

```python
def soma(a, b):
    return a + b  # Retorna o resultado

total = soma(2, 3) * 2  # Agora soma(2, 3) retorna 5, e 5 * 2 = 10
print(total)  # Imprime 10
```

Se quiser imprimir dentro da função e também usar o valor, pode fazer assim:

```python
def soma(a, b):
    resultado = a + b
    print(resultado)
    return resultado

total = soma(2, 3) * 2
print(total)
```

---

### Resumo

- `print` só mostra o valor na tela, **não retorna** nada para ser usado.
- `return` envia o valor para quem chamou a função.
- Para usar o resultado da função em cálculos, ela precisa usar `return`.

### IA especializada

[Entendendo um erro]
# Erro ao usar resultado da função
A função imprime o valor, mas não retorna nada, então o resultado é vazio (None). Multiplicar por um número dá erro porque None não é número.

## Sobre o erro
O erro indica que a função não retornou um valor, então `total` ficou com valor vazio (None). Multiplicar None por 2 não é permitido, causando o erro na linha 4.

## Passos
1. Leia o que a função faz com o valor calculado.
2. Veja o que a função devolve quando termina.
3. Observe o que a variável `total` recebe após chamar a função.
4. Entenda por que multiplicar `total` por 2 causa erro.

## Pistas
Pista 1: Olhe para o que a função faz com `a + b` dentro dela.
Pista 2: Note se a função usa a palavra para devolver um valor.
Pista 3: Veja o que a variável `total` recebe depois da chamada da função.

## Ponto de atenção
Funções que só imprimem valores não devolvem resultado para usar depois.

## Pense nisso
O que a função `soma` devolve para quem a chamou?

## Próximo passo
Verifique se a função `soma` está devolvendo um valor com a palavra correta.

Dica de estudo: Pratique a diferença entre imprimir um valor e devolver um valor em funções.

*Fontes:* Ross et al. (2025); Wood, Bruner e Ross (1976); Mayer (2020); Kofler et al. (2024); Souza (2026); Ma, Shen, Koedinger e Wu (2023); McCall e Kölling (2019)

## Cenário 10 — Erro de compilação

```text
Perfil pedagógico (sintético): P1 — Atenção sustentada
- Respostas curtas
- Uma pista por vez
- Nível: iniciante
- Perco o foco com facilidade
- Textos longos me cansam
- Passo a passo
Observações: "Perde o foco em explicações longas; prefere uma tarefa por vez."
```

**Dúvida:** O compilador mostra esse erro e eu não sei o que ele quer dizer.

```
public class Main {
    public static void main(String[] args) {
        String nome = "Ana"
        System.out.println("Olá, " + nome);
    }
}
```

```text
Main.java:3: error: ';' expected
        String nome = "Ana"
                           ^
1 error
```

### IA genérica

O erro que o compilador está mostrando é:

```
error: ';' expected
```

Isso significa que está faltando um ponto e vírgula (`;`) no final da linha.

No seu código, na linha:

```java
String nome = "Ana"
```

você esqueceu de colocar o ponto e vírgula ao final da instrução. Em Java, cada instrução deve terminar com `;`.

O código corrigido fica assim:

```java
public class Main {
    public static void main(String[] args) {
        String nome = "Ana";
        System.out.println("Olá, " + nome);
    }
}
```

Depois de adicionar o ponto e vírgula, o erro deve desaparecer.

### IA especializada

[Entendendo um erro]
# Erro de sintaxe: ponto e vírgula
O erro indica que o compilador esperava um ponto e vírgula no final da linha 3. Isso é necessário para terminar a instrução em Java.

## Sobre o erro
O erro 'error: ';' expected' significa que o compilador esperava encontrar um ponto e vírgula no final da linha 3, mas não encontrou. Isso impede o programa de compilar.

## Passos
1. Vá até a linha 3 do código.
2. Observe o final da linha 3, onde está a declaração da variável `nome`.
3. Verifique se a linha termina com o caractere que indica o fim da instrução em Java.

## Pistas
Pista 1: Olhe para o final da linha 3, onde está a variável `nome`.
Pista 2: Veja se a linha 3 termina com o símbolo que separa as instruções em Java.
Pista 3: A mensagem diz que falta um símbolo específico para terminar a linha 3; qual símbolo costuma finalizar declarações?

## Ponto de atenção
Em Java, cada instrução deve terminar com um ponto e vírgula para o compilador entender onde termina uma linha de código.

## Pense nisso
O que falta no final da linha 3 para que o compilador reconheça o fim da instrução?

## Próximo passo
Adicione o símbolo que indica o fim da instrução na linha 3 e tente compilar novamente.

Dica de estudo: Pratique identificar onde cada instrução termina em pequenos trechos de código para evitar erros de sintaxe.

*Fontes:* Mayer (2020); Henning, Summerfeldt e Parker (2022); Souza (2026); Wood, Bruner e Ross (1976); McCall e Kölling (2019); Denny et al. (2021)

## Cenário 11 — Índice fora do vetor

```text
Perfil pedagógico (sintético): P5 — Previsibilidade e respostas detalhadas
- Respostas detalhadas
- Todas as pistas juntas
- Nível: intermediário
- Gosto de saber o que vem depois
- Gosto de instruções diretas
- Exemplos antes da teoria
- Perguntas que me fazem pensar
Observações: "Gosta de explicações completas, sempre no mesmo formato."
```

**Dúvida:** Meu programa mostra todos os números e depois dá um erro. O que aconteceu?

```
public class Main {
    public static void main(String[] args) {
        int[] numeros = {4, 8, 15, 16, 23};
        for (int i = 0; i <= numeros.length; i++) {
            System.out.println(numeros[i]);
        }
    }
}
```

```text
4
8
15
16
23
Exception in thread "main" java.lang.ArrayIndexOutOfBoundsException: Index 5 out of bounds for length 5
	at Main.main(Main.java:5)
```

### IA genérica

O erro acontece porque o seu laço `for` está tentando acessar um índice que não existe no array.

No seu código:

```java
for (int i = 0; i <= numeros.length; i++) {
    System.out.println(numeros[i]);
}
```

Você está usando a condição `i <= numeros.length`. Como o array `numeros` tem tamanho 5, os índices válidos vão de 0 até 4. Quando `i` chega a 5, o programa tenta acessar `numeros[5]`, que não existe, causando a exceção `ArrayIndexOutOfBoundsException`.

**Como corrigir:**

Altere a condição do laço para `i < numeros.length`:

```java
for (int i = 0; i < numeros.length; i++) {
    System.out.println(numeros[i]);
}
```

Assim, o laço vai iterar pelos índices 0, 1, 2, 3 e 4, que são válidos, e não tentará acessar o índice 5.

---

**Resumo:**

- `numeros.length` é 5.
- Índices válidos: 0, 1, 2, 3, 4.
- Usar `i <= numeros.length` tenta acessar índice 5, que não existe.
- Use `i < numeros.length` para evitar o erro.

### IA especializada

[Entendendo um erro]
# Erro de índice fora do limite
O programa imprime os números corretamente, mas depois tenta acessar uma posição que não existe no vetor, causando o erro. Isso acontece porque o índice usado ultrapassa o tamanho do vetor.

## Sobre o erro
A mensagem `ArrayIndexOutOfBoundsException` indica que o programa tentou acessar uma posição do vetor que não existe. Isso ocorre na linha 5, dentro do laço, quando o índice `i` é 5, mas o vetor tem índices de 0 a 4.

## Passos
1. Observe o valor de `numeros.length` e o intervalo de índices válidos para acessar o vetor.
2. Verifique a condição do laço `for` para entender até qual índice ele está tentando acessar.
3. Compare o índice atual do laço com o tamanho do vetor para identificar onde ocorre o acesso inválido.

## Pistas
Pista 1: Olhe para o valor de `numeros.length` e pense quais índices são válidos para o vetor.
Pista 2: O laço usa `i <= numeros.length`, então veja o que acontece quando `i` é igual a `numeros.length`.
Pista 3: O erro indica que o índice 5 foi acessado, mas o vetor tem tamanho 5; qual é o maior índice válido para acessar o vetor?

## Ponto de atenção
Lembre-se que os índices de um vetor em Java começam em 0 e vão até `length - 1`.

## Pense nisso
Qual é o maior índice válido para acessar o vetor `numeros` com tamanho 5?

## Próximo passo
Verifique a condição do laço `for` e veja se ela permite acessar índices além do tamanho do vetor.

Dica de estudo: Anote os índices válidos de um vetor para visualizar melhor o acesso durante o laço.

*Fontes:* Kofler et al. (2024); Souza (2026); Mayer (2020); Henning, Summerfeldt e Parker (2022); McCall e Kölling (2019); Souza (2026); Denny et al. (2021)

## Cenário 12 — Organizar uma atividade

```text
Perfil pedagógico (sintético): P3 — Organização
- Respostas médias
- Uma pista por vez
- Nível: iniciante
- Tenho dificuldade para organizar as etapas
- Gosto de saber o que vem depois
- Passo a passo
- Perguntas que me fazem pensar
Observações: "Tem dificuldade para planejar as etapas de um exercício."
```

**Dúvida:** Preciso fazer um programa que lê as notas de 10 alunos, calcula a média da turma e diz quantos alunos ficaram acima da média. Não sei por onde começar.

### IA genérica

Claro! Vou te ajudar a fazer esse programa passo a passo em Python.

### Passos para o programa:
1. Ler as notas de 10 alunos.
2. Calcular a média da turma.
3. Contar quantos alunos ficaram acima da média.
4. Mostrar o resultado.

### Código exemplo:

```python
# Lista para armazenar as notas
notas = []

# Ler as notas dos 10 alunos
for i in range(10):
    nota = float(input(f"Digite a nota do aluno {i+1}: "))
    notas.append(nota)

# Calcular a média da turma
media = sum(notas) / len(notas)

# Contar quantos alunos ficaram acima da média
acima_da_media = 0
for nota in notas:
    if nota > media:
        acima_da_media += 1

# Mostrar os resultados
print(f"\nMédia da turma: {media:.2f}")
print(f"Quantidade de alunos acima da média: {acima_da_media}")
```

### Como funciona:
- Usamos uma lista para guardar as notas.
- O `for` lê as notas uma por uma.
- Calculamos a média somando todas as notas e dividindo pelo total.
- Depois, verificamos quantas notas são maiores que a média.
- Por fim, mostramos a média e a quantidade de alunos acima da média.

Se quiser, posso ajudar a melhorar ou adaptar o programa!

### IA especializada

[Organizando a atividade]
# Organize o programa em etapas claras
Dividir o problema em partes facilita a programação e o entendimento. Primeiro, leia as notas; depois, calcule a média; por fim, conte quantos alunos ficaram acima da média.

## Passos
1. Liste as ações que o programa precisa fazer, uma por uma.
2. Escreva um pequeno código para ler as notas e armazená-las.
3. Calcule a média das notas armazenadas.
4. Conte quantos alunos têm nota maior que a média e mostre o resultado.

## Pistas
Pista 1: Olhe para o enunciado e identifique as tarefas principais que o programa deve fazer.
Pista 2: Pense em como guardar as notas para depois usar no cálculo da média.
Pista 3: Para contar alunos acima da média, você precisa comparar cada nota com o valor da média; como fazer isso?

## Ponto de atenção
Não tente fazer tudo de uma vez; programe uma etapa, teste, e só depois passe para a próxima.

## Pense nisso
Quais são as etapas que seu programa precisa executar para resolver o problema?

## Próximo passo
Liste as ações que o programa precisa fazer, uma por uma.

Dica de estudo: Divida tarefas grandes em pequenos passos e programe um de cada vez.

*Fontes:* Souza (2026); Kofler et al. (2024); Mayer (2020); National Institute of Mental Health (2024); Souza (2026); McCall e Kölling (2019); Ma, Shen, Koedinger e Wu (2023)

