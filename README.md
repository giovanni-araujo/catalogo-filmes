# 🎬 Catálogo de Filmes 2026

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![Status](https://img.shields.io/badge/Status-Em%20Desenvolvimento-brightgreen?style=for-the-badge)

## 👨‍💻 Descrição do Projeto

Este projeto foi desenvolvido como parte da minha jornada prática de aprendizado em desenvolvimento web front-end no curso de **Desenvolvimento de Sistemas**.

Meu objetivo aqui foi ir além de uma página estática simples: busquei construir uma interface estruturada para organizar dados complexos e elementos multimídia de forma limpa, modular e acessível, aplicando na prática os padrões exigidos no mercado.

### 📋 O que o Projeto Faz

A aplicação apresenta uma curadoria dos principais lançamentos cinematográficos de 2026 (*A Odisseia*, *Duna: Parte Três*, *Homem-Aranha: Um Novo Dia* e *Vingadores: Doutor Destino*), reunindo em um só lugar:

- **Cartazes oficiais** e **sinopses completas**.
- **Elenco principal** e informações técnicas organizadas de forma estruturada.
- **Trailers** incorporados para visualização direta na página.
- **Datas de estreia** e **período em cartaz**.
- **Player de áudio nativo** com a narração da sinopse de cada produção.

---

## 🛠️ Tecnologias Utilizadas e Tomada de Decisão

- **HTML5:** Responsável pela estruturação semântica da página, organização do conteúdo em listas e tabelas e incorporação nativa de mídias (`<img>` para os cartazes e `<audio>` para as sinopses narradas).
- **CSS3:** Utilizado para a estilização completa da interface com arquitetura modularizada (separando reset de estilos, sistema de design e layout principal).
- **Git & GitHub:** Utilizados para versionamento de código e hospedagem do repositório.

### Por que optei por HTML5 e CSS3 puros?
Decidi construir este projeto **sem depender de frameworks ou bibliotecas externas**. Acredito que dominar os fundamentos nativos da web é essencial antes de abstrair código com ferramentas avançadas. Essa escolha técnica garante:
1. **Domínio total da base:** Compreensão real de como o navegador renderiza tabelas, mídias e estilos.
2. **Performance e leveza:** Carregamento instantâneo, sem arquivos de terceiros desnecessários.
3. **Código limpo e manutenível:** Controle direto sobre a semântica e a arquitetura dos estilos.

---

## ♿ Boas Práticas: HTML Semântico e Acessibilidade (`aria-label`)

Durante o desenvolvimento, priorizei a qualidade estrutural do código pensando tanto em motores de busca (SEO) quanto na experiência de usuários que dependem de tecnologias assistivas:

- **HTML Semântico:** Evitei o uso excessivo de `<div>` genéricas, empregando tags com significado real para o navegador — como cabeçalhos, seções temáticas, listas (`<ul>`, `<li>`), reprodutores nativos (`<audio>`) e tabelas estruturadas (`<table>`, `<thead>`, `<tbody>`, `<th>`, `<td>`) usadas exclusivamente para dados tabulares.
- **Acessibilidade com `aria-label`:** Além de preencher os textos alternativos (`alt`) nas imagens dos cartazes, utilizei o atributo **`aria-label`** para dar contexto claro a leitores de tela. Isso permite que usuários com deficiência visual identifiquem facilmente a qual filme pertence cada player de narração em áudio e diferenciem as seções do catálogo.

---

## 📁 Estrutura de Pastas

```text
📦 catalogo-filmes
 ┣ 📂 _DOC
 ┃ ┣ 📜 dados_filmes.txt
 ┃ ┣ 📜 proj_catalogo_filmes.txt
 ┃ ┗ 📜 swap.txt
 ┣ 📂 src
 ┃ ┣ 📂 audio
 ┃ ┃ ┣ 📜 a-odisseia-sinopse-audio.mp3
 ┃ ┃ ┣ 📜 duna-sinopse-audio.mp3
 ┃ ┃ ┣ 📜 homem-aranha-sinopse-audio.mp3
 ┃ ┃ ┗ 📜 vingadores-sinopse-audio.mp3
 ┃ ┣ 📂 css
 ┃ ┃ ┣ 📜 design-system.css
 ┃ ┃ ┣ 📜 main.css
 ┃ ┃ ┗ 📜 reset.css
 ┃ ┗ 📂 img
 ┃   ┗ 📂 cartaz
 ┃     ┣ 📜 a-odisseia.png
 ┃     ┣ 📜 duna-parte-três.png
 ┃     ┣ 📜 homem-aranha-um-novo-dia.png
 ┃     ┗ 📜 vingadores-doutor-destino.png
 ┣ 📜 index.html
 ┣ 📜 package.json
 ┗ 📜 README.md
```

---

## 🚀 Como Baixar e Executar o Projeto Localmente

Siga os passos abaixo para obter o código e rodá-lo na sua máquina:

1. **Clone o repositório (ou baixe o arquivo `.zip` pelo GitHub):**
   ```bash
   git clone https://github.com/seu-usuario/catalogo-filmes.git
   ```

2. **Acesse a pasta do projeto:**
   ```bash
   cd catalogo-filmes
   ```

3. **Execute no navegador:**
   - **Opção 1:** Dê um duplo clique no arquivo `index.html` para abri-lo diretamente no seu navegador padrão.
   - **Opção 2 (Recomendada):** Abra a pasta no **VS Code**, clique com o botão direito em `index.html` e selecione **"Open with Live Server"**.

---

## 📬 Contato

Estou em busca de oportunidades para aplicar e expandir meus conhecimentos em desenvolvimento web. Vamos conversar!

- **LinkedIn:** [Giovanni Ryan de Araújo](https://linkedin.com)
- **GitHub:** [@giovanni-araujo](https://github.com)
- **E-mail:** giovanni.araujo@edu.senai.br