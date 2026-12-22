<p align="center">
  <img src="public/logo.png" alt="Logo UnoVitta Clínicas" width="150">
</p>

<h1 align="center">UnoVitta Clínicas</h1>

<p align="center">
  <strong>Versão anterior do site da clínica odontológica UnoVitta.</strong><br>
  Tratamentos, blog e agendamento pelo WhatsApp.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/React-19-61DAFB?style=for-the-badge&logo=react&logoColor=black" alt="React 19">
  <img src="https://img.shields.io/badge/TypeScript-5-3178C6?style=for-the-badge&logo=typescript&logoColor=white" alt="TypeScript 5">
  <img src="https://img.shields.io/badge/Vite-6-646CFF?style=for-the-badge&logo=vite&logoColor=white" alt="Vite 6">
  <img src="https://img.shields.io/badge/styled--components-6-DB7093?style=for-the-badge&logo=styledcomponents&logoColor=white" alt="styled-components 6">
</p>

<p align="center">
  <a href="#-prévia">Prévia</a> •
  <a href="#-funcionalidades">Funcionalidades</a> •
  <a href="#-páginas">Páginas</a> •
  <a href="#-tecnologias">Tecnologias</a> •
  <a href="#-como-usar">Como usar</a> •
  <a href="#-estrutura">Estrutura</a> •
  <a href="#%E2%80%8D-autor">Autor</a>
</p>

---

## 📸 Prévia

![Página inicial do site](docs/previa.png)

---

## ✨ Funcionalidades

| Recurso | O que faz |
|---|---|
| 🦷 **Tratamentos** | Seis áreas, da prevenção à odontopediatria |
| 📝 **Blog** | Lista de artigos e página própria para cada um |
| 💬 **WhatsApp** | Botão flutuante e chamadas com a mensagem já escrita |
| 🗺️ **Contato** | Mapa com a localização da clínica |
| 🔎 **SEO** | Metadados e Open Graph |
| 📊 **Conversões** | Eventos do Google Ads nos cliques de contato |

---

## 🧭 Páginas

| Rota | Conteúdo |
|---|---|
| `/` | Página inicial |
| `/sobre` | Sobre a clínica |
| `/servicos` | Tratamentos |
| `/blog` | Lista de artigos |
| `/blog/:slug` | Artigo completo |
| `/contato` | Contato e mapa |

---

## 🛠 Tecnologias

- **Interface:** React 19, TypeScript, styled-components e React Icons
- **Navegação:** React Router 7
- **Build:** Vite 6

---

## 🚀 Como usar

Você precisa do [Node.js](https://nodejs.org) 20 ou superior.

```bash
git clone https://github.com/Salasfernando/unovitta-antes.git
cd unovitta-antes
npm install
npm run dev
```

Abra **http://localhost:5173** no navegador.

| Comando | Para que serve |
|---|---|
| `npm run dev` | Inicia o ambiente de desenvolvimento |
| `npm run build` | Gera o site na pasta `dist` |
| `npm run preview` | Abre o site gerado para conferência |
| `npm run lint` | Verifica o código com o ESLint |

---

## 📁 Estrutura

```text
unovitta-antes/
├── index.html          # Metadados e Google Ads
├── public/             # Logo e regra de rotas
├── docs/               # Imagem deste README
└── src/
    ├── App.tsx         # Rotas
    ├── components/     # Cabeçalho, rodapé e seções
    ├── pages/          # Páginas
    ├── styles/         # Estilos globais
    └── utils/          # Abertura do WhatsApp
```

---

## 👨‍💻 Autor

**Fernando Salas Ferreira**
*Desenvolvedor Full-Stack e fundador da Salas Tech*

- 🌐 Site: [salastech.com.br](https://www.salastech.com.br)
- 💼 LinkedIn: [salas-fernando](https://www.linkedin.com/in/salas-fernando/)
- 🐙 GitHub: [@Salasfernando](https://github.com/Salasfernando)

---

O nome, a logo e os textos pertencem à UnoVitta Clínicas.

---

<p align="center">Desenvolvido com 💻 e ☕ por <strong>Salas Tech</strong>.</p>
