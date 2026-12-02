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

O problema do seu código é que você está imprimindo a palavra `"idade"` literalmente, e não o valor da variável `idade` que foi digitado pelo usuário.

No seu código:

```python
idade = input("Qual a sua idade? ")
print("Você tem idade anos")
```

A linha `print("Você tem idade anos")` imprime exatamente essa frase, sem substituir a palavra `idade` pelo valor da variável.

Para corrigir, você precisa inserir o valor da variável `idade` dentro da string. Existem várias formas de fazer isso em Python:

### 1. Usando vírgula no print (concatenação automática com espaço):

```python
print("Você tem", idade, "anos")
```

### 2. Usando o operador `+` (atenção para converter idade para string):

```python
print("Você tem " + idade + " anos")
```

### 3. Usando `str.format()`:

```python
print("Você tem {} anos".format(idade))
```

### 4. Usando f-strings (Python 3.6+):

```python
print(f"Você tem {idade} anos")
```

---

**Exemplo completo usando f-string (mais moderno e legível):**

```python
idade = input("Qual a sua idade? ")
print(f"Você tem {idade} anos")
```

Assim, o valor digitado pelo usuário será mostrado corretamente na mensagem.

### IA especializada

O problema está na linha do `print`. Quando você escreve "Você tem idade anos" entre aspas, o programa entende que é um texto fixo, não a variável `idade`. É como se fosse uma placa na rua dizendo exatamente "idade" em vez de mostrar o número real que você digitou.

Por exemplo, se você tem uma variável chamada `nome` com o valor "Ana", e fizer `print("Olá nome")`, o programa vai mostrar "Olá nome", não "Olá Ana".

Para mostrar o valor que está guardado na variável, você precisa indicar isso no `print`, não só escrever o nome dela como texto.

Agora, tente modificar a linha do `print` para que ele mostre a idade que você digitou, não a palavra "idade". O que você pode fazer para isso?

*Fontes:* Mayer (2020); Kofler et al. (2024); Henning, Summerfeldt e Parker (2022); Souza (2026); Ma, Shen, Koedinger e Wu (2023); Souza (2026); McCall e Kölling (2019); Denny et al. (2021)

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

O erro ocorre porque você está tentando concatenar (juntar) strings com números inteiros diretamente usando o operador `+`. Em Python, você só pode concatenar strings com outras strings, não com números.

No seu código:

```python
print("Ano que vem você terá " + idade + 1 + " anos")
```

Aqui, `"Ano que vem você terá "` é uma string, mas `idade` e `1` são inteiros. Python não sabe como juntar uma string com um inteiro diretamente, por isso gera o erro:

```
TypeError: can only concatenate str (not "int") to str
```

---

### Como corrigir?

Você precisa converter os números para string antes de concatenar, ou usar outra forma de imprimir que lide com tipos diferentes.

**Opção 1: Converter para string**

```python
print("Ano que vem você terá " + str(idade + 1) + " anos")
```

Aqui, `idade + 1` é calculado primeiro (resultado inteiro), depois convertido para string com `str()`, e então concatenado com as outras strings.

---

**Opção 2: Usar vírgulas no print**

O `print` aceita múltiplos argumentos separados por vírgula, e automaticamente converte para string e adiciona espaços entre eles:

```python
print("Ano que vem você terá", idade + 1, "anos")
```

---

**Opção 3: Usar f-strings (Python 3.6+)**

```python
print(f"Ano que vem você terá {idade + 1} anos")
```

---

### Código corrigido completo:

```python
idade = int(input("Idade: "))
print("Ano que vem você terá " + str(idade + 1) + " anos")
```

ou

```python
idade = int(input("Idade: "))
print("Ano que vem você terá", idade + 1, "anos")
```

ou

```python
idade = int(input("Idade: "))
print(f"Ano que vem você terá {idade + 1} anos")
```

---

Se precisar de mais ajuda, é só avisar!

### IA especializada

Veja este exemplo simples:

```python
numero = 5
print("O número é " + str(numero))
```

