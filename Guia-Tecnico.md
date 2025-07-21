# ⚙️ Guia Técnico

Este guia destina-se a programadores que pretendem compreender ou contribuir para o desenvolvimento do projeto **Rescisão e Geração de Carta de Despedimento**.

---

## 📁 Estrutura da Aplicação

- `src/components/`
  - Componentes principais da interface.
  - Cada componente representa uma parte do fluxo: formulário, resultados e carta.

- `src/utils/`
  - Contém lógica de cálculo (`calculos.js`) e funções auxiliares (`helpers.js`).

---

## 🔧 Principais Ficheiros

| Ficheiro                   | Função                                                                 |
|---------------------------|------------------------------------------------------------------------|
| `Formulario.jsx`          | Componente principal de input. Usa `React Hook Form`.                  |
| `ResultadoRescisao.jsx`   | Mostra os resultados para rescisão voluntária.                         |
| `ResultadoDespedimento.jsx` | Mostra os resultados de despedimento com compensações.              |
| `CartaRescisao.jsx`       | Gera o conteúdo da carta e exporta para PDF com `html2pdf.js`.         |
| `calculos.js`             | Lógica dos cálculos legais.                                            |

---

## 🧠 Lógica de Funcionamento

1. O utilizador preenche o formulário.
2. Os dados são validados e enviados para as funções de cálculo.
3. Os resultados são apresentados em tempo real.
4. A carta pode ser gerada com base nos dados inseridos.

---

## 🖨️ Exportação para PDF

A exportação utiliza `html2pdf.js`, que converte o DOM do componente `CartaRescisao` em ficheiro `.pdf`.

---

## 🧪 Sugestão de Testes

- Unitários para funções de cálculo (ex: `calcularDiasAviso`, `calcularCompensacao`).
- E2E com Cypress para testar o fluxo completo.

---

## 📦 Deployment

O projeto pode ser facilmente hospedado com Vercel, Netlify ou GitHub Pages:

```markdown
```bash
npm run build


# Os ficheiros finais estarão em dist/.


---

### 🧮 `ExplicacaoCalculos.md`


# 📊 Explicação dos Cálculos

A aplicação executa simulações com base no **Código do Trabalho de Portugal**, em vigor à data do desenvolvimento (2024).

---

## 🧮 Rescisão Voluntária

Não dá direito a:
- Compensações legais
- Subsídio de desemprego

Dá direito a:
- Dias trabalhados no mês
- Proporcionais de subsídio de férias e Natal
- Férias vencidas não gozadas (em algumas situações)

---

## 📅 Aviso Prévio

> Depende da antiguidade do trabalhador

| Antiguidade             | Dias de aviso prévio |
|-------------------------|----------------------|
| < 6 meses               | 15 dias              |
| 6 meses a 2 anos        | 30 dias              |
| ≥ 2 anos                | 60 dias              |

Se não for cumprido o aviso, o trabalhador poderá ter de **indenizar** a entidade empregadora.

---

## 💰 Compensações em caso de despedimento

No caso de **despedimento por iniciativa do empregador**, pode haver:
- Aviso prévio (remunerado ou substituído por compensação)
- Indemnização (20 dias por ano de trabalho, com limites)

---

## 📄 Cálculo de Proporcionais

Base:
- Salário Mensal
- Subsídio de Férias
- Subsídio de Natal

Proporcionais = `(meses trabalhados / 12) * valor anual do subsídio`

Fórmulas implementadas em `calculos.js`.

---

## ❗ Isenção de Responsabilidade

A aplicação **não substitui um contabilista ou advogado**. Os valores simulados são indicativos.
