# Respostas das Questões Dissertativas - Jitterbit

## Lógica e Algoritmos

### 8. Função somaImpares(n)
```javascript
function somaImpares(n) {
  let soma = 0;
  for (let i = 1; i <= n; i++) {
    if (i % 2 !== 0) {
      soma += i;
    }
  }
  return soma;
}


### 9. Função inverterPalavra(str)

function inverterPalavra(str) {
  return str.split('').reverse().join('');
}

10. Resultados dividirNumeros
a) 10

b) "Erro: Divisão por zero não é permitida."

c) 7

Conceitos Teóricos
11. Percorrer e mapear um array JSON
map(): Cria um novo array transformando cada elemento.

forEach(): Executa uma ação para cada elemento sem retornar nada.

for...of: Itera sobre os valores de forma legível, permitindo o uso de break.

12. Variáveis em JavaScript
Variáveis são espaços de memória para armazenar dados.

let: Escopo de bloco, permite reatribuição.

const: Escopo de bloco, valor fixo após atribuição.

13. Estruturas Condicionais
Sim, usamos else if para múltiplas condições.

&& (E): Todas as condições devem ser verdadeiras.

|| (OU): Pelo menos uma deve ser verdadeira.

14. Bloco try...catch
try {
  // código que pode falhar
} catch (error) {
  console.error(error.message);
}
15. Lançar exceções com throw
O throw interrompe a execução e envia um erro personalizado para o catch.
throw new Error("Mensagem de erro");