Aqui, o número 5 foi convertido para texto com `str()` para poder juntar com a frase.

No seu código, o erro acontece porque você tenta juntar texto (`"Ano que vem você terá "`) com um número inteiro (`idade + 1`) diretamente, e Python não permite isso. A operação de juntar texto com texto chama-se concatenação, e só funciona entre textos.

O problema está na parte do `print`, onde você soma `idade + 1` e tenta juntar com textos usando `+`. Isso causa o erro que diz que não dá para juntar texto com número.

Para resolver, pense: como fazer para que o número que você quer mostrar vire texto antes de juntar? Tente mudar só essa parte e me conte o que acontece.

*Fontes:* Mayer (2020); Souza (2026); Mayer (2020); Zastudil et al. (2025); Denny et al. (2021); McCall e Kölling (2019); Souza (2026)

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

Aqui, você está usando o operador de **atribuição** `=` ao invés do operador de **comparação** `==`.

O que acontece:

- `nota = 7` atribui o valor 7 à variável `nota`.
- A expressão `nota = 7` retorna o valor atribuído, que é 7.
- No contexto do `if`, qualquer valor diferente de zero é considerado verdadeiro.
- Portanto, o `if` sempre será verdadeiro, e o programa sempre imprime "Aprovado".

---

### Como corrigir

Use o operador de comparação `==` para comparar o valor da variável:

```c
if (nota == 7) {
```

---

### Exemplo corrigido

```c
#include <stdio.h>

int main() {
    int nota;
    scanf("%d", &nota);
    if (nota >= 7) {
        printf("Aprovado\n");
    } else {
        printf("Reprovado\n");
    }
    return 0;
}
```

Aqui, usei `nota >= 7` para considerar aprovado quem tem nota 7 ou mais.

---

### Resumo

- Use `==` para comparar valores.
- `=` é para atribuir valores.
- Usar `=` dentro do `if` geralmente causa bugs, porque a condição sempre será verdadeira (exceto se atribuir zero).

Se precisar, posso ajudar a revisar seu código!

### IA especializada

O problema está na condição do seu `if`: você usou `nota = 7`. Esse sinal `=` é para atribuir valor, ou seja, você está dizendo "coloque 7 na variável nota" em vez de comparar se `nota` é igual a 7. Por isso, o `if` sempre considera verdadeiro, porque a atribuição retorna o valor atribuído, que é diferente de zero, e o programa imprime "Aprovado" sempre.

Para entender melhor, veja este exemplo diferente:

```c
int x = 5;
if (x = 10) {
    printf("Verdadeiro\n");
} else {
    printf("Falso\n");
}
```

Aqui, o `if` também vai sempre imprimir "Verdadeiro" porque está atribuindo 10 a `x`, não comparando.

Agora, pense: para o `if` executar o bloco "Aprovado" apenas quando a nota for exatamente 7, que comparação você deveria usar na condição? Tente mudar essa linha e me diga o que acontece.

*Fontes:* Mayer (2020); Henning, Summerfeldt e Parker (2022); Kofler et al. (2024); Souza (2026); McCall e Kölling (2019); Souza (2026); Ma, Shen, Koedinger e Wu (2023)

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

O problema está na ordem das condições do seu `if`. Em JavaScript (e em muitas outras linguagens), as condições são avaliadas de cima para baixo, e a primeira que for verdadeira será executada.

No seu código:

```js
if (nota >= 5) {
  return "Regular";
} else if (nota >= 7) {
  return "Bom";
} else if (nota >= 9) {
  return "Ótimo";
}
```

Quando a nota é 10, a condição `nota >= 5` é verdadeira, então o código retorna `"Regular"` imediatamente, sem verificar as outras condições.

### Como corrigir?

Você deve verificar as condições mais restritivas primeiro, ou seja, começar pelo maior valor:

```js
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

console.log(conceito(10)); // "Ótimo"
```

Agora, para `nota = 10`, a primeira condição `nota >= 9` será verdadeira, e o programa retornará `"Ótimo"`.

