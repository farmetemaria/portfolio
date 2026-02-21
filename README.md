# Portfólio - Maria de Nazaré Pinheiro Teles

Landing page de portfólio pessoal desenvolvida como atividade prática do curso **Introdução à Programação Front-End e Back-End (IP 20h A)**, com o objetivo de apresentar de forma organizada a formação, as habilidades e os projetos da estudante.

## Autora

**Maria de Nazaré Pinheiro Teles**  
Desenvolvedora de Software Júnior  
Florianópolis, SC

## Como executar o projeto

Não é necessário instalar pacotes ou dependências. Basta abrir o arquivo `index.html` no navegador (Chrome, Firefox, Edge, etc.) ou usar uma extensão de **Live Server** no editor (por exemplo, no VS Code) para visualizar a página com atualização automática.

- **Opção 1:** Duplo clique em `index.html` ou arraste o arquivo para a janela do navegador.  
- **Opção 2:** No VS Code, instale a extensão "Live Server", clique com o botão direito em `index.html` e escolha "Open with Live Server".

## Tecnologias utilizadas

- **HTML5** – estrutura semântica da página (header, main, sections, footer).  
- **CSS3** – estilização, layout responsivo (mobile first), tema dark mode e variáveis CSS.  
- **JavaScript** – menu mobile (abrir/fechar), smooth scroll nos links âncora e interação sem uso de bibliotecas externas.

A fonte **Roboto** é carregada via Google Fonts (CDN). Os ícones dos projetos estão em SVG na pasta `assets/icons/` e são utilizados offline.

## Estrutura do projeto

```
portfolio/
├── index.html          # Página principal
├── styles.css           # Estilos (mobile first, dark mode)
├── script.js            # Menu mobile e smooth scroll
├── README.md            # Este arquivo de documentação
└── assets/
    ├── foto.jpg         # Sua foto (adicione aqui; pode ser .jpg ou .png)
    └── icons/           # Ícones SVG dos projetos (offline)
        ├── calculadora.svg
        ├── lista.svg
        ├── imposto.svg
        ├── alunos.svg
        ├── carro.svg
        ├── notas.svg
        └── portfolio.svg
```

**Importante:** Coloque sua foto na pasta `assets/` com o nome `foto.jpg` ou `foto.png`. O HTML já está configurado para exibir essa imagem na seção inicial. Se o arquivo não existir, será exibido um placeholder com a letra "M".

## Seções da página

1. **Início (Hero)** – Nome, cargo, localização, foto e botões de contato (telefone e e-mail).  
2. **Sobre** – Descrição pessoal, formação e objetivos na área de tecnologia.  
3. **Habilidades** – Badges de tecnologias (HTML, CSS, JavaScript, Node.js, Express, MySQL, Arquitetura MVC) e habilidades comportamentais.  
4. **Projetos** – Sete projetos listados em cards, com ícone, nome, descrição, tipo (Frontend/Backend), tecnologias e link.  
5. **Contato** – Telefone e e-mail repetidos para fácil acesso.  
6. **Rodapé** – Nome, cidade e links de contato.

## Projetos listados

| Projeto                        | Tipo     | Descrição resumida                                      |
|--------------------------------|----------|---------------------------------------------------------|
| Calculadora Básica             | Frontend | Operações básicas com interface responsiva.            |
| Lista de Compras               | Frontend | Gerenciar itens, adicionar, remover e marcar concluídos.|
| Calculadora de Impostos        | Backend  | Cálculo de impostos com Node.js e Express.             |
| Busca de Alunos da Turma       | Frontend | Buscar e filtrar alunos da turma.                      |
| Busca de Carros                | Frontend | Busca e listagem de veículos com filtros.             |
| Verificador de Notas de Alunos | Frontend | Verificar notas e situação (aprovado/reprovado).       |
| Portfólio Básico               | Frontend | Primeira versão do portfólio.                          |

Os links "Ver projeto" estão como `#` (placeholder). Quando houver página ou repositório online de cada projeto, basta alterar o atributo `href` no `index.html` para a URL correspondente.

## Critérios da atividade atendidos

- **Documentação:** README em Markdown com mais de 800 caracteres.  
- **Linguagens:** Uso de HTML, CSS e JavaScript no projeto.  
- **Codificação:** Projeto funcional, sem erros críticos, executável apenas abrindo o `index.html`.  
- **Conteúdo mínimo:** Nome da estudante, descrição pessoal, habilidades técnicas e comportamentais, lista de projetos com nome, descrição, link (placeholder) e tecnologias.

## Contato

- **Telefone:** (48) 99208-7974  
- **E-mail:** farmetemaria@gmail.com
