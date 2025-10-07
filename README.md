# Desafio de Certificação - Pontuação dos Atletas

Este projeto consiste em um script JavaScript que calcula a média válida das notas de atletas, seguindo regras específicas de eliminação da maior e menor nota.

## Descrição
O arquivo `certification-challenge-one.js` contém um array de atletas, cada um com seu nome e uma lista de notas. O script realiza o seguinte:

1. Para cada atleta, identifica a maior e a menor nota.
2. Remove a maior e a menor nota da lista.
3. Calcula a média das notas restantes.
4. Exibe o nome do atleta, as notas obtidas (em ordem específica) e a média válida.

## Como executar
1. Certifique-se de ter o Node.js instalado.
2. No terminal, navegue até a pasta do projeto.
3. Execute o comando:
   ```zsh
   node certification-challenge-one.js
   ```

## Exemplo de saída
```
Atleta: Cesar Abascal, 
Notas Obtidas: 10,7.88,9.34,8.42, Média Válida: 9.25
Atleta: Fernando Puntel, 
Notas Obtidas: 10,7,8,9.33, Média Válida: 9.11
Atleta: Daiane Jelinsky, 
Notas Obtidas: 10,7,8,9.5, Média Válida: 9.00
Atleta: Bruno Castro, 
Notas Obtidas: 10,9,9.5,10, Média Válida: 9.83
```

## Requisitos
- Node.js

## Autor
Ícaro Almeida. Desenvolvido para o desafio de certificação.
