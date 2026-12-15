[English](README.md) · [简体中文](README.zh-CN.md) · [Español](README.es.md) · [Deutsch](README.de.md) · [Français](README.fr.md) · [العربية](README.ar.md) · **Português**

# FrameKeel Studio

**Do roteiro à tela, plano a plano.** O FrameKeel Studio reúne ferramentas de produção no seu computador para cineastas independentes, equipes de animação e estúdios de publicidade. Se o cliente pedir outra tomada, compare as versões e troque só aquele trecho, preservando o restante da edição.

[Baixar FrameKeel Studio (.zip)](https://github.com/MichaelHong/framekeel/releases/latest/download/FrameKeel-Studio.zip) · [Notas da versão](https://github.com/MichaelHong/framekeel/releases/latest) · [SHA-256](https://github.com/MichaelHong/framekeel/releases/latest/download/SHA256SUMS.txt)

Edição comunitária gratuita. Testada em Mac com chip Apple, macOS e Chrome. Interface e guias em sete idiomas. O idioma inicial é o inglês. Altere-o abaixo do logotipo ou nas configurações da tela. O navegador salva sua escolha. Não é preciso ter conta nem chave para começar. A geração na nuvem é cobrada separadamente.

![Comparação de modelos de vídeo, preços de referência e avaliações locais no FrameKeel Studio](screenshots/compare.png)

## O que você pode fazer

- Transforme o roteiro em ações e planos editáveis. Separe as instruções do quadro inicial, os movimentos de câmera e as notas de continuidade. Reaproveite referências de personagens, cenários e objetos.
- Escolha como produzir cada plano: mova a câmera entre camadas de ilustração, edite material existente ou solicite a geração de vídeo. Com o Blender, ensaie enquadramentos e teste a iluminação de produtos.
- Compare modelos de imagem, vídeo, voz, música e linguagem usando preços de referência e testes A/B com suas próprias amostras.
- Apare clipes, sincronize falas e legendas, misture a música e exporte localmente. Localize problemas pelo tempo exato e separe a entrega ao cliente do arquivo do projeto.

## Instalação no macOS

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

- Abra `Configurações de modelos` → `Comparar modelos` → `Imagens`. Selecione dois modelos e carregue uma amostra local diferente para cada um. A avaliação não inicia nenhuma geração.
- Escolha `Novo projeto de filme` para um filme ou `Anúncio em vídeo` para um anúncio. Os projetos salvos ficam em `Todos os projetos`.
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

FrameKeel Studio · Community v62 · [GitHub](https://github.com/MichaelHong/framekeel) · `THIRD_PARTY.txt`
