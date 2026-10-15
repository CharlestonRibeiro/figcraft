<h1 align="center">FigCraft</h1>

<p align="center">
  <b>Design de interfaces: uma reimplementação clean-room e de código aberto do Figma, refeita em Rust puro.</b><br>
  Frames, auto layout, componentes e variantes, redes vetoriais, estilos, variáveis e protótipos,<br>
  em um app nativo que abre na hora e funciona offline. Código aberto, e seu.
</p>

<p align="center">
  <img alt="100% Rust" src="https://img.shields.io/badge/100%25-Rust-b7410e?style=flat-square&logo=rust">
  <img alt="macOS · Windows · Linux · FreeBSD · Web" src="https://img.shields.io/badge/macOS%20%C2%B7%20Windows%20%C2%B7%20Linux%20%C2%B7%20FreeBSD%20%C2%B7%20Web-native-0EA5C6?style=flat-square">
  <img alt="Licença: MIT OU Apache-2.0" src="https://img.shields.io/badge/license-MIT%20%2F%20Apache--2.0-3a3a3a?style=flat-square">
  <img alt="Status: alpha inicial" src="https://img.shields.io/badge/status-early%20alpha-d69e2e?style=flat-square">
</p>

> [!NOTE]
> **Cópia privada** de [storytold/figcraft](https://github.com/storytold/figcraft), com o README traduzido para o português. O projeto original é mantido pela equipe ArtCraft.

<p align="center">
  <a href="https://getartcraft.com/apps/figcraft"><b>FigCraft no getartcraft.com</b></a> ·
  <a href="https://getartcraft.com/">ArtCraft</a> ·
  <a href="https://getartcraft.com/apps">Todos os Crafting Apps</a>
</p>

<br>

<p align="center">
  <img src="docs/images/shot-1-hero.png" alt="FigCraft no tema escuro editando o app de trilhas Ridgeline: três telas de celular (Início no modo claro, a página de detalhes de uma trilha e Início no modo escuro) na área de trabalho, a instância do cartão de trilha em destaque selecionada, o painel de camadas mostrando a árvore de auto layout da tela e o painel Design mostrando o dimensionamento Fill e Hug da instância, o modo da variável Theme e um preenchimento ligado à variável de cor da superfície" width="100%">
  <br><sub><b>Ridgeline</b>: telas em auto layout feitas com componentes, com modos claro e escuro a partir de um único conjunto de variáveis de cor · <code>examples/ridgeline-app.figcraft</code></sub>
</p>

<br>

> [!NOTE]
> **A ArtCraft é uma comunidade de artistas de todos os tipos.** Designers, ilustradores, desenvolvedores,
> músicos, criadores de jogos &mdash; se você cria coisas, você é um de nós. **[Venha dar um oi no Discord](https://discord.gg/artcraft).**

<p align="center">
  <a href="#um-passeio">Um passeio</a> ·
  <a href="#feito-no-figcraft">Feito no FigCraft</a> ·
  <a href="#recursos">Recursos</a> ·
  <a href="#feito-para-agentes">Agentes</a> ·
  <a href="#por-dentro">Por dentro</a> ·
  <a href="#primeiros-passos">Primeiros passos</a> ·
  <a href="#os-crafting-apps">Crafting Apps</a> ·
  <a href="https://discord.gg/artcraft">Discord</a>
</p>

<br>

<table>
  <tr>
    <td width="25%" valign="top">
      <h3>🎛️ Familiar por design</h3>
      A barra de ferramentas, o painel de camadas, o painel Design, os menus e os atalhos estão onde suas mãos esperam. Se você conhece o Figma, já conhece o FigCraft.
    </td>
    <td width="25%" valign="top">
      <h3>⚡ Nativo e rápido</h3>
      Um motor em Rust com modelo de documento persistente: as edições só tocam o que mudou, então criar um nó em um arquivo com 20.000 nós leva uma fração de milissegundo. Sem Electron, sem web view.
    </td>
    <td width="25%" valign="top">
      <h3>🔌 Offline e privado</h3>
      Seus arquivos são pacotes <code>.figcraft</code> comuns no seu próprio disco. Sem conta, sem telemetria, e nada sai do seu computador a menos que você compartilhe um arquivo (<a href="#privacidade-e-compartilhamento-online">o que o compartilhamento envia e para onde</a>). Importa e exporta SVG, PNG, JPG, WebP e PDF; arquivos <code>.fig</code> abrem (na medida do possível), assim como designs exportados no JSON de arquivo da API REST pública, com seus protótipos e variáveis.
    </td>
    <td width="25%" valign="top">
      <h3>🤖 Pronto para agentes</h3>
      Todo item de menu, ferramenta e arraste é um comando, então o mesmo motor roda pela interface, pela CLI, por um canal de controle JSON ou por um servidor MCP.
    </td>
  </tr>
</table>

<br>

## Um passeio

<table>
<tr>
<td width="50%" valign="top">
  <img src="docs/images/shot-2-components.png" alt="O design system Ridgeline UI aberto com o painel Recursos à esquerda mostrando miniaturas ao vivo dos componentes Botão, Dificuldade, Campo de busca, Alternador e ícones; um conjunto de componentes Botão com nove variantes dispostas em um auto layout de grade três por três está selecionado, e o painel Design lista as propriedades de variante Style (Primary, Tonal, Outline) e State (Default, Hover, Disabled)" width="100%">
  <p align="center"><sub><b>Componentes e variantes</b>: conjuntos de componentes, propriedades de variante e o painel Recursos · <code>examples/ridgeline-design-system.figcraft</code></sub></p>
</td>
<td width="50%" valign="top">
  <img src="docs/images/shot-3-prototype.png" alt="Quatro telas de onboarding na aba Protótipo, ligadas por curvas azuis de conexão dos botões Get started, Continue, Allow location e Not now até as telas seguintes; o botão Get started está selecionado e o painel Protótipo mostra a interação Ao clicar, Navegar para 2 Interests" width="100%">
  <p align="center"><sub><b>Prototipagem</b>: conexões, transições, ações de voltar e um fluxo · <code>examples/ridgeline-onboarding.figcraft</code></sub></p>
</td>
</tr>
<tr>
<td width="50%" valign="top">
  <img src="docs/images/shot-4-devmode.png" alt="Modo Dev na tela inicial do Ridgeline: o frame tem um selo Pronto para dev, uma anotação de Desenvolvimento aponta para o cartão da trilha em destaque, uma instância de linha de trilha está selecionada e o painel Inspecionar mostra código React gerado com uma interface de props TrailRow e os valores de título e detalhes da instância" width="100%">
  <p align="center"><sub><b>Modo Dev</b>: status pronto para dev, anotações e código React em que as propriedades do componente viram props · <code>examples/ridgeline-app.figcraft</code></sub></p>
</td>
<td width="50%" valign="top">
  <img src="docs/images/shot-5-vector.png" alt="Modo de edição vetorial em um demarcador de onda com gradiente e traçado de largura variável afunilado: os pontos de ancoragem, as alças de Bézier e a caixa de transformação dos pontos selecionados estão visíveis, com a barra de edição vetorial embaixo; acima, uma marca de montanha feita com operações booleanas e um nó de anéis excluídos com gradiente angular" width="100%">
  <p align="center"><sub><b>Redes vetoriais</b>: pontos e alças, traçados de largura variável, booleanas que continuam editáveis · <code>examples/glass-and-vectors.figcraft</code></sub></p>
</td>
</tr>
<tr>
<td width="50%" valign="top">
  <img src="docs/images/shot-6-dashboard-light.png" alt="O tema claro da interface com um dashboard de análise web de uma operadora de trilhas fictícia: barra lateral escura, cartões de KPI com minigráficos, um gráfico de barras agrupadas, um gráfico de rosca, uma tabela das principais trilhas e um gráfico de área, com a grade de layout de 12 colunas do frame aparecendo como colunas coloridas e seu preenchimento ligado a um estilo de pintura" width="100%">
  <p align="center"><sub><b>Grades de layout e estilos, tema claro</b>: uma grade de 12 colunas, estilos de pintura, texto, efeito e grade, gráficos desenhados com formas · <code>examples/ridgeline-studio-dashboard.figcraft</code></sub></p>
</td>
<td width="50%" valign="top">
  <img src="docs/images/shot-7-collab.png" alt="Uma sessão ao vivo vista da janela de um participante: avatares de três pessoas no canto superior direito, um aviso Priya Nair está em destaque com um botão Seguir, o cursor verde de Priya e o contorno de seleção no cartão de trilha da tela inicial escura, e o cursor roxo de Jonas Ortiz e a seleção no botão Start hike, com o balão de chat do cursor perguntando se o botão deve ficar fixo ao rolar" width="100%">
  <p align="center"><sub><b>Sessões ao vivo</b>: três apps em um arquivo do <code>figcraft-server</code>, com cursores, seleções, chat no cursor e destaque</sub></p>
</td>
</tr>
</table>

## Feito no FigCraft

Cada design abaixo foi feito inteiramente pela API de comandos do FigCraft, a mesma que o servidor MCP
expõe aos agentes, e exportado em 2x pelo próprio renderizador do FigCraft. Os arquivos-fonte estão em
[`examples/`](examples).

<table>
<tr>
<td width="33%" valign="top">
  <img src="docs/images/art-app-home.png" alt="Tela inicial do Ridgeline no modo claro: uma saudação, um campo de busca, chips de filtro, um cartão de trilha em destaque com uma paisagem de montanha ilustrada, uma lista de trilhas próximas e uma barra de abas translúcida" width="100%">
  <p align="center"><sub><b>Início, claro</b></sub></p>
</td>
<td width="33%" valign="top">
  <img src="docs/images/art-app-trail.png" alt="Tela de detalhes de trilha do Ridgeline: uma ilustração de montanha ao entardecer com botões de vidro, uma folha com etiquetas de dificuldade, o nome da trilha, estatísticas de distância, elevação e duração, um gráfico de perfil de elevação e um botão Start hike" width="100%">
  <p align="center"><sub><b>Detalhes da trilha</b></sub></p>
</td>
<td width="33%" valign="top">
  <img src="docs/images/art-app-home-dark.png" alt="A mesma tela inicial do Ridgeline no modo escuro, com as cores trocadas pelo modo Dark da coleção de variáveis Theme" width="100%">
  <p align="center"><sub><b>Início, escuro</b>: o mesmo frame no modo escuro</sub></p>
</td>
</tr>
<tr>
<td colspan="3" valign="top">
  <img src="docs/images/art-dashboard.png" alt="Dashboard Ridgeline Studio: barra lateral azul-marinho com navegação, cartões de KPI de trilheiros ativos, check-ins, avaliação média e incidentes abertos com minigráficos, um gráfico de barras agrupadas de caminhadas por dia com tooltip, um gráfico de rosca de dificuldade, uma tabela das principais trilhas com selos de condição e um gráfico de área de visitantes" width="100%">
  <p align="center"><sub><b>Ridgeline Studio</b>: um dashboard desktop em uma grade de 12 colunas, com todos os gráficos feitos de formas e vetores</sub></p>
</td>
</tr>
<tr>
<td colspan="2" valign="top">
  <img src="docs/images/art-glass-weather.png" alt="Um widget de clima de vidro sobre campos de cor desfocados em verde-azulado, violeta, rosa e laranja: um cartão fosco de Lake Louise mostrando 14 graus e parcialmente nublado, com um sol em gradiente atrás de uma nuvem feita por união booleana, uma linha de previsão por hora e cartões de vidro menores para qualidade do ar, vento e umidade" width="100%">
  <p align="center"><sub><b>Clima de vidro</b>: vidro e desfoque de fundo, campos de cor com desfoque de camada, uma nuvem booleana</sub></p>
</td>
<td width="33%" valign="top">
  <img src="docs/images/art-vector-marks.png" alt="Três blocos sobre fundo creme: uma marca de montanha em gradiente feita unindo dois picos e subtraindo um sol, um nó de três anéis excluídos com gradiente angular, e uma onda em gradiente afunilada com uma folha e uma estrela brilhante de quatro pontas" width="100%">
  <p align="center"><sub><b>Marcas vetoriais</b>: unir, subtrair e excluir, um gradiente angular, um traçado de largura variável</sub></p>
</td>
</tr>
<tr>
<td colspan="3" valign="top">
  <img src="docs/images/art-ds-colour.png" alt="Escalas de cor do Ridgeline UI: seis amostras de verdes Pine, laranjas Sunset e cinzas Slate, cada uma rotulada com nome e valor hexadecimal" width="100%">
  <p align="center"><sub><b>Ridgeline UI</b>: escalas de cor em que cada amostra é um estilo de pintura, exportadas por uma fatia</sub></p>
</td>
</tr>
</table>

## Recursos

<table>
  <tr>
    <td width="50%" valign="top">
      <h3>Layouts que se montam sozinhos</h3>
      Auto layout nas duas direções, com quebra e grade (trilhas fixas, hug e `fr`, células que se estendem), padding, espaçamentos, alinhamento incluindo linha de base do texto, dimensionamento Hug / Fill / Fixed, tamanhos mínimo e máximo, posicionamento absoluto, alças para arrastar padding e espaçamento direto na área de trabalho, e setas do teclado que movem os filhos pelo fluxo, pelas células da grade e por frames aninhados. Restrições e grades de layout para todo o resto.
    </td>
    <td width="50%" valign="top">
      <h3>Componentes que escalam</h3>
      Componentes principais, instâncias com substituições que sobrevivem às edições, conjuntos de componentes com variantes, propriedades, trocar instância, desanexar, redefinir substituições e ir para o componente principal, e um painel Recursos com miniaturas ao vivo, busca e arrastar para a área de trabalho, para dentro de frames e de auto layout. Estilos e variáveis locais (cor, número, texto, booleano) com modos, aliases e escopos, editados em uma tabela de Variáveis e ligados a preenchimentos, traçados, efeitos, grades de layout e propriedades de instância. Preenchimentos, traçados, efeitos e grades de layout são reordenados arrastando as linhas.
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>Vetores sem concessões</h3>
      Redes vetoriais de verdade: as ferramentas Caneta e Lápis, modo de edição vetorial com ferramentas próprias (caneta que estende e ramifica demarcadores, dobrar, balde de tinta que preenche qualquer área fechada, laço, cortar), painel de pontos com espelhamento de alças e raio de canto por ponto, juntar, dividir e reparar ao excluir, o construtor de formas (clique ou arraste pelas regiões de formas, traçados e demarcadores abertos sobrepostos para mesclá-los, Alt para removê-los), grupos booleanos (unir, subtrair, interseccionar, excluir) cujos operandos continuam editáveis na área de trabalho, com o resultado acompanhando cada arraste, uma operação por operando, achatar, contornar traçado, pontas de seta, tracejados, traçados por lado e traçados de largura variável (predefinições de perfil de largura e uma ferramenta Largura variável que arrasta pontos de largura ao longo do demarcador, um lado de cada vez com Alt). Retângulos com cantos suaves (squircle), polígonos, estrelas, e arcos e anéis moldados com alças na área de trabalho para varredura, início e proporção, ou pelos campos de Arco do painel Design.
    </td>
    <td width="50%" valign="top">
      <h3>Pinturas e efeitos</h3>
      Gradientes sólidos, lineares, radiais, angulares e em losango com alças na área de trabalho, preenchimentos de imagem (preencher, ajustar, cortar, ladrilhar) com ajustes e predefinições, vários preenchimentos e traçados, todos os modos de mesclagem, sombras projetadas e internas (a dispersão desloca o contorno com exatidão), desfoque de camada e de fundo (uniforme ou progressivo), ruído (mono, duo, multi), textura e vidro (refração, dispersão, fosco, luz), máscaras. Os arquivos são sRGB ou Display P3, e as exportações levam o perfil de cor do arquivo.
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>Tipografia caprichada</h3>
      Texto editado no lugar, na área de trabalho (com composição IME embutida), estilos mistos dentro de um parágrafo, largura e altura automáticas, entrelinha, espaçamento entre letras e parágrafos, decoração, caixa, listas, recursos OpenType, eixos de fontes variáveis e estilos de texto, texto da direita para a esquerda e com direção mista (árabe, hebraico) com o algoritmo bidi do Unicode, com shaping pelo HarfRust e as fontes abertas do craft-fonts, além das fontes do seu sistema.
    </td>
    <td width="50%" valign="top">
      <h3>Prototipe e entregue</h3>
      Conexões, gatilhos, ações e transições no estilo Smart Animate, variáveis com condicionais (if / else if / else montados no editor de interação, expressões como <code>count + 1</code>), fluxos, uma visualização de apresentação com molduras de dispositivo, dicas de áreas clicáveis e um painel Inspecionar, e um painel de prévia ao vivo. Alt para medir distâncias e padding na área de trabalho, modo Inspecionar com medidas, anotações em categorias por cor, uma lista de pronto para dev com visualização focada e Comparar alterações (antes / depois com diferenças por propriedade desde que o frame foi marcado como pronto), e código (CSS, HTML, React, Leptos, SwiftUI, Compose) em que os componentes recebem suas propriedades como parâmetros, conversas de comentários presas aos frames (respostas, @menções, reações, status de leitura) e histórico de versões nomeadas. Exporte qualquer camada em qualquer escala para PNG, JPG, WebP, SVG ou PDF.
    </td>
  </tr>
</table>

<br>

## Feito para agentes

Todo item de menu, ferramenta e gesto executa um comando de um único registro com mais de 400 comandos. A interface, a CLI, o canal de controle JSON e o servidor MCP chamam os mesmos comandos, então tudo o que você pode clicar, um script ou um agente de IA também pode fazer.

```sh
# Sem interface: renderizar e exportar
figcraft-cli render landing.figcraft -o landing.png --scale 2
figcraft-cli export landing.figcraft -o out/ --format svg

# Rodar um script de comandos sem janela
figcraft-cli run build-card.json --out card.figcraft

# Todos os comandos, com seus parâmetros
figcraft-cli commands --filter autoLayout

# Deixar um agente controlar via MCP (sem interface, ou ligado ao app em execução)
figcraft-cli mcp
figcraft-cli mcp --attach 47800
```

O app desktop também oferece um canal de controle só em loopback (`figcraft --control <porta>`) para inspecionar o estado da interface, usar ferramentas com eventos de ponteiro e teclado e tirar capturas de tela. Veja [`docs/control-protocol.md`](docs/control-protocol.md), [`docs/mcp.md`](docs/mcp.md) e [`docs/cli.md`](docs/cli.md).

## Por dentro

- **Motor em primeiro lugar:** um modelo de documento feito só de dados e um motor de comandos, com uma interface egui fina e substituível por cima. A separação em camadas é verificada na compilação entre os crates do workspace (`cargo xtask layers`).
- **Dados persistentes:** o documento fica em um mapa ordenado imutável, então os snapshots de desfazer são baratos, e o layout, a sincronização de componentes e a medição de texto só revisitam o que mudou.
- **Renderizador próprio:** tiny-skia em todos os núcleos para a área de trabalho e as exportações, com mesclagem de camadas, efeitos e máscaras; booleanas do linesweeper, geometria do kurbo, texto do skrifa e do HarfRust.
- **Roda no navegador:** todo o motor e a interface compilam para WebAssembly.
- **Acessível:** leitores de tela recebem nomes, papéis, valores e estados das ferramentas, linhas de camadas, campos, listas suspensas, abas e menus (AccessKit no desktop), F6 move o teclado entre a barra de ferramentas, as camadas, a área de trabalho e as propriedades (Tab dentro deles, Escape de volta à área de trabalho), a configuração de reduzir movimento do sistema é respeitada, e o texto dos painéis atende ao contraste WCAG AA nos dois temas.
- **Idiomas:** inglês, russo e turco (revisados por falantes nativos), e rascunhos em espanhol, francês, alemão, português do Brasil, japonês, coreano, chinês simplificado, tcheco e indonésio, escolhidos nas Preferências ou a partir do sistema ou do navegador e trocados na hora; adicionar um idioma é um único arquivo de catálogo ([`docs/translating.md`](docs/translating.md)).
- **Plug-ins:** plug-ins WebAssembly em sandbox (um interpretador em Rust puro, com medição de uso, limite de memória e sem acesso a arquivos ou rede, também no navegador) que agem pelos mesmos comandos, cada execução sendo uma etapa de desfazer, dentro das permissões pedidas no manifesto. Um SDK em Rust e dois plug-ins de exemplo estão em [`plugins/`](plugins); veja [`docs/plugins.md`](docs/plugins.md).
- **Sessões ao vivo (prévia):** compartilhe o arquivo aberto pelo app (Compartilhar ▸ Começar a compartilhar: online por um servidor, ou na rede local), passe aos outros o código curto de entrada que aparece (ou o link de convite) e editem juntos: as alterações de todos sincronizam ao vivo, com cursores, seleções, avatares e seguir, e o desfazer desfaz só as suas alterações. Os outros entram pelo app desktop (os links de convite o abrem) ou pela build de navegador. Veja [`docs/collab-protocol.md`](docs/collab-protocol.md).
- **Um servidor próprio (prévia):** o `figcraft-server` guarda os arquivos de uma equipe, publica-os pelo app (Arquivo ▸ Publicar no servidor…, ou Compartilhar ▸ Online com o seu servidor nas Preferências) e gera links de compartilhamento e códigos de entrada que permitem editar ou só ver; os arquivos sobrevivem a reinícios e os apps reconectam onde estavam. Ainda sem contas: os links são o acesso. As releases o trazem para Linux, e o app desktop se conecta por `wss://`; [hospedá-lo em um servidor Linux alugado](docs/server.md#deploy-on-a-linux-server) exige uma unit do systemd e Caddy ou nginx (ou Docker). Veja [`docs/server.md`](docs/server.md).
- **Nunca trava:** nada de `unwrap`, `expect` ou `panic` no código publicado, garantido pelo clippy; os comandos rodam protegidos, então um bug faz falhar uma ação, não a sua sessão.
- **Clean-room:** implementado só a partir de documentação pública e comportamento observado. Nenhum código, formato de arquivo, ícone ou imagem proprietário.

## Primeiros passos

```sh
git clone https://github.com/storytold/figcraft
cd figcraft
cargo run --release -p figcraft            # o app desktop
cargo run --release -p figcraft-server     # o servidor de colaboração (docs/server.md)
cargo test --workspace                     # a suíte de testes
cargo xtask ci                             # fmt, clippy, testes, camadas e verificação de recursos
```

As fontes da interface e da ferramenta Texto vêm do [craft-fonts](https://github.com/storytold/craft-fonts), clonado ao lado deste repositório (`../craft-fonts`); sem ele, o FigCraft usa as fontes do seu sistema.

```sh
git clone https://github.com/storytold/craft-fonts ../craft-fonts
```

Se você clonar depois de uma primeira compilação, rode `cargo clean -p figcraft-text` uma vez para que a próxima compilação incorpore as fontes.

**Comece por um modelo.** A aba Modelos da tela inicial tem oito arquivos iniciais (um app mobile, uma landing page, um dashboard, um design system inicial, um kit de wireframe, tamanhos de posts para redes sociais, slides de apresentação e um conjunto inicial de ícones), também em Arquivo ▸ Novo a partir de modelo…. Eles são gerados por código a partir de conteúdo original e sintético, então scripts e agentes também podem abri-los: `file.newFromTemplate {template}` ([`docs/mcp.md`](docs/mcp.md#starter-templates)).

Para a build web, instale o [trunk](https://trunkrs.dev/) e rode `cargo xtask wasm`.

Novos colaboradores e agentes de IA: comecem por [`AGENTS.md`](AGENTS.md) e depois [`docs/`](docs/).

Os instaladores para macOS (universal, assinado e notarizado), Windows (x64, x86 e arm64), Linux (AppImage, `.deb`, `.rpm`, Flatpak e tarball), FreeBSD e web estão anexados a cada [release no GitHub](https://github.com/storytold/figcraft/releases). Mantenedores: [`docs/releasing.md`](docs/releasing.md) explica como as releases são compiladas, assinadas e publicadas.

> [!IMPORTANT]
> **Status:** o FigCraft está em **alpha**: cerca de 49% do caminho para substituir o Figma em trabalho real, pela nossa própria estimativa. Quase todo o menu principal do Figma está ligado ([`docs/parity-checklist.md`](docs/parity-checklist.md)) e o editor principal funciona de ponta a ponta, mas o FigCraft abre arquivos `.fig` só na medida do possível, tem apenas uma primeira prévia de edição multiusuário (sessões ao vivo hospedadas pelo app ou por um servidor próprio, com desfazer por pessoa e links de compartilhamento para editar ou só ver; ainda sem contas, equipes ou nuvem), roda seus próprios plug-ins WebAssembly em vez dos do Figma, e ainda não foi conferido com documentos reais do Figma. O quadro honesto, área por área, está no [roadmap](ROADMAP.md) e em [`docs/target-app-parity.md`](docs/target-app-parity.md). Espere arestas, e por favor abra issues ou conte o que quebrou no [Discord](https://discord.gg/artcraft).

## Privacidade e compartilhamento online

O FigCraft funciona offline: não tem conta nem telemetria, e não se conecta a nenhum servidor até você
compartilhar ou entrar em um arquivo. As sessões ao vivo são uma **prévia**. Antes de compartilhar algo importante,
saiba o que o compartilhamento faz:

- **Compartilhar ▸ Online envia o arquivo para um servidor.** Por padrão, é o servidor público em
  `collab.craftapps.dev`; você pode definir outro, ou o seu próprio, nas Preferências (e uma build pode
  vir sem ele: [`docs/releasing.md`](docs/releasing.md#the-default-server)). O arquivo fica no
  servidor depois que você para de compartilhar, até você removê-lo (Compartilhar ▸ Avançado ▸ Remover do servidor…)
  ou até ninguém abri-lo por 30 dias, quando um servidor público o apaga.
- **Não há criptografia ponta a ponta.** A conexão com o servidor é criptografada (TLS), mas o
  servidor guarda o arquivo sem criptografia, e quem administra o servidor pode lê-lo. Não compartilhe
  trabalho confidencial por um servidor em que você não confia; rode o seu próprio
  ([`docs/server.md`](docs/server.md)) ou compartilhe na rede local.
- **O código ou o link é o acesso.** Não há contas: qualquer pessoa com um código ou link de edição
  pode abrir e alterar o arquivo, e qualquer pessoa com um código ou link de visualização pode abri-lo. Parar de compartilhar revoga
  esses acessos e desconecta todos os outros.
- **Compartilhar ▸ Rede local não usa servidor**, mas também não é criptografado: seu app hospeda
  a sessão e os outros se conectam diretamente a ele, então use em redes de confiança.
- **Sem garantias.** O servidor público é oferecido como está, sem backups nem promessa de disponibilidade, e
  os arquivos nele podem ser removidos. Guarde sua própria cópia de tudo o que compartilhar.

Os termos do servidor padrão estão em [`docs/online-sharing-terms.md`](docs/online-sharing-terms.md).

## Os Crafting Apps

O FigCraft é um dos **Crafting Apps**: ferramentas criativas gratuitas e de código aberto da equipe
[ArtCraft](https://getartcraft.com/), cada uma escrita do zero em Rust e cada uma capaz de
funcionar sozinha.

| | App | Para que serve | Código | Saiba mais |
|:-:|---|---|---|---|
| <img src="assets/app-icon/hicolor/64x64/apps/ai.storyteller.figcraft.png" alt="" width="32" height="32"> | **FigCraft** | **Design de interfaces, componentes e protótipos · você está aqui** | [GitHub](https://github.com/storytold/figcraft) | [Site](https://getartcraft.com/apps/figcraft) |
| <img src="https://raw.githubusercontent.com/storytold/photocraft/main/assets/app-icon/hicolor/64x64/apps/ai.storyteller.photocraft.png" alt="" width="32" height="32"> | **PhotoCraft** | Edição de imagens | [GitHub](https://github.com/storytold/photocraft) | [Site](https://getartcraft.com/apps/photocraft) |
| <img src="https://raw.githubusercontent.com/storytold/vectorcraft/main/assets/app-icon/hicolor/64x64/apps/ai.storyteller.vectorcraft.png" alt="" width="32" height="32"> | **VectorCraft** | Ilustração vetorial | [GitHub](https://github.com/storytold/vectorcraft) | [Site](https://getartcraft.com/apps/vectorcraft) |
| <img src="https://raw.githubusercontent.com/storytold/filmcraft/main/assets/app-icon/hicolor/64x64/apps/ai.storyteller.filmcraft.png" alt="" width="32" height="32"> | **FilmCraft** | Edição de vídeo, cor e som | [GitHub](https://github.com/storytold/filmcraft) | [Site](https://getartcraft.com/apps/filmcraft) |
| <img src="https://raw.githubusercontent.com/storytold/lightcraft/main/assets/app-icon/hicolor/64x64/apps/ai.storyteller.lightcraft.png" alt="" width="32" height="32"> | **LightCraft** | Biblioteca de fotos e revelação de raw | [GitHub](https://github.com/storytold/lightcraft) | [Site](https://getartcraft.com/apps/lightcraft) |
| <img src="https://raw.githubusercontent.com/storytold/pdfcraft/main/assets/app-icon/hicolor/64x64/apps/ai.storyteller.pdfcraft.png" alt="" width="32" height="32"> | **PdfCraft** | Leitura, organização e proteção de PDFs | [GitHub](https://github.com/storytold/pdfcraft) | [Site](https://getartcraft.com/apps/pdfcraft) |
| <img src="https://raw.githubusercontent.com/storytold/effectcraft/main/assets/app-icon/hicolor/64x64/apps/ai.storyteller.effectcraft.png" alt="" width="32" height="32"> | **EffectCraft** | Motion graphics e efeitos visuais | [GitHub](https://github.com/storytold/effectcraft) | [Site](https://getartcraft.com/apps/effectcraft) |
| <img src="https://raw.githubusercontent.com/storytold/designcraft/main/assets/app-icon/hicolor/64x64/apps/ai.storyteller.designcraft.png" alt="" width="32" height="32"> | **DesignCraft** | Diagramação e publicação | [GitHub](https://github.com/storytold/designcraft) | [Site](https://getartcraft.com/apps/designcraft) |

E o próprio [**ArtCraft**](https://getartcraft.com/), nosso estúdio de imagem e vídeo com IA para artistas que querem controle de verdade.

Os Crafting Apps seguem as mesmas convenções: clean-room e Rust puro, nativos no macOS, Windows, Linux e FreeBSD, no navegador via WebAssembly e totalmente controláveis por agentes.

<br>

<p align="center">
  <a href="https://discord.gg/artcraft"><img alt="Entre na comunidade ArtCraft no Discord" src="https://img.shields.io/badge/Join%20us%20on%20Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" height="40"></a>
</p>

<h3 align="center">Venha criar com a gente</h3>

<p align="center">
  Nosso Discord é onde se encontram as pessoas que criam coisas: designers esboçando o primeiro app,
  desenvolvedores que só querem que um botão fique bonito, ilustradores, cineastas, apaixonados por tipografia, e
  muita gente ainda descobrindo o que gosta de criar. Mostre o que você está construindo, peça
  ajuda, conte o que está quebrado ou o que você gostaria que o FigCraft fizesse. Você é bem-vindo aqui.
</p>

<p align="center">
  <a href="https://discord.gg/artcraft"><b>discord.gg/artcraft</b></a> ·
  <a href="https://getartcraft.com/">getartcraft.com</a> ·
  <a href="https://getartcraft.com/apps">Os Crafting Apps</a> ·
  <a href="https://getartcraft.com/apps/figcraft">FigCraft</a>
</p>

---

## Licença e créditos

O FigCraft tem licença dupla [MIT](LICENSE-MIT) ou [Apache-2.0](LICENSE-APACHE), à sua escolha.
Copyright (c) 2026 ArtCraft Team e colaboradores do FigCraft. Os avisos obrigatórios estão em [NOTICE](NOTICE).

Todos os ícones do FigCraft são desenhados em código ou feitos para este projeto, e fontes, imagens e outros
recursos incluídos mantêm suas próprias licenças abertas; cada um está listado com autor, fonte e licença em
[ATTRIBUTION.md](ATTRIBUTION.md).

O nome, o logotipo e as marcas ArtCraft em [`docs/brand/`](docs/brand/) são marcas registradas da
ArtCraft Team e não estão cobertos por esta licença. Só podem ser usados sem modificação, e apenas como
parte deste repositório e do FigCraft, conforme [`docs/brand/LICENSE-brand.txt`](docs/brand/LICENSE-brand.txt).
Forks e versões modificadas devem removê-los.

<sub>Figma é uma marca comercial da Figma, Inc. O FigCraft é um projeto independente e de código aberto, sem afiliação, patrocínio ou endosso da Figma, Inc.; o nome é usado só para descrever os fluxos de trabalho com que o FigCraft é compatível.</sub>

<p align="center">
  <sub>Feito pela equipe e pela comunidade <a href="https://getartcraft.com/">ArtCraft</a>.</sub>
</p>

## Histórico de estrelas

[![Star History Chart](https://api.star-history.com/svg?repos=storytold/figcraft&type=Date&legend=top-left)](https://www.star-history.com/?repos=storytold%2Ffigcraft&type=date&legend=top-left)
