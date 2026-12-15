[English](README.md) · [简体中文](README.zh-CN.md) · [Español](README.es.md) · [Deutsch](README.de.md) · [Français](README.fr.md) · [العربية](README.ar.md) · **Português**

# FrameKeel Studio

**Uma tela infinita para cinema, publicidade e animação 3D.** O FrameKeel Studio reúne roteiro, referências, planos e montagem em um projeto local. Acompanhe uma cena até o corte final ou volte direto ao único plano que precisa de outra tomada.

[Baixar FrameKeel Studio (.zip)](https://github.com/MichaelHong/framekeel/releases/latest/download/FrameKeel-Studio.zip) · [Notas da versão](https://github.com/MichaelHong/framekeel/releases/latest) · [SHA-256](https://github.com/MichaelHong/framekeel/releases/latest/download/SHA256SUMS.txt)

![Last Signal · À esquerda, roteiro e referência de Pip. No centro, a decupagem. À direita, três estudos de enquadramento importados.](screenshots/canvas.png)

*Last Signal · À esquerda, roteiro e referência de Pip. No centro, a decupagem. À direita, três estudos de enquadramento importados.*

## Tela infinita | Do roteiro à sequência

Arraste nós de texto, imagem e vídeo e ligue cada plano às suas referências. Afaste a câmera para ver a sequência ou siga uma conexão até o desenho do personagem. Organize os nós por etapa de produção ou em grade.

Use uma tela por cena ou duplique uma delas para experimentar outra abertura. Reaproveite personagens, cenários e objetos da biblioteca. Mover cartões não altera a montagem: a linha do tempo define a ordem de reprodução.

### Cinema e séries | Uma virada em três planos

Uma voz atravessa a estática: “Pip, volte para casa”. O plano geral mostra como ele está longe. A câmera se aproxima dos olhos que se iluminam. Um pulso azul no receptor dá a resposta sem mais uma fala.

- Divida o roteiro em momentos editáveis ou vá direto à decupagem. Defina enquadramento, movimento, luz, diálogo, som e duração.
- Separe a composição do primeiro quadro do movimento seguinte. Combine vídeos gerados por IA, material já filmado e paralaxe 2,5D com ilustrações em camadas.
- Reproduza as tomadas e escolha uma versão. Substitua apenas o segundo plano na linha do tempo e guarde o anterior para comparar.

### Publicidade | Da imagem principal ao comercial

Comece pela imagem do produto. Use referências distintas para composição, acabamento e iluminação. Passe ao anúncio em vídeo no mesmo projeto e reutilize os arquivos já salvos.

![Sunbeam · Primeiro a câmera inteira, depois o reflexo na lente e por fim o botão do obturador no ritmo da música.](screenshots/ad.png)

*Sunbeam · Primeiro a câmera inteira, depois o reflexo na lente e por fim o botão do obturador no ritmo da música.*

“Mantenha o laranja e suavize o reflexo.” Compare as versões do plano 02 com a foto do produto. Troque só esse detalhe, preservando a abertura e o clique final. Quando a geometria precisar ser exata, use o modelo 3D no estúdio virtual.

### Animação 3D | Planeje o movimento e ilumine a cena

Na prévia do Blender, verifique posições, oclusões e trajetórias de câmera. O modelo sem texturas orienta o enquadramento; a arte final define cores e materiais.

![Estúdio virtual · Primeiro quadro renderizado no Cycles com lente de 50 mm e quadros-chave de câmera em 1 e 96.](screenshots/studio.png)

*Estúdio virtual · Primeiro quadro renderizado no Cycles com lente de 50 mm e quadros-chave de câmera em 1 e 96.*

Importe um arquivo .blend preparado. Anime a órbita da câmera, a rotação do produto ou a passagem da luz. Confira o enquadramento no Workbench, a luz no Eevee e os reflexos no Cycles. Teste seis quadros com os ajustes finais para estimar o tempo de renderização e vincule o clipe ao plano. A modelagem e o rig são feitos no Blender, instalado à parte.

### Montagem e entrega | Do código de tempo ao plano original

Corte clipes, sincronize falas e legendas, misture música e exporte um MP4 local com FFmpeg. A verificação de qualidade leva ao instante e ao plano que precisam de ajuste. Separe a entrega ao cliente do arquivo editável do projeto.

Compare recursos, preços de referência e amostras próprias de modelos de imagem, vídeo, voz, música e linguagem. As imagens são renderizações originais feitas no Blender. Os projetos de exemplo não acompanham o pacote nem avaliam um modelo de geração.

[Comparação de modelos de vídeo, preços de referência e avaliações locais no FrameKeel Studio](screenshots/compare.png)

## Instalação no macOS

Edição comunitária gratuita. Testada em Mac com chip Apple, macOS e Chrome. Interface e guias em sete idiomas. O idioma inicial é o inglês. Altere-o abaixo do logotipo ou nas configurações da tela. O navegador salva sua escolha. Não é preciso ter conta nem chave para começar. A geração na nuvem é cobrada separadamente.

[Node.js 24 LTS](https://nodejs.org/en/download) · [FFmpeg](https://ffmpeg.org/download.html)

Instale o Node.js 24 LTS. Baixe `FrameKeel-Studio.zip` no link acima, não o arquivo `Source code` do GitHub. Clique duas vezes para descompactar. No Terminal, digite `cd` e um espaço, arraste a pasta que contém `start.mjs` para a janela e pressione Enter. Execute os dois comandos abaixo. Não é necessário usar `npm install`.

```sh
node --version
node start.mjs
```

[http://127.0.0.1:5489/](http://127.0.0.1:5489/) · Abra esse endereço no Chrome e deixe o Terminal em execução. O link `Início rápido` na página inicial abre os guias locais. Na próxima vez, execute `node start.mjs` na mesma pasta.

Para verificar e exportar mídias localmente, instale o FFmpeg e o ffprobe e adicione ambos ao PATH. Teste os comandos no mesmo Terminal antes de iniciar o aplicativo. O Blender e o Edge TTS são opcionais e instalados separadamente.

```sh
ffmpeg -version
ffprobe -version
```

## Experimente sem gastar créditos

- Crie um projeto de filme, conecte o roteiro a uma imagem e organize os nós por etapa. Ajuste o zoom, salve e reabra o projeto.
- Abra `Configurações de modelos` → `Comparar modelos` → `Imagens`. Selecione dois modelos e carregue uma amostra local diferente para cada um. A avaliação não inicia nenhuma geração.
- Com um vídeo aprovado, entre em `Produção` → `Linha do tempo`. Adicione o clipe com + e ajuste a duração. Em `Renderizar e exportar` → `Renderizar vídeo localmente`, revise e confirme a exportação local.

## Arquivos e serviços

Opcional: após a primeira execução, edite `$HOME/.ai-video-board-community/providers.env` como texto simples. Preencha apenas suas próprias chaves, como `DEEPSEEK_API_KEY`. Restrinja o acesso com o comando abaixo e reinicie o aplicativo. Não cole chaves nas instruções nem nos nomes dos modelos.

```sh
chmod 600 ~/.ai-video-board-community/providers.env
```

Os projetos ficam no computador. Os recursos online enviam o material necessário ao provedor escolhido. Confira o preço antes de confirmar. Crie a música no site do Suno, baixe a faixa e importe-a. O pacote não inclui contas nem créditos.

Salve o projeto, aguarde a conclusão das tarefas e pressione `Ctrl+C` no Terminal. Antes de atualizar, faça uma cópia privada de toda a pasta `$HOME/.ai-video-board-community/`, que contém projetos e chaves. Não compartilhe essa pasta nem registros privados. Não exponha as portas 5489 e 5490 à internet.

## Solução de problemas

- Se `node --version` falhar, instale o Node.js 24 e reabra o Terminal. Se `start.mjs` não for encontrado, confira a pasta descompactada.
- Se a página não abrir, verifique o Terminal, encerre a instância anterior e veja se as portas 5489 e 5490 estão livres. Use o endereço local em vez de abrir index.html.

FrameKeel Studio · Community v63 · [GitHub](https://github.com/MichaelHong/framekeel) · `THIRD_PARTY.txt`
