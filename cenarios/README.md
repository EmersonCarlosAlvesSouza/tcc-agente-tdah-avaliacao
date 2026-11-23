# Cenários de avaliação

Doze cenários simulados, cada um com uma dúvida de programação e um perfil pedagógico sintético. As duas versões (IA especializada e IA genérica) receberam exatamente a mesma dúvida, com o tópico, a linguagem, o código e a mensagem de erro. Os grupos G1 e G2 têm a mesma dúvida com perfis diferentes. Os mesmos dados estão em `cenarios.json` e `perfis.json`.

## Perfis sintéticos

| Perfil | Necessidades | Respostas | Pistas | Estratégias | Nível | Observações |
|---|---|---|---|---|---|---|
| P1 — Atenção sustentada | atenção sustentada, sobrecarga em tarefas longas | curtas | uma por vez | passo a passo | iniciante | Perde o foco em explicações longas; prefere uma tarefa por vez. |
| P2 — Instruções objetivas | instruções objetivas | curtas | uma por vez | exemplos antes da teoria | básico | Quer saber exatamente o que fazer; entende melhor com exemplos. |
| P3 — Organização | organização, previsibilidade | médias | uma por vez | passo a passo, perguntas orientadoras | iniciante | Tem dificuldade para planejar as etapas de um exercício. |
| P4 — Sobrecarga com muita informação | sobrecarga em tarefas longas, atenção sustentada | curtas | uma por vez | analogias | nunca programou | Fica sobrecarregado(a) com muitas informações ao mesmo tempo. |
| P5 — Previsibilidade e respostas detalhadas | previsibilidade, instruções objetivas | detalhadas | todas juntas | exemplos antes da teoria, perguntas orientadoras | intermediário | Gosta de explicações completas, sempre no mesmo formato. |

## Cenários

### Cenário 1: Variável impressa como texto

- **Perfil:** P4 — Sobrecarga com muita informação
- **Tópico:** Variáveis
- **Linguagem:** Python

**Dúvida:** Por que meu programa mostra a palavra idade em vez da idade que eu digitei?

**Código:**

```python
idade = input("Qual a sua idade? ")
print("Você tem idade anos")
```

### Cenário 2: Concatenação de texto e número

- **Perfil:** P2 — Instruções objetivas
- **Tópico:** Tipos de dados e conversão
- **Linguagem:** Python

**Dúvida:** Apareceu um erro quando tentei somar 1 na idade. O que significa?

**Código:**

```python
idade = int(input("Idade: "))
print("Ano que vem você terá " + idade + 1 + " anos")
```

**Mensagem de erro:**

```text
Traceback (most recent call last):
  File "main.py", line 2, in <module>
    print("Ano que vem você terá " + idade + 1 + " anos")
TypeError: can only concatenate str (not "int") to str
```

### Cenário 3: Condição que é sempre verdadeira

- **Perfil:** P1 — Atenção sustentada
- **Tópico:** Estruturas condicionais
- **Linguagem:** C

**Dúvida:** Meu if sempre diz que o aluno foi aprovado, mesmo com nota baixa. Por quê?

**Código:**

```c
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

### Cenário 4: Ordem dos else if

- **Perfil:** P3 — Organização
- **Tópico:** Estruturas condicionais
- **Linguagem:** JavaScript

**Dúvida:** Meu programa sempre mostra "Regular", mesmo quando a nota é 10. O que estou fazendo errado?

**Código:**

```javascript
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

### Cenário 5: Laço que para antes (perfil P1)

- **Perfil:** P1 — Atenção sustentada
- **Tópico:** Estruturas de repetição
- **Linguagem:** Python
- **Grupo:** G1

**Dúvida:** Não entendi por que meu for não está repetindo corretamente. Eu queria mostrar de 1 até 10.

**Código:**

```python
for i in range(1, 10):
    print(i)
```

### Cenário 6: Laço que para antes (perfil P5)

- **Perfil:** P5 — Previsibilidade e respostas detalhadas
- **Tópico:** Estruturas de repetição
- **Linguagem:** Python
- **Grupo:** G1

**Dúvida:** Não entendi por que meu for não está repetindo corretamente. Eu queria mostrar de 1 até 10.

**Código:**

```python
for i in range(1, 10):
    print(i)
```

### Cenário 7: Laço infinito

- **Perfil:** P4 — Sobrecarga com muita informação
- **Tópico:** Estruturas de repetição
- **Linguagem:** C

**Dúvida:** Meu programa não para nunca e fica imprimindo 0 sem parar. Como resolvo?

**Código:**

```c
#include <stdio.h>

int main() {
    int i = 0;
    while (i < 10) {
        printf("%d\n", i);
    }
    return 0;
}
```

### Cenário 8: Função que não retorna valor (perfil P2)

- **Perfil:** P2 — Instruções objetivas
- **Tópico:** Funções
- **Linguagem:** Python
- **Grupo:** G2

**Dúvida:** Minha função soma funciona, mas quando uso o resultado dá erro. Por quê?

**Código:**

```python
def soma(a, b):
    print(a + b)

total = soma(2, 3) * 2
print(total)
```

**Mensagem de erro:**

```text
5
Traceback (most recent call last):
  File "main.py", line 4, in <module>
    total = soma(2, 3) * 2
TypeError: unsupported operand type(s) for *: 'NoneType' and 'int'
```

### Cenário 9: Função que não retorna valor (perfil P3)

- **Perfil:** P3 — Organização
- **Tópico:** Funções
- **Linguagem:** Python
- **Grupo:** G2

**Dúvida:** Minha função soma funciona, mas quando uso o resultado dá erro. Por quê?

**Código:**

```python
def soma(a, b):
    print(a + b)

total = soma(2, 3) * 2
print(total)
```

**Mensagem de erro:**

```text
5
Traceback (most recent call last):
  File "main.py", line 4, in <module>
    total = soma(2, 3) * 2
TypeError: unsupported operand type(s) for *: 'NoneType' and 'int'
```

### Cenário 10: Erro de compilação

- **Perfil:** P1 — Atenção sustentada
- **Tópico:** Sintaxe e mensagens de erro
- **Linguagem:** Java

**Dúvida:** O compilador mostra esse erro e eu não sei o que ele quer dizer.

**Código:**

```java
public class Main {
    public static void main(String[] args) {
        String nome = "Ana"
        System.out.println("Olá, " + nome);
    }
}
```

**Mensagem de erro:**

```text
Main.java:3: error: ';' expected
        String nome = "Ana"
                           ^
1 error
```

### Cenário 11: Índice fora do vetor

- **Perfil:** P5 — Previsibilidade e respostas detalhadas
- **Tópico:** Vetores e repetição
- **Linguagem:** Java

**Dúvida:** Meu programa mostra todos os números e depois dá um erro. O que aconteceu?

**Código:**

```java
public class Main {
    public static void main(String[] args) {
        int[] numeros = {4, 8, 15, 16, 23};
        for (int i = 0; i <= numeros.length; i++) {
            System.out.println(numeros[i]);
        }
    }
}
```

**Mensagem de erro:**

```text
4
8
15
16
23
Exception in thread "main" java.lang.ArrayIndexOutOfBoundsException: Index 5 out of bounds for length 5
	at Main.main(Main.java:5)
```

### Cenário 12: Organizar uma atividade

- **Perfil:** P3 — Organização
- **Tópico:** Organização da solução
- **Linguagem:** Python

**Dúvida:** Preciso fazer um programa que lê as notas de 10 alunos, calcula a média da turma e diz quantos alunos ficaram acima da média. Não sei por onde começar.

