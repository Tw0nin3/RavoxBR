# Ravox BR

Interface personalizada para assistir vídeos do YouTube com visual inspirado na experiência original, controles aprimorados e recursos adicionais.

## Versão atual

3.3.4

## Recursos

- Interface personalizada para vídeos do YouTube
- Tema escuro
- Barra de pesquisa com sugestões
- Autocompletar sugestões usando a tecla `Tab`
- Navegação pelas sugestões com as setas do teclado
- Controles personalizados do player
- Ocultação automática dos controles após alguns segundos
- Suporte para tela cheia
- Controle de volume
- Seleção de qualidade
- Captura de imagem do vídeo
- Picture-in-Picture
- Modo teatro
- Atalhos de teclado
- Layout adaptado para diferentes tamanhos de tela
- Menu lateral personalizado
- Histórico, inscrições e playlists

## Instalação

1. Instale uma extensão de usuárioscripts:

   - Violentmonkey
   - Tampermonkey

2. Abra o arquivo `ravox-br.user.js`.

3. Copie todo o conteúdo do arquivo.

4. Crie um novo script na extensão escolhida.

5. Apague o conteúdo padrão e cole o código do Ravox BR.

6. Salve o script.

7. Acesse o YouTube e recarregue a página.

## Atualização

1. Abra a extensão Violentmonkey ou Tampermonkey.
2. Abra o script do Ravox BR.
3. Substitua o código antigo pelo conteúdo atualizado de `ravox-br.user.js`.
4. Salve o script.
5. Recarregue o YouTube usando `Ctrl + F5`.

## Pesquisa

Ao digitar uma pesquisa, sugestões serão exibidas automaticamente.

- `Seta para baixo`: próxima sugestão
- `Seta para cima`: sugestão anterior
- `Tab`: completa a sugestão selecionada
- `Enter`: realiza a pesquisa
- `Esc`: fecha as sugestões

## Controles do player

Os controles do player desaparecem automaticamente após alguns segundos sem movimento do mouse. Eles reaparecem quando o mouse é movimentado ou quando o player é acionado.

Esse comportamento funciona tanto no modo normal quanto no modo de tela cheia.

## Estrutura do projeto

```text
RavoxBR/
├── ravox-br.user.js
├── README.md
├── LEIA-ME.txt
└── SHA256SUMS
