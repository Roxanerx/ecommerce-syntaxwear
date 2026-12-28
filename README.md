# SyntaxWear

Projeto em desenvolvimento de uma loja virtual de tênis para a SyntaxWear. A versão atual apresenta uma interface inicial responsiva, construída com HTML e CSS. A evolução planejada inclui interatividade em JavaScript e um carrinho de compras.

## Interface implementada

- Cabeçalho com navegação por categorias e links de acesso rápido.
- Banner principal com chamadas para visualizar modelos e comprar.
- Cards para as categorias Casual, Esporte, Moderno e Futurista.
- Grade visual com imagens de produtos e modelos.
- Rodapé com campo de e-mail, links de redes sociais e navegação.
- Ajustes responsivos para navegação, banner, categorias e grade de produtos.

## Próximas etapas

- Adicionar interatividade com JavaScript, incluindo um carrinho de compras.

## Tecnologias

- HTML5
- CSS3
- Fonte Ubuntu, carregada pelo Google Fonts

Os estilos estão organizados em arquivos base e arquivos separados por componente. O projeto não contém JavaScript, dependências de pacote ou etapa de build.

## Executar localmente

Abra `Index.html` em um navegador. Não é necessário instalar dependências nem compilar o projeto. O carregamento da fonte Ubuntu do Google Fonts requer conexão com a internet.

## Estrutura do projeto

```text
.
├── Index.html
├── README.md
├── css/
│   ├── base.css
│   ├── reset.css
│   ├── variables.css
│   └── componentes/
│       ├── footer.css
│       ├── header.css
│       ├── hero.css
│       ├── product-category.css
│       └── product-grid.css
└── images/
    ├── banners/
    ├── favicons/
    ├── logo/
    ├── products/
    └── ícons/
```

## Status atual

O projeto está na etapa de implementação da interface. Os links de navegação usam `#` e o formulário de newsletter ainda não envia dados. O carrinho e o processamento de compras ainda não foram implementados.
