<h1 align="center">
  <img src="public/assets/logo.svg" alt="Ecoleta">
</h1>

<p align="center">
  <img src="public/github/ecoleta.gif" alt="Demonstração" width="80%">
</p>

<p align="center"><img src="https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white" alt="HTML5"> <img src="https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white" alt="CSS3"> <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black" alt="JavaScript"> <img src="https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white" alt="Node.js"> <img src="https://img.shields.io/badge/Express-000000?style=for-the-badge&logo=express&logoColor=white" alt="Express"> <img src="https://img.shields.io/badge/SQLite-003B57?style=for-the-badge&logo=sqlite&logoColor=white" alt="SQLite"> <img src="https://img.shields.io/badge/Nunjucks-1C4913?style=for-the-badge&logo=nunjucks&logoColor=white" alt="Nunjucks"></p>

## 🔖 Sobre

O **Ecoleta** é um marketplace de **pontos de coleta de resíduos**: entidades cadastram seus pontos (com endereço e tipos de resíduo aceitos) e qualquer pessoa pode buscar os pontos da sua cidade. Projeto criado na **Next Level Week (Rocketseat)**.

<p>
  <img src="public/github/indexpg.PNG" width="49%" alt="Página inicial">
  <img src="public/github/create-pointpg.PNG" width="49%" alt="Cadastro de ponto">
</p>
<p>
  <img src="public/github/modalpg.PNG" width="49%" alt="Busca">
  <img src="public/github/pontospg.PNG" width="49%" alt="Pontos encontrados">
</p>

## ▶️ Como executar

Precisa do [Node.js](https://nodejs.org/) 20 ou superior.

```bash
git clone https://github.com/Miliotte/ecoleta.git
cd ecoleta
npm install
npm start
```

Acesse `http://localhost:3000` no navegador.

## 🔒 Segurança

A busca por cidade usa consulta parametrizada no SQLite, evitando SQL injection.

---

Feito com :black_heart: por [Ricardo Miliotte](https://www.linkedin.com/in/ricardo-miliotte/)
