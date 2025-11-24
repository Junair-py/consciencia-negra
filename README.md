# Consciência Negra no Brasil

Site estático informativo sobre a Consciência Negra no Brasil, desenvolvido com HTML, CSS e JavaScript puro (Vanilla JS).

## Descrição do Projeto

Este projeto é um site educativo com três páginas interligadas que apresentam informações sobre a história, personalidades e desafios relacionados à Consciência Negra no Brasil. O objetivo é promover a educação e valorização da cultura afro-brasileira através de um site acessível, responsivo e visualmente atrativo.

## Páginas do Site

### 1. História da Consciência Negra
- Contextualização histórica sobre Zumbi dos Palmares e o Quilombo dos Palmares
- Informações sobre a Lei 10.639/03 (ensino de História e Cultura Afro-Brasileira)
- Linha do tempo com datas e marcos históricos relevantes

### 2. Personalidades Negras
- Perfis de personalidades negras brasileiras que transformaram o país
- Categorias: Literatura e Artes, Ciência e Medicina, Política e Ativismo, Esportes
- Mini-biografias de figuras como Carolina Maria de Jesus, Pixinguinha, Milton Santos, Lélia Gonzalez, Pelé e Rafaela Silva

### 3. Desafios e Ações
- Explicação sobre racismo estrutural no Brasil com dados estatísticos
- Informações sobre políticas públicas (cotas raciais, programas de equidade)
- Lista de organizações que atuam pela igualdade racial
- Chamadas à ação e materiais educativos recomendados

## Tecnologias Utilizadas

- **HTML5**: Estrutura semântica com landmarks apropriados
- **CSS3**: Estilização modular com variáveis CSS, Grid, Flexbox, animações e transições
- **JavaScript (Vanilla)**: Interatividade sem frameworks
- **Vite**: Build tool para desenvolvimento e produção

## Requisitos Técnicos Implementados

### Estrutura e Semântica
- ✅ 3 páginas HTML interligadas por navegação consistente
- ✅ Uso de elementos semânticos: `<header>`, `<nav>`, `<main>`, `<section>`, `<article>`, `<footer>`
- ✅ Hierarquia de headings apropriada (h1 único por página, h2-h4 hierárquicos)

### Imagens e Multimídia
- ✅ Mínimo de 3 imagens por página com atributos `alt` descritivos
- ✅ Atributo `loading="lazy"` para otimização de performance
- ✅ Imagens do Pexels (licença livre) com créditos no footer

### Interatividade e Efeitos
- ✅ **Hover effects**: Cards, botões, links de navegação com transformações suaves
- ✅ **Transitions**: Transições suaves em cores, transformações e sombras
- ✅ **Animations**: Animações com `@keyframes` (fadeIn, fadeInUp, float)
- ✅ **JavaScript interativo**: Menu mobile responsivo, Intersection Observer para animações de scroll, transições de página

### Responsividade
- ✅ Layout fluido que se adapta a diferentes tamanhos de tela
- ✅ Breakpoints: 480px (mobile), 768px (tablet), 769px+ (desktop)
- ✅ Menu hamburguer funcional em dispositivos móveis
- ✅ Grid responsivo com `auto-fit` e `minmax`

### Acessibilidade
- ✅ Atributos `aria-label` em elementos interativos
- ✅ Contraste adequado de cores (WCAG AA)
- ✅ Foco visível em elementos interativos
- ✅ Suporte a `prefers-reduced-motion` para usuários sensíveis a animações
- ✅ Navegação por teclado funcional

### SEO
- ✅ Tag `<title>` única e descritiva em cada página
- ✅ Meta description relevante
- ✅ Estrutura de headings hierárquica
- ✅ Atributos `alt` descritivos em todas as imagens

### Performance
- ✅ Imagens otimizadas (parâmetros de compressão na URL)
- ✅ Lazy loading em imagens abaixo da dobra
- ✅ CSS minificado em produção
- ✅ JavaScript modular e otimizado

## Estrutura de Arquivos

```
projeto/
├── index.html              # Página 1: História
├── personalidades.html     # Página 2: Personalidades
├── acoes.html             # Página 3: Desafios e Ações
├── style.css              # Estilos globais
├── main.js                # JavaScript principal
├── package.json           # Dependências do projeto
└── README.md              # Este arquivo
```