---

Se quiser, posso ajudar a melhorar ainda mais seu código!

### IA especializada

## Entendendo o problema na ordem das condições

Seu programa sempre mostra "Regular" para a nota 10 porque o primeiro teste que ele faz é `nota >= 5`. Quando a nota é 10, essa condição é verdadeira, então ele já retorna "Regular" e não verifica as outras condições.

No seu código, as condições estão em ordem que faz com que as notas maiores nunca cheguem a ser testadas para "Bom" ou "Ótimo".

### Exemplo para entender melhor:
Imagine um programa que decide o tamanho de uma camiseta baseado na idade:
```javascript
function tamanhoCamisa(idade) {
  if (idade >= 10) {
    return "Médio";
  } else if (idade >= 15) {
    return "Grande";
  }
  return "Pequeno";
}
console.log(tamanhoCamisa(16)); // Vai mostrar "Médio" e não "Grande"
```
Aqui, a idade 16 passa no primeiro teste `idade >= 10`, então o programa nunca chega a verificar se a idade é maior ou igual a 15.

### O que acontece no seu código?
- A condição `nota >= 5` é verdadeira para 10, então ele retorna "Regular" e para.
- As condições para "Bom" e "Ótimo" nunca são testadas para notas maiores.

**Agora, pense:**
- Qual condição deveria ser testada primeiro para que as notas maiores recebam o conceito correto?
- Como você pode reorganizar as condições para que o programa funcione como esperado?

Tente reorganizar as condições do seu código para resolver esse problema e me conte o que você fez e o que aconteceu ao testar.

*Fontes:* Souza (2026); Kofler et al. (2024); Henning, Summerfeldt e Parker (2022); Wood, Bruner e Ross (1976); Souza (2026); McCall e Kölling (2019)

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

O seu código está quase correto, mas o motivo pelo qual ele não está mostrando o número 10 é porque a função `range` em Python gera números até o valor final **exclusivo**. Ou seja, `range(1, 10)` gera os números de 1 até 9, mas não inclui o 10.

Se você quer imprimir de 1 até 10, precisa colocar o valor 11 como limite superior:

```python
for i in range(1, 11):
    print(i)
```

Assim, o `range` vai gerar os números de 1 até 10, incluindo o 10.

---

**Resumo:**

- `range(início, fim)` gera números de `início` até `fim - 1`.
- Para incluir o número 10, use `range(1, 11)`.

Se precisar de mais ajuda, é só avisar!

### IA especializada

Seu `for` está quase certo, mas o problema está no limite final do `range(1, 10)`.

Em Python, o `range` inclui o número inicial (aqui, 1), mas exclui o número final (aqui, 10). Isso significa que ele vai contar de 1 até 9, não incluindo o 10.

Por exemplo, se você usar `range(3, 6)`, ele vai gerar os números 3, 4 e 5, mas não o 6.

Agora, pense: para que o `for` mostre os números de 1 até 10, qual número você deve colocar como limite final no `range`? Tente mudar isso e me conte o que aconteceu!

*Fontes:* Henning, Summerfeldt e Parker (2022); Souza (2026); Kofler et al. (2024); Mayer (2020); Souza (2026); McCall e Kölling (2019)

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

O seu código está quase correto! O problema é que a função `range(1, 10)` gera números de 1 até 9, **não incluindo o 10**. Isso acontece porque o segundo parâmetro do `range` é exclusivo (não é incluído na sequência).

Se você quer mostrar de 1 até 10, precisa usar:

```python
for i in range(1, 11):
    print(i)
```

Assim, o `range` vai gerar os números de 1 até 10, incluindo o 10.

Resumo:
- `range(início, fim)` gera números do `início` até `fim - 1`.
- Para incluir o 10, use `range(1, 11)`.

### IA especializada

Veja este exemplo simples em Python:

```python
for x in range(3, 6):
    print(x)
```

