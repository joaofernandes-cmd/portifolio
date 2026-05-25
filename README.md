# ponderadaux2

## Guia de estilos

Um guia de estilos é um documento de referência que registra todas as decisões visuais de um projeto. Funciona como um "manual" para manter a consistência, se você ou outra pessoa for mexer no projeto daqui a 6 meses, não precisa adivinhar qual tom de cor usar ou qual tamanho de fonte é o certo: está tudo documentado.
O guia normalmente registra:

Quais cores usar e em qual situação cada uma se aplica
Como os textos se comportam, tamanhos, pesos, espaçamentos
Como os botões e componentes são construídos, padding, hover, transições
Os espaçamentos padrão da página
Os efeitos visuais que criam a identidade do projeto

É muito usado por designers e devs em times maiores, mas mesmo sozinho é útil, especialmente quando o projeto cresce e você começa a adicionar novas páginas ou seções. Sem guia, é fácil criar um botão levemente diferente aqui, uma cor levemente errada ali, e o projeto vai perdendo coerência visual aos poucos.

Link do Guia no Figma: https://www.figma.com/deck/t6mzcEhlBjMzsnm9ld5ZIK/Guia-de-estilos---Ponderada-Ux?node-id=0-1&t=S6R7hdNsajQzQTIu-1

### Cores
<div align="center">
  <img src="assets/cores.png" alt="Descricao da imagem" width="600">
</div>

| Elemento | Valor | Uso principal |
| --- | --- | --- |
| Vermelho escuro | `#9a0000` | Destaques principais, botoes e elementos de identidade |
| Vermelho vivo | `#FF2020` | Hover, enfase e estados ativos |
| Preto principal | `#080808` | Fundo da pagina |
| Preto secundario | `#111111` | Areas de apoio e contraste sutil |
| Branco | `#EEEEEE` | Textos principais |
| Cinza | `#555555` | Textos secundarios, links inativos e descricoes |

### Tipografia
<div align="center">
  <img src="assets/tipografia.png" alt="Descricao da imagem" width="600">
</div>

- Fonte principal: `Helvetica Neue`, Helvetica, Arial, sans-serif.
- Titulos principais usam peso alto, caixa alta e forte contraste.
- Textos secundarios usam tamanho menor, cor cinza e maior espacamento entre letras.
- Descricoes usam `line-height` maior para melhorar a leitura.

### Botões
<div align="center">
  <img src="assets/botoes.png" alt="Descricao da imagem" width="600">
</div>

#### Componentes

- `nav`: menu fixo no topo, com fundo escuro translucido e efeito de blur.
- `.btn-primary`: botao principal vermelho, usado para chamadas de acao.
- `.btn-secondary`: botao secundario com comportamento visual parecido ao principal.
- `.btn-ghost`: link discreto com borda inferior.
- `.skill-tag`: etiqueta para habilidades, com borda fina e animacao de entrada.
- `.project-item`: linha de projeto com numero, titulo, descricao e tag.
- `.project-tag`: marcador de categoria do projeto.
- `.btn-copy`: botao de copiar com feedback visual temporario.

### Ícones
<div align="center">
  <img src="assets/icones.png" alt="Descricao da imagem" width="600">
</div>

#### Estados e interacoes

- Botoes mudam para vermelho vivo no hover.
- Botoes principais sobem levemente com `translateY(-3px)`.
- Links do menu mudam de cinza para branco no hover.
- Tags de habilidades aparecem com animacao de opacidade e deslocamento vertical.
- O botao de gamail ao ser clicado mostra a mensagem `Copiado!` por alguns segundos.

## Wireframe

Um wireframe é um esboço estrutural de baixa fidelidade que representa o layout de uma interface antes do desenvolvimento. Funcionando como a "planta baixa" de uma aplicação, ele define *onde* os elementos ficam, blocos, formulários, navegação, hierarquia de conteúdo, sem se preocupar com cores ou estilo visual final.

<div align="center">
  <img src="assets/wireframe.png" alt="Descricao da imagem" width="600">
  <p>Imagem de autoria própria (2026)<p>
</div>

Link do wireframe no moqups para melhor visualização: https://app.moqups.com/yjyqrUVS6dC8ydpdLWAaoyiPHEC3M2zj/view/page/ad64222d5
