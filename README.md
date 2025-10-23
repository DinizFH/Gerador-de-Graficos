# Gerador-de-Graficos

Aplicação web simples (HTML + CSS + JS puro) para criar e exportar gráficos com fundo transparente, ideal para apresentações (PowerPoint, Google Slides, Keynote) e materiais visuais.

## Recursos

- Tipos de gráfico:
  - Meia Lua (Gauge)
  - Barra
  - Pizza (com múltiplas fatias)
  - Rosca (Donut)
  - Círculo (Progress Circle)
- Porcentagens fracionadas (ex.: `32.3%`)
- Título opcional acima do gráfico com:
  - Escolha de fonte
  - Cor configurável
- Cores:
  - Cor principal (positiva) e negativa (para valores < 0)
  - Cor de fundo/“trilha” do gráfico
- Pizza avançada:
  - Múltiplas fatias com cor, rótulo e valor opcional por fatia
  - Normalização automática quando a soma > 100%
  - Cor de base para a área não preenchida
  - Rótulos nas fatias:
    - Formatos: Percentual, Valor absoluto, Rótulo, Rótulo + Percentual
    - Casas decimais configuráveis
    - Posição interna ou externa com linha-guia
    - Cor e tamanho da fonte configuráveis
- Texto central automático (quando não estiver usando múltiplas fatias)
- Sombra opcional e texto em negrito
- Tamanhos predefinidos da imagem (400, 600, 800px)
- Download em PNG com fundo transparente

## Preview

- Interface com seletor do tipo de gráfico
- Área de visualização com “checkerboard” (transparência)
- Painel de controles para porcentagem, textos, cores, fatias (no modo Pizza), tamanho, e opções avançadas

## Como usar

1. Baixe/clique em “Code > Download ZIP” ou clone este repositório.
2. Abra o arquivo `index.html` (ou o arquivo HTML fornecido) diretamente no navegador.
3. Selecione o tipo de gráfico na barra superior.
4. Ajuste:
   - Porcentagem (aceita decimais).
   - Texto principal (ou deixe em branco para exibição automática).
   - Título (opcional), fonte e cor.
   - Cores principal, negativa e de fundo.
5. Para o gráfico Pizza:
   - Ative “Usar múltiplas fatias” para editar fatias individualmente.
   - Adicione/remova fatias, defina percentuais, rótulos, cores e, se quiser, valor absoluto.
   - Ative “Mostrar rótulos por fatia” e configure o formato, casas decimais, cor, tamanho e se ficam dentro/fora.
6. Clique em “Atualizar Preview” para pré-visualizar.
7. Clique em “Baixar PNG” para exportar a imagem com fundo transparente.

## Estrutura do projeto

.
├─ index.html # Página única contendo HTML, CSS e JavaScript
└─ README.md


Observação: Toda a lógica está em um único arquivo HTML para facilitar a cópia/uso. Se preferir, você pode separar CSS e JS em arquivos próprios.

## Principais decisões técnicas

- Canvas 2D para desenhar todos os gráficos.
- Transparência garantida: o canvas não recebe fundo sólido; a “trilha” (fundo do gráfico) é desenhada com a cor escolhida.
- Pizza sem “buracos” transparentes: sempre desenhamos um disco base e, por cima, as fatias desejadas.
- Normalização de múltiplas fatias: se a soma das porcentagens > 100%, os valores são reescalados proporcionalmente.
- Exibição de porcentagens fracionadas: entradas numéricas usam `step="0.1"` e formatação automática com 0–1 casa decimal (configurável nos rótulos por fatia).

## Atalhos úteis

- Botões de “valores rápidos” para porcentagem, incluindo exemplos fracionados (ex.: 32.3%).
- Presets de cores para acelerar a configuração.

## Roadmap / Ideias futuras

- Bordas entre as fatias com espessura e cor configuráveis.
- Evitar sobreposição de rótulos com reposicionamento automático.
- Exportação em SVG mantendo textos editáveis.
- Paletas temáticas e geração automática de cores harmoniosas.

## Como contribuir

- Abra uma Issue descrevendo sua sugestão/bug com passos para reproduzir.
- Faça um fork, crie uma branch (ex.: `feat/rotulos-auto`), e envie um Pull Request com uma explicação clara das mudanças.

## Licença

Este projeto é disponibilizado sob a licença MIT. Consulte o arquivo LICENSE se aplicável.

## Créditos

Criado para facilitar a criação de gráficos rápidos e personalizáveis para apresentações.# Gerador-de-Graficos
