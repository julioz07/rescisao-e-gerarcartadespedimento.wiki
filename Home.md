# 📄 Cálculo de Rescisão e Geração de Carta de Despedimento

## 🧭 Visão Geral

Este projeto é uma **aplicação em React** que permite:
- Calcular os valores estimados de uma **rescisão voluntária** de contrato de trabalho.
- Calcular **valores devidos em caso de despedimento** (avisos prévios, compensações, etc.).
- Gerar automaticamente uma **carta de rescisão** pronta a imprimir ou copiar.

A ferramenta destina-se a ser utilizada por trabalhadores por conta de outrem em Portugal que pretendam simular uma saída voluntária ou saber os seus direitos em caso de cessação contratual.

---

## 🛠️ Tecnologias Utilizadas

- **React** (Vite)
- **JavaScript / JSX**
- **CSS**
- [React Hook Form](https://react-hook-form.com/) para gestão de formulários
- [date-fns](https://date-fns.org/) para manipulação de datas
- [html2pdf.js](https://github.com/eKoopmans/html2pdf) para exportação do documento final

---

## 📦 Estrutura do Projeto

rescisao-e-gerarcartadespedimento/
├── public/
│ └── index.html
├── src/
│ ├── components/
│ │ ├── CartaRescisao.jsx
│ │ ├── ResultadoDespedimento.jsx
│ │ ├── ResultadoRescisao.jsx
│ │ └── Formulario.jsx
│ ├── utils/
│ │ ├── calculos.js
│ │ └── helpers.js
│ ├── App.jsx
│ ├── main.jsx
│ └── styles.css
├── package.json
├── vite.config.js
└── README.md


---

## ✅ Funcionalidades

### 🧮 1. Cálculo de Rescisão Voluntária
- Introdução de dados como datas de admissão e saída, salário base e subsídios.
- Cálculo de proporcionais (subsídio de férias e de Natal).
- Informação sobre compensações ou ausência das mesmas.

### 🔐 2. Simulação de Despedimento
- Cálculo automático do aviso prévio com base na antiguidade.
- Estimativa de compensações legais.
- Informação clara e acessível ao utilizador.

### 📝 3. Geração de Carta de Rescisão
- Preenchimento automático com os dados fornecidos.
- Download em formato PDF.
- Redação simples e adaptável ao caso específico.

---

## 🚀 Como Utilizar

### Requisitos:
- Node.js 18+
- npm ou yarn

### Instalação local:

```bash
git clone https://github.com/julioz07/rescisao-e-gerarcartadespedimento.git
cd rescisao-e-gerarcartadespedimento
npm install
npm run dev

Abrir no browser: http://localhost:5173

🧪 Testes

    Este projeto não possui testes automatizados.

Sugestões para futura implementação:

    Utilizar Vitest ou Jest para testes unitários dos cálculos.

    Testes de interface e exportação com Playwright ou Cypress.

🧠 Considerações Técnicas

    Os cálculos seguem as regras do Código do Trabalho português (2024).

    A carta gerada é um modelo genérico, que pode requerer adaptação.

    Este projeto não substitui aconselhamento jurídico.

💡 Melhorias Futuras

    Interface totalmente responsiva (mobile).

    Traduções: 🇬🇧 Inglês, 🇫🇷 Francês.

    Exportação também em .docx.

    Simulação de compensações em contratos a termo.

    Integração com API fiscal ou bancária para simulações reais.

🤝 Contribuições

Contribuições são bem-vindas!

    Faça fork do repositório

    Crie uma branch (feature/xyz)

    Faça commit das alterações

    Envie um Pull Request

📄 Licença

Este projeto está licenciado sob a MIT License.
Consulta o ficheiro LICENSE no repositório para mais informações.
📬 Contacto

Criado por Júlio Rodrigues
🔗 [LinkedIn](https://www.linkedin.com/in/julioz07)
🌍 Projeto online: rescisao.julio-cr.pt

