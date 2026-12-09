# Mercado Preso

Protótipo de e-commerce fictício desenvolvido com **HTML5** e **CSS3** puro (sem frameworks ou bibliotecas externas). O projeto simula uma loja online com página inicial de produtos e página de detalhes de produto, com layout responsivo para computador e celular.

🔗 **Demo online:** https://maicon-quevedo.github.io/mercado-preso-ecommerce/

## 📸 Telas

### Página inicial
![Página inicial no computador](docs/home-desktop.png)

### Página de produto
![Página de produto no computador](docs/produto-desktop.png)

### Versão para celular
| Home | Produto |
|---|---|
| ![Home no celular](docs/home-mobile.png) | ![Produto no celular](docs/produto-mobile.png) |

## 📋 Sobre o projeto

O **Mercado Preso** conta atualmente com duas páginas:

### 🏠 Home (`index.html`)
- Header com logo clicável (leva para a home), título e barra de pesquisa centralizada
- Banner de destaque/ofertas
- Grade de produtos com imagem, nome e preço (o card do Produto 1 leva à página de detalhes)
- Footer com formulário de contato, links de ajuda/políticas e seção "Sobre nós"

### 📦 Página de Produto (`produto1.html`)
- Botão de voltar para a home
- Imagem do produto
- Título, avaliação (com âncora para a seção de opiniões), preço e descrição
- Especificações do produto (material, tamanho e cor)
- Seletor de quantidade, com informação de estoque disponível
- Botões de ação: "Comprar agora" e "Adicionar ao carrinho"
- Selo de frete grátis com prazo estimado de entrega
- Informações do vendedor
- Seção de avaliações de clientes

## 🛠️ Tecnologias utilizadas

- **HTML5**: estrutura da página com `header`, `main` e `footer`
- **CSS3**: estilização customizada, com uso extensivo de Flexbox e *media queries* para telas pequenas

> As imagens de banner e produtos são *placeholders* do serviço [placehold.co](https://placehold.co), então é preciso estar conectado à internet para vê-las.

## 📁 Estrutura de arquivos

```
├── index.html      # Página inicial (home) com lista de produtos
├── produto1.html   # Página de detalhes do produto
├── style.css       # Estilos do site
├── imagens/        # Logo do projeto
├── docs/           # Prints usados neste README
├── LICENSE         # Licença MIT
└── README.md       # Este arquivo
```

## 🎨 Destaques do layout

- **Header** com logo e título agrupados em um único link (`.nome-logo`) e barra de pesquisa centralizada via `position: absolute` + `transform: translateX(-50%)` no computador. No celular, ela passa para uma linha própria
- **Banner de ofertas** ocupando a largura total da página, mantendo a proporção da imagem
- **Lista de produtos** em cards com `display: flex` e `flex-wrap`, que se reorganizam conforme a largura da tela
- **Layout de produto** em Flexbox, separando imagem, informações e área de compra, que quebram em linhas no celular
- **Footer** em 3 colunas (contato, ajuda/políticas, sobre nós) que se empilham em telas menores
- Formulário de contato com campos de nome, e-mail e mensagem

## 🚀 Como rodar o projeto

Não é necessária nenhuma instalação. Basta:

1. Baixar ou clonar o projeto, mantendo a estrutura de pastas (a pasta `imagens/` precisa ficar junto dos arquivos HTML e do `style.css`)
2. Abrir o arquivo `index.html` diretamente no navegador

## 🔭 Próximos passos

- [ ] Criar as páginas dos produtos 2, 3 e 4
- [ ] Adicionar JavaScript: busca de produtos e carrinho de compras
- [ ] Tornar o formulário de contato funcional
- [ ] Trocar os *placeholders* por imagens reais dos produtos

## 📄 Licença

Distribuído sob a licença MIT. Veja o arquivo [LICENSE](LICENSE) para mais detalhes.

## 👤 Autor

**Maicon Quevedo** · [GitHub](https://github.com/Maicon-Quevedo)