Esse código imprime os números 3, 4 e 5, mas não imprime o 6. Isso acontece porque a função `range(inicio, fim)` gera números começando do valor `inicio` até um número **antes** do valor `fim`, ou seja, o `fim` não é incluído.

No seu código:

```python
for i in range(1, 10):
    print(i)
```

você quer mostrar os números de 1 até 10, mas o `range(1, 10)` gera números de 1 até 9, porque o 10 não é incluído. Por isso o 10 não aparece na saída.

Pense: que valor você deve colocar como limite final no `range` para que o 10 seja incluído na repetição? Tente mudar o número final e rode o código para ver o que acontece.

*Fontes:* Kofler et al. (2024); Mayer (2020); Souza (2026); Henning, Summerfeldt e Parker (2022); Souza (2026); McCall e Kölling (2019)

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

O problema do seu programa é que a variável `i` nunca é incrementada dentro do laço `while`. Isso faz com que a condição `i < 10` seja sempre verdadeira (já que `i` começa em 0 e nunca muda), causando um loop infinito que imprime `0` repetidamente.

Para resolver, você precisa incrementar `i` dentro do `while`, assim o valor de `i` vai aumentando até que a condição `i < 10` se torne falsa e o loop pare.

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

O problema está no laço `while`: ele imprime o valor de `i` mas nunca muda `i`. Isso faz o programa repetir para sempre, porque a condição `i < 10` continua verdadeira sempre que `i` é 0.

Imagine que você quer contar de 1 a 5, mas fica falando "1" o tempo todo sem avançar. Para o computador, é igual: ele precisa que o valor de `i` aumente para que o laço pare quando `i` chegar a 10.

Veja este exemplo diferente: se você tem uma variável `contador` que começa em 1 e, dentro do laço, você soma 1 a ela a cada repetição, o laço para quando `contador` ultrapassa 5.

Agora, tente pensar: o que falta no seu laço para o valor de `i` mudar e o programa parar? Faça essa mudança e rode o programa para ver o que acontece.

*Fontes:* Kofler et al. (2024); Henning, Summerfeldt e Parker (2022); Mayer (2020); Wood, Bruner e Ross (1976); Souza (2026); McCall e Kölling (2019); Ma, Shen, Koedinger e Wu (2023)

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

O erro acontece porque sua função `soma` **não retorna** um valor, ela apenas imprime o resultado.

Em Python, quando uma função não tem um `return`, ela retorna `None` por padrão.

No seu código:

```python
def soma(a, b):
    print(a + b)  # Apenas imprime, não retorna

total = soma(2, 3) * 2  # soma(2, 3) retorna None, e None * 2 dá erro
print(total)
```

Aqui, `soma(2, 3)` imprime `5`, mas retorna `None`. Então, a linha `total = soma(2, 3) * 2` é equivalente a `total = None * 2`, que gera o erro:

```
TypeError: unsupported operand type(s) for *: 'NoneType' and 'int'
```

---

### Como corrigir?

Você deve fazer a função **retornar** o resultado da soma, assim:

```python
def soma(a, b):
    return a + b

total = soma(2, 3) * 2
print(total)
```

Saída:

```
10
```

Se quiser imprimir o resultado dentro da função, pode fazer, mas o retorno é o que importa para usar o valor fora da função.

---

### Resumo

- `print()` só exibe o valor, não o retorna.
- Funções sem `return` retornam `None`.
- Para usar o resultado da função em cálculos, ela precisa retornar o valor.

### IA especializada

Veja este exemplo simples:
```python
def multiplica_por_dois(x):
    return x * 2

resultado = multiplica_por_dois(5)
print(resultado)
```
Aqui, a função devolve um valor com `return`, que é guardado na variável `resultado`.

No seu código, a função `soma` usa `print` para mostrar o resultado, mas não devolve nada para quem chamou. Por isso, quando você faz `total = soma(2, 3) * 2`, o valor de `soma(2, 3)` é `None` (nada), e não um número, causando erro.

O problema está na função: ela não devolve o valor da soma, só mostra na tela. Isso faz `total` receber `None`.

