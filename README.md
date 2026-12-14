<<<<<<< HEAD
# Conecta IFSP Guarulhos

Site do projeto de extensão **Conecta IFSP Guarulhos: Aproximação Comunitária, Captação e Atendimento de Demandas Extensionistas**, do curso de Engenharia da Computação do IFSP Campus Guarulhos.

O projeto fortalece a relação entre o campus e a comunidade: divulga a instituição, escuta a sociedade, identifica demandas e desenvolve ações extensionistas para atendê-las. O [resumo completo](docs/resumo.md) está em `docs/`.

**Endereço:** https://g01.extencom.gru.br/

## Páginas

| Página | Arquivo | Conteúdo |
|---|---|---|
| Início | `index.html` | Apresentação do projeto, integrantes, resumo das ações e demandante |
| Ações | `acoes.html` | Rota de visitação, vídeo de divulgação e cursos de programação |

O menu no topo é o mesmo nas duas páginas e leva a qualquer seção do site. As duas páginas abrem no modo escuro; o botão de sol/lua no menu troca para o claro, e a escolha fica salva no navegador.

## Integrantes

Grupo 01, ingresso 2025.

- Gabriel Fortunato Rios
- Henrique Matos da Silva Souza
- Leticia Vitoria Pereira Oliveira
- Pedro Enrique Barbosa de Souza
- Enzo Enrico Braga Cavalcante
- Giovana Stefani da Silva
- João Paulo Pacheco

**Demandante:** [IFSP Campus Guarulhos](https://gru.ifsp.edu.br/)

## Tecnologias

HTML, CSS e JavaScript, sem dependências nem etapa de build.

## Executar localmente

```sh
python -m http.server 8000
```

Acesse http://localhost:8000.

## Estrutura

```text
acoes.html       página de ações do grupo
css/acoes.css    estilos da página de ações
css/estilo.css   estilos da página inicial
docs/resumo.md   resumo do projeto
fontes/          fontes Bricolage Grotesque e Figtree
img/             imagens e ícone
js/site.js       animações de entrada da página inicial
js/tema.js       botão de modo claro/escuro
index.html       página inicial
LICENSE          licença do código
robots.txt       regras para buscadores
sitemap.xml      mapa do site
```

## Trocar a foto do grupo

Salve a nova imagem em `img/` (proporção 4:3) e atualize o `<img>` dentro de `.retrato`, em `index.html`:

```html
<figure class="retrato">
  <img src="img/foto-grupo.webp" width="1600" height="1200" loading="lazy" alt="Integrantes do Grupo 01">
</figure>
```

## Licença

O código é distribuído sob a [licença MIT](LICENSE). Textos e imagens não estão incluídos na licença. As fontes seguem a [SIL Open Font License](fontes/OFL.txt).
=======
<div align="center">

# 🌐 Projeto de Extensão — Engenharia de Computação

**IFSP · Câmpus Guarulhos**

Sites do projeto de extensão do nosso grupo: quem somos, quem é o demandante e o que fizemos para atender ao que ele pediu.

![Status](https://img.shields.io/badge/status-em%20desenvolvimento-yellow)
![HTML](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)
![CSS](https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)

</div>

---

## 📌 Sobre o projeto

Este repositório hospeda os sites desenvolvidos para o **projeto de extensão** do curso de **Engenharia de Computação do IFSP Guarulhos**.

Os projetos de extensão ligam a universidade à comunidade. Nosso grupo trabalhou com um **demandante** externo, entendeu as necessidades dele e propôs soluções para resolvê-las. Os sites registram esse trabalho e o apresentam ao público.

## 🗂️ Páginas

| Página | Descrição |
|---|---|
| 🏠 **Início** | Apresenta rapidamente o grupo e o demandante: quem somos, com quem trabalhamos e qual é o objetivo do projeto. |
| 🤝 **O Demandante** | Página completa sobre o demandante: história, área de atuação, contexto e as necessidades que deram origem ao projeto. |
| 🛠️ **Ações Realizadas** | Mostra as ações feitas durante o contrato com o demandante: etapas, entregas e resultados obtidos para atender ao que foi pedido. |

## 📁 Estrutura do repositório

```
.
├── index.html            # Página inicial (grupo + demandante)
├── demandante/
│   └── index.html        # Página completa sobre o demandante
├── acoes/
│   └── index.html        # Ações realizadas durante o contrato
├── assets/
│   ├── css/              # Estilos
│   ├── js/               # Scripts
│   └── img/              # Imagens e logos
└── README.md
```

> A estrutura pode mudar ao longo do desenvolvimento.

## 🌍 Deploy

Os sites ficam publicados em:

🔗 **[g01.extencom.gru.br](https://g01.extencom.gru.br/)**

<!-- Se usar GitHub Pages: Settings → Pages → Branch: main / root -->

## 👥 Equipe

| Integrante | Função |
|---|---|
| João Paulo Pacheco | Função no projeto |
| Gabriel Fortunato Rios | Função no projeto |
| Henrique Matos da Silva Souza | Função no projeto |
| Leticia Vitoria Pereira Oliveira | Função no projeto |
| Enzo Enrico Braga Cavalcante | Função no projeto |
| Giovana Stefani da Silva | Função no projeto |

**Orientadores:** Prof. Robson Ferreira Lopes e Prof.ª Marcia Pereira

## 🏫 Instituição

**Instituto Federal de Educação, Ciência e Tecnologia de São Paulo**
Câmpus Guarulhos · Engenharia de Computação

---

<div align="center">

Feito com 💙 por estudantes do IFSP Guarulhos

</div>
>>>>>>> 858d35ec00927b66669614bbae389e213f1e774f
