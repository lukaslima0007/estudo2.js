# estudo2.js
# 🧮 Calculadora de Partidas Rankeadas

Projeto desenvolvido como parte de um desafio prático da **DIO (Digital Innovation One)**, com o objetivo de aplicar conceitos fundamentais de lógica de programação e JavaScript.

---

## 📌 Descrição do Projeto

A **Calculadora de Partidas Rankeadas** recebe a quantidade de vitórias e derrotas de um jogador e calcula:

* O **saldo de vitórias** (vitórias - derrotas)
* O **nível do herói**, de acordo com a quantidade de vitórias

Ao final, o programa exibe uma mensagem padronizada informando o saldo e o nível alcançado.

---

## 🛠️ Tecnologias Utilizadas

* JavaScript
* Lógica de Programação

---

## 📚 Conceitos Aplicados

* Variáveis
* Operadores matemáticos
* Estruturas de decisão (`if / else if / else`)
* Funções com parâmetros e retorno

---

## 🧠 Regras de Classificação

| Vitórias     | Nível    |
| ------------ | -------- |
| Menor que 10 | Ferro    |
| 11 a 20      | Bronze   |
| 21 a 50      | Prata    |
| 51 a 80      | Ouro     |
| 81 a 90      | Diamante |
| 91 a 100     | Lendário |
| 101 ou mais  | Imortal  |

---

## 💻 Código Principal

```javascript
function calcularRank(vitorias, derrotas) {
    let saldoVitorias = vitorias - derrotas;
    let nivel = "";

    if (vitorias < 10) {
        nivel = "Ferro";
    } else if (vitorias >= 11 && vitorias <= 20) {
        nivel = "Bronze";
    } else if (vitorias >= 21 && vitorias <= 50) {
        nivel = "Prata";
    } else if (vitorias >= 51 && vitorias <= 80) {
        nivel = "Ouro";
    } else if (vitorias >= 81 && vitorias <= 90) {
        nivel = "Diamante";
    } else if (vitorias >= 91 && vitorias <= 100) {
        nivel = "Lendário";
    } else if (vitorias >= 101) {
        nivel = "Imortal";
    }

    return `O Herói tem de saldo de ${saldoVitorias} está no nível de ${nivel}`;
}

console.log(calcularRank(85, 20));
```

---

## ▶️ Exemplo de Saída

```text
O Herói tem de saldo de 65 está no nível de Diamante
```

---

## 🚀 Como Executar o Projeto

1. Clone este repositório:

```bash
git clone https://github.com/seu-usuario/nome-do-repositorio.git
```

2. Abra o arquivo `.js` em um editor de código
3. Execute com Node.js:

```bash
node index.js
```

---

## 🎯 Objetivo do Desafio

Fortalecer a lógica de programação e criar um projeto simples para compor o **portfólio no GitHub**, auxiliando no desenvolvimento profissional e em entrevistas técnicas.

---

## 👨‍💻 Autor

Desenvolvido por **Lucas Lima**
Estudante de TI | Desenvolvedor em formação

---

⭐ Se você gostou do projeto, não esqueça de deixar uma estrela no repositório!