## Como Executar Localmente

### Pré-requisitos
- Node.js (versão 14 ou superior)
- npm ou yarn

### Instalação

1. Clone o repositório:
```bash
git clone <URL-DO-REPOSITORIO>
cd <NOME-DA-PASTA>
```

2. Instale as dependências:
```bash
npm install
```

3. Execute o servidor de desenvolvimento:
```bash
npm run dev
```

4. Acesse no navegador:
```
http://localhost:5173
```

### Build para Produção

Para criar uma versão otimizada para produção:

```bash
npm run build
```

Os arquivos otimizados serão gerados na pasta `dist/`.

Para visualizar a versão de produção localmente:

```bash
npm run preview
```

## Publicação no GitHub Pages

### Configuração Inicial

1. Crie um repositório no GitHub

2. Configure o Vite para GitHub Pages editando `package.json`:
```json
{
  "homepage": "https://<seu-usuario>.github.io/<nome-do-repositorio>"
}
```

3. Adicione no arquivo `vite.config.js` (criar se não existir):
```javascript
import { defineConfig } from 'vite'

export default defineConfig({
  base: '/<nome-do-repositorio>/'
})
```

### Deploy Manual

1. Faça o build do projeto:
```bash
npm run build
```

2. Navegue até a pasta dist:
```bash
cd dist
```

3. Inicialize um repositório Git:
```bash
git init
git add -A
git commit -m 'Deploy'
```

4. Force push para a branch gh-pages:
```bash
git push -f git@github.com:<usuario>/<repositorio>.git main:gh-pages
```

5. Ative o GitHub Pages nas configurações do repositório:
   - Vá em Settings > Pages
   - Source: Deploy from a branch
   - Branch: gh-pages / (root)
   - Salve

### Deploy Automático (Recomendado)

Instale o pacote `gh-pages`:
```bash
npm install --save-dev gh-pages
```

Adicione o script no `package.json`:
```json
{
  "scripts": {
    "deploy": "npm run build && gh-pages -d dist"
  }
}
```

Execute o deploy:
```bash
npm run deploy
```

O site estará disponível em: `https://<seu-usuario>.github.io/<nome-do-repositorio>`

## Créditos e Licenças

### Imagens
- **Fonte**: [Pexels](https://www.pexels.com)
- **Licença**: Pexels License (uso livre para fins comerciais e não-comerciais)

### Fontes
- **Inter**: Google Fonts / Open Font License

### Dados e Informações
- IBGE (Instituto Brasileiro de Geografia e Estatística)
- IPEA (Instituto de Pesquisa Econômica Aplicada)
- Fontes bibliográficas confiáveis sobre história e cultura afro-brasileira

## Recursos de Aprendizagem

### Livros Recomendados
- "Pequeno Manual Antirracista" - Djamila Ribeiro
- "O Racismo Estrutural" - Silvio Almeida
- "Quarto de Despejo" - Carolina Maria de Jesus

### Documentários
- "AmarElo - É Tudo Pra Ontem" (Netflix)
- "Legítima Defesa" (Netflix)

## Objetivos de Aprendizagem Alcançados

- ✅ Aplicação de estrutura semântica de HTML
- ✅ Estilização modular em CSS com variáveis e metodologia organizada
- ✅ Implementação de efeitos de interação acessíveis (hover, focus, active)
- ✅ Preparação para publicação com GitHub Pages
- ✅ Trabalho com conteúdo informativo e respeitoso sobre Consciência Negra

## Contribuindo

Contribuições são bem-vindas! Se você deseja melhorar este projeto:

1. Faça um fork do repositório
2. Crie uma branch para sua feature (`git checkout -b feature/MinhaFeature`)
3. Commit suas mudanças (`git commit -m 'Adiciona nova feature'`)
4. Push para a branch (`git push origin feature/MinhaFeature`)
5. Abra um Pull Request

## Licença

Este projeto está sob a licença MIT. Veja o arquivo LICENSE para mais detalhes.

## Contato

Para dúvidas, sugestões ou feedback sobre o projeto, entre em contato através das issues do GitHub.

---

**Desenvolvido com dedicação para promover educação sobre Consciência Negra no Brasil** 🇧🇷
