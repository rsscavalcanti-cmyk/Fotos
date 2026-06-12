# Álbum de Família - Projeto Web Interativo

## Visão Geral

Este projeto consiste em um site de álbum de família moderno e interativo, desenvolvido com o objetivo de criar uma experiência visualmente rica e emocionalmente envolvente para preservar e compartilhar memórias preciosas. A aplicação foi construída utilizando tecnologias de ponta, como **React**, **Tailwind CSS** e **Framer Motion**, garantindo uma interface fluida, responsiva e altamente performática.

O design foi cuidadosamente planejado com base em pesquisas de tendências contemporâneas, resultando em um layout limpo, elegante e focado na experiência do usuário. A paleta de cores suaves, a tipografia moderna e as animações sutis contribuem para uma navegação agradável e intuitiva.

## Estrutura e Funcionalidades

A aplicação está organizada em seções distintas, cada uma com um propósito específico para contar a história da família de forma coesa e cativante.

| Seção             | Descrição                                                                                                                                                              |
| ----------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Header**        | Um cabeçalho fixo e translúcido que proporciona uma navegação clara e acessível entre as diferentes seções do site, mantendo a identidade visual da família em destaque.   |
| **Hero Section**  | Uma impactante seção de boas-vindas com um slideshow de fotos em tela cheia, apresentando os momentos mais marcantes da família com títulos e descrições dinâmicas.      |
| **Galeria**       | Uma galeria de fotos organizada em um grid responsivo, onde cada imagem pode ser ampliada em um modal para uma visualização detalhada, com informações sobre o evento e a data. |
| **Sobre a Família** | Uma seção dedicada a apresentar os membros da família, com cards individuais que destacam o nome, o papel e a idade de cada um, fortalecendo a conexão emocional.     |
| **Footer**        | Um rodapé informativo que resume o conteúdo do álbum, reforça a identidade da família e inclui detalhes sobre o projeto, como o número total de fotos.                |

## Tecnologias Utilizadas

Para o desenvolvimento deste projeto, foram selecionadas as seguintes tecnologias, visando a criação de uma aplicação moderna, escalável e de alta qualidade:

- **React**: Uma biblioteca JavaScript para a construção de interfaces de usuário reativas e componentizadas.
- **Vite**: Um ambiente de desenvolvimento rápido e otimizado para projetos web modernos.
- **Tailwind CSS**: Um framework CSS "utility-first" que permite a criação de designs personalizados de forma ágil e consistente.
- **Framer Motion**: Uma biblioteca de animação para React que possibilita a criação de transições e microinterações fluidas e expressivas.
- **Lucide React**: Uma coleção de ícones SVG leves e personalizáveis que contribuem para a clareza e a estética da interface.
- **shadcn/ui**: Uma coleção de componentes de UI reutilizáveis e acessíveis, construídos sobre o Tailwind CSS.

## Prancha de Comunicação (CAA)

O repositório também inclui `comunicacao.html`, uma **prancha de Comunicação Aumentativa e Alternativa (CAA)** pensada para crianças autistas, no estilo PECS:

- Cartões grandes com pictogramas, organizados por categorias com cores fixas (convenção de Fitzgerald): começar a frase (amarelo), necessidades (laranja), sentimentos (azul), brincar/ações (verde) e social (rosa).
- Ao tocar um cartão, a palavra é **falada em voz alta** (síntese de voz do navegador) e adicionada à **faixa de frase** no topo — a criança monta frases como "Eu quero" + "comer" e toca ▶ para ouvir a frase inteira.
- Alternador de idioma **Português ⇄ Inglês**, tom de confirmação suave (com botão de mudo) e design sensorialmente calmo, sem animações bruscas.
- Arquivo único, sem dependências externas: basta abrir `comunicacao.html` em qualquer navegador moderno (ou acessar `/comunicacao.html` no site publicado).

> Nota: a ferramenta é um apoio à comunicação e não substitui acompanhamento profissional (fonoaudiologia/terapia).

## Instruções para o Usuário

O código-fonte completo deste projeto está disponível para download. Para visualizar ou fazer futuras modificações, siga os passos abaixo:

1.  **Download**: Baixe o arquivo `.zip` que acompanha esta entrega e descompacte-o em seu computador.
2.  **Instalação**: Abra um terminal na pasta do projeto e execute o comando `pnpm install` para instalar todas as dependências.
3.  **Desenvolvimento**: Para iniciar o servidor de desenvolvimento local, execute `pnpm run dev`. A aplicação estará disponível em `http://localhost:5173/`.
4.  **Build**: Para gerar a versão de produção do site, utilize o comando `pnpm run build`. Os arquivos otimizados serão criados na pasta `dist/`.

Este projeto foi desenvolvido com dedicação e atenção aos detalhes, e espero que ele sirva como uma bela e duradoura homenagem às memórias de sua família.

