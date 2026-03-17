🔗 **Site no ar:** [Acesse aqui](https://hugocarnavalledev.github.io/desafio-dio-youtube-clone-css/)

# Clone da Página de Vídeo do YouTube

Projeto desenvolvido como parte do desafio técnico da **DIO (Digital Innovation One)** para praticar conceitos fundamentais de HTML5 e CSS3.

## Sobre o Projeto
O objetivo deste projeto foi replicar a interface de uma página de reprodução de vídeo do YouTube, focando na estruturação de layouts modernos e responsividade.

## Tecnologias Utilizadas
- HTML5
- CSS3 (com padrão de nomenclatura simplificado)
- Google Fonts (Fonte Roboto)

## Estrutura de Arquivos
- `index.html`: Estrutura principal da página.
- `assets/css/`: Pastas com os arquivos de estilo (`styles.css`, `global.css`, `reset.css`).
- `assets/images/`: Ícones e imagens utilizadas no projeto.

### O que foi praticado:
- **HTML5:** Estruturação semântica da página (Header, Main, Aside, Section).
- **CSS3:** Uso de Flexbox para alinhamento de elementos.
- **Posicionamento:** Criação de um menu fixo.
- **Estilização:** Bordas arredondadas, efeitos de hover e importação de fontes externas.

### Tags de Link (`<a>`)
- **Navegação:** Utilizadas para criar a interatividade da página, permitindo que o usuário clique em logos ou títulos de vídeos recomendados para navegar entre páginas.
- **Atributos:** Uso do `target="_blank"` para abrir links externos (como redes sociais do canal) em uma nova aba, mantendo o usuário na sua aplicação.

### Manipulação de Vídeos com `<iframe>`
- **Incorporação:** O vídeo principal é carregado diretamente do YouTube através da tag `<iframe>`, que funciona como uma janela para outro site dentro do seu.
- **Personalização:** Foram ajustados parâmetros na URL (como `autoplay=1` e `mute=1`) para controlar o comportamento do vídeo assim que a página carrega.
- **Responsividade:** Aplicada a propriedade `aspect-ratio: 16 / 9` no CSS para garantir que o vídeo mantenha a proporção correta em qualquer tamanho de tela.

### Uso de Botões (`<button>`)
- **Interatividade:** Implementação de botões para ações comuns como "Inscrever-se", "Curtir" e "Compartilhar".
- **Estilização de Estados:** Uso de seletores CSS como `:hover` para mudar a cor de fundo ou o cursor, indicando ao usuário que o elemento é clicável.
- **Acessibilidade:** Inclusão de atributos como `aria-label` e `title` para que leitores de tela identifiquem a função de botões que possuem apenas ícones.

✍️ Feito por [Hugo Carnavalle](https://github.com/hugocarnavalledev)