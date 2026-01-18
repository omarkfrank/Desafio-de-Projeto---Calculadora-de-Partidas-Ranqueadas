# 🏆 Calculadora de Partidas Rankeadas

Este projeto calcula o **saldo de vitórias** de um jogador e determina seu **nível** com base na quantidade de vitórias, seguindo os critérios do desafio da DIO.

---

## 🚀 Tecnologias utilizadas
- Node.js
- JavaScript

---

## 📌 Como funciona?

A função recebe:
- número de **vitórias**
- número de **derrotas**

Depois:
1. Calcula o saldo (`vitórias - derrotas`)
2. Classifica o nível do jogador conforme a tabela:

| Vitórias | Nível |
|---------|--------|
| < 10 | Ferro |
| 11–20 | Bronze |
| 21–50 | Prata |
| 51–80 | Ouro |
| 81–90 | Diamante |
| 91–100 | Lendário |
| >= 101 | Imortal |

---

## 📂 Estrutura do projeto

ranked-calculator/
│── index.js
│── package.json
│── README.md


---

## ▶️ Como executar o projeto

1. Instale o Node.js (se ainda não tiver)
2. Abra o terminal na pasta do projeto
3. Execute:

node index.js


---

## 🧠 Exemplo de saída


O Herói tem de saldo de 65 está no nível de Diamante


---

## ✨ Autor

Projeto desenvolvido por **Mark Frank** como parte de estudos de JavaScript e Node.js.