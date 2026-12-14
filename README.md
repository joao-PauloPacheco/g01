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