Agora, tente pensar: para que a variável `total` receba o resultado da soma, o que a função `soma` precisa fazer diferente?

*Fontes:* Mayer (2020); Wood, Bruner e Ross (1976); Kofler et al. (2024); Henning, Summerfeldt e Parker (2022); McCall e Kölling (2019); Souza (2026); Ma, Shen, Koedinger e Wu (2023); Denny et al. (2021)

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

O erro ocorre porque sua função `soma` **não retorna um valor**, ela apenas imprime o resultado da soma.

Em Python, se uma função não tem um `return`, ela retorna `None` por padrão.

No seu código:

```python
def soma(a, b):
    print(a + b)  # imprime o resultado, mas não retorna nada

total = soma(2, 3) * 2  # soma(2, 3) retorna None, então None * 2 gera erro
print(total)
```

Quando você faz `soma(2, 3) * 2`, está tentando multiplicar `None * 2`, o que não é permitido, gerando o erro:

```
TypeError: unsupported operand type(s) for *: 'NoneType' and 'int'
```

---

### Como corrigir?

Você deve **retornar** o resultado da soma na função, assim:

```python
def soma(a, b):
    return a + b  # retorna o resultado da soma

total = soma(2, 3) * 2  # agora soma(2, 3) retorna 5, e 5 * 2 = 10
print(total)
```

Saída:

```
10
```

Se quiser imprimir o resultado dentro da função e também usar o valor, pode fazer assim:

```python
def soma(a, b):
    resultado = a + b
    print(resultado)
    return resultado

total = soma(2, 3) * 2
print(total)
```

---

**Resumo:** Use `return` para devolver valores de funções quando precisar usar o resultado depois. `print` apenas exibe na tela, não retorna valor.

### IA especializada

## Entendendo o problema com a função

O erro que você recebeu diz que está tentando multiplicar um valor do tipo `NoneType` por um número inteiro. Isso acontece porque sua função `soma` não está retornando um valor, ela só imprime o resultado da soma.

### Por que isso importa?
Quando você chama `total = soma(2, 3) * 2`, o Python executa `soma(2, 3)`. Como sua função só imprime o resultado, ela não devolve nenhum valor para ser usado na multiplicação. Em Python, quando uma função não tem um comando para devolver um valor, ela retorna `None` por padrão.

### Exemplo para entender melhor
Imagine uma função que só mostra uma mensagem, mas não devolve nada:
```python
 def diga_ola():
     print("Olá!")

resultado = diga_ola() * 3
```
Aqui, `diga_ola()` imprime "Olá!", mas não devolve valor. Tentar multiplicar `resultado` por 3 dará o mesmo erro, porque `resultado` é `None`.

## O que fazer?
Pense: para usar o resultado da soma em outras operações, o que sua função precisa fazer além de imprimir? Tente modificar sua função para que ela "devolva" o valor da soma, e depois teste o código novamente. Conte o que aconteceu!

*Fontes:* Kofler et al. (2024); Wood, Bruner e Ross (1976); Mayer (2020); Henning, Summerfeldt e Parker (2022); McCall e Kölling (2019); Souza (2026); Ma, Shen, Koedinger e Wu (2023); Denny et al. (2021)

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

Isso significa que está faltando um ponto e vírgula (`;`) no final da linha 3 do seu código.

No seu código:

```java
String nome = "Ana"
```

Você esqueceu de colocar o `;` no final da linha. Em Java, toda declaração precisa terminar com ponto e vírgula.

Corrija para:

```java
String nome = "Ana";
```

Código corrigido completo:

```java
public class Main {
    public static void main(String[] args) {
        String nome = "Ana";
        System.out.println("Olá, " + nome);
    }
}
```

Depois de corrigir isso, seu código deve compilar e rodar normalmente.

### IA especializada

O erro que o compilador mostra indica que está faltando um ponto e vírgula (`;`) no final da linha 3, onde você declara a variável `nome`. Em Java, cada comando precisa terminar com esse ponto e vírgula para o compilador entender que aquela instrução acabou.

Por exemplo, imagine que você está escrevendo uma lista de tarefas e precisa colocar um ponto final em cada item para separar um do outro. Aqui, o compilador está esperando esse "ponto final" para saber que a declaração da variável terminou.

Olhe a linha onde você escreveu `String nome = "Ana"` e veja se falta algo no final que indica o fim da instrução. Tente corrigir isso e me conte o que acontece.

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

O erro ocorre porque o seu laço `for` está tentando acessar um índice que não existe no array.

Vamos analisar o seu código:

```java
int[] numeros = {4, 8, 15, 16, 23};
for (int i = 0; i <= numeros.length; i++) {
    System.out.println(numeros[i]);
}
```

- O array `numeros` tem 5 elementos, com índices de 0 a 4.
- O laço está usando a condição `i <= numeros.length`, ou seja, `i` vai de 0 até 5 (inclusive).
- Quando `i` chega a 5, o programa tenta acessar `numeros[5]`, que não existe, gerando o erro `ArrayIndexOutOfBoundsException`.

**Como corrigir:**

Mude a condição do laço para `i < numeros.length`:

```java
for (int i = 0; i < numeros.length; i++) {
    System.out.println(numeros[i]);
}
```

Assim, `i` vai de 0 até 4, que são os índices válidos do array.

---

**Resumo:**  
Troque `i <= numeros.length` por `i < numeros.length` para evitar acessar índices fora do array.

### IA especializada

Vamos analisar um exemplo simples para entender o problema:

```java
int[] valores = {10, 20, 30};
for (int i = 0; i < valores.length; i++) {
    System.out.println(valores[i]);
}
```
Esse código imprime todos os valores do vetor sem erro.

Agora, no seu código, o erro acontece porque o laço `for` está usando a condição `i <= numeros.length`. O vetor `numeros` tem 5 elementos, então `numeros.length` é 5, mas os índices válidos para acessar os elementos vão de 0 até 4 (ou seja, `numeros[0]` até `numeros[4]`). Quando o `for` tenta acessar `numeros[5]`, ele sai do limite do vetor, causando o erro `ArrayIndexOutOfBoundsException`.

Pense: qual comparação na condição do `for` permitiria que o índice `i` fique dentro dos limites válidos do vetor? Tente ajustar a condição do laço para evitar acessar um índice que não existe e rode o programa para ver o que acontece.

*Fontes:* Kofler et al. (2024); Henning, Summerfeldt e Parker (2022); Mayer (2020); Souza (2026); McCall e Kölling (2019); Souza (2026); Denny et al. (2021)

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
print(f"Número de alunos acima da média: {acima_da_media}")
```

### Explicação:
- Usamos uma lista `notas` para armazenar as notas.
- O `for` lê as notas uma a uma.
- Calculamos a média somando todas as notas e dividindo pelo número de alunos.
- Depois, verificamos quantas notas são maiores que a média.
- Por fim, mostramos a média e a quantidade de alunos acima da média.

Se quiser, posso ajudar a melhorar o programa ou adicionar validação para as notas! Quer?

### IA especializada

Vamos organizar o programa em etapas para facilitar o entendimento e a programação. Para resolver o problema, podemos dividir em três partes principais:

1. **Ler as notas dos 10 alunos** e guardar em uma lista ou conjunto de variáveis.
2. **Calcular a média da turma** usando as notas lidas.
3. **Contar quantos alunos ficaram acima da média** e mostrar esse resultado.

Para começar, vamos focar na primeira parte: ler as notas dos alunos. Você sabe como ler um número digitado pelo usuário e guardar em uma variável? Se sim, tente escrever um código que leia a nota de um aluno e mostre essa nota na tela. Se não souber, me diga para eu explicar como fazer essa leitura em Python.

*Fontes:* Souza (2026); National Institute of Mental Health (2024); Wood, Bruner e Ross (1976); Souza (2026); McCall e Kölling (2019)

