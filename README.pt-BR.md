# RetroLABS CF-Z80 Image Studio

[English](README.md) · **Português**

[O que ele faz](#o-que-ele-faz) · [Tipos de cartão](#tipos-de-cartão) · [Telas](#telas) · [**Manual de uso**](#manual-de-uso) · [Download](#download) · [Situação](#situação)

**Crie, edite, leia e grave imagens de cartão CompactFlash para a interface [CF-Z80](https://github.com/joseluizmartins/CF-Z80-RetroLABS): TRS-80, máquinas CP/M, ZX81 e ZX Spectrum, num programa só.**

JL Martins · Luiz Pacheco · RetroLABS · 2026

![Janela principal: uma imagem de disquete à esquerda e o cartão CF à direita](docs/screenshots/main_pt.png)

---

## O que é

A [CF-Z80](https://github.com/joseluizmartins/CF-Z80-RetroLABS) é uma placa que vai no soquete do Z80 de um computador antigo e transforma um cartão CompactFlash no disco rígido dele. Cada família de máquinas usa um formato de cartão próprio: volumes LDOS no TRS-80, drives CP/M no Altos e no Poly, fatias de 512 KB no Sistema 600, áreas de programas no ZX81 e no Spectrum.

O Image Studio é o programa de computador que prepara esses cartões. Você abre uma imagem de disquete de um lado e uma imagem de cartão do outro, e copia os arquivos. Com a imagem pronta, o programa grava um cartão CF de verdade, num leitor USB, e confere cada byte. (A janela do programa se chama *RetroLABS Storage Studio*.)

## O que ele faz

- **Um programa para todos os tipos de cartão da CF-Z80.** Ele reconhece sozinho o tipo de um cartão aberto e, num cartão novo, pergunta para qual máquina ele é.
- **Lê as imagens de disquete que as pessoas têm de verdade:** IMG, HFE, IMD, JV1, JV3, DMK e DSK. Decodifica FM e MFM, descobre a geometria e lê os arquivos de TRSDOS 1.3, LDOS, TRSDOS 2.x, NEWDOS/80, DIGDOS e CP/M 2.2 (o formato do disco é detectado pelo diretório).
- **Copia arquivos entre eles.** Antes de gravar, confere espaço livre, conflitos de nome e as regras de nome de cada sistema. A cópia é tudo ou nada: se um arquivo falhar, nada muda.
- **Gerencia os volumes do cartão:**
  - criar (só LDOS), renomear (só LDOS), formatar, clonar, exportar, importar e excluir (só LDOS);
  - nos cartões CP/M, o drive A: (ou a fatia 0) guarda o sistema que dá o boot e fica protegido.
- **Grava a imagem direto num cartão CF** no leitor USB, com barra de progresso. Depois lê o cartão de volta, compara cada byte e, no fim, pergunta se você quer ejetar.
- **Lê um cartão CF para um arquivo de imagem,** sem gravar nada nele. Setores ilegíveis são tentados de novo, um a um. O programa diz o que encontrou no cartão: um cartão CF-Z80, um cartão formatado pelo Windows, um cartão apagado… Se alguém formatou o cartão no Windows por engano, ele refaz o cabeçalho CF-Z80 **numa cópia** e os volumes LDOS voltam.
- **Verificar** confere a estrutura do cartão (tabela de alocação, diretório, volumes) antes de salvar.
- **Português ou inglês,** escolhido na tela de abertura.

### Seguro por princípio

- **A imagem aberta nunca é alterada.** Toda edição acontece na memória; *Salvar como…* sempre grava um arquivo novo.
- **As operações são transacionais** e podem ser desfeitas, passo a passo.
- **O volume de boot é protegido.** As ações que apagam pedem confirmação, e a gravação do cartão pede duas vezes.
- **Só discos externos e removíveis aparecem para gravação.** O disco do sistema nunca aparece na lista.
- **Tudo roda no seu computador.** A interface conversa só com um pequeno servidor interno em 127.0.0.1, protegido por um código de sessão.

## Tipos de cartão

| Tipo de cartão | Máquinas | Organização |
| --- | --- | --- |
| TRS-80 · LDOS 5.3.1 | CP-300, CP-500, DGT-100/1000, TRS-80 Model I e III, Sysdata JR III, Dismac D-8000 e clones | 8 volumes de 12,6 MiB; o :0 é o de boot |
| Altos 5-15 · CP/M 2.2 | Altos 5-15 | drives A: a D:, de 8 MB |
| Poly 901 / Altos ACS8000 · CP/M 2.2 | Polymax Poly 901 (ACS8000 e Poly 201 a confirmar) | drives A: a D:, de 8 MB |
| Altos ACS8000 · MP/M II *(provisório)* | Altos ACS8000 | drives A: a D:, de 8 MB, ainda sem sistema |
| Sistema 600 / SuperBrain · CP/M 2.2 | Prológica Sistema 600, Intertec SuperBrain | 8 fatias de 512 KB, cada uma um disquete QD de 350 KB |
| ZX81 / Ringo | Ringo R-470 e a família ZX81 | programas `.P` e 64 vagas para o SAVE feito na máquina |
| ZX Spectrum / TK-90X | TK-90X e a família Spectrum | arquivos `.TAP` e uma área para o SAVE feito na máquina |

## Telas

| | |
| --- | --- |
| ![Tela de abertura com a escolha do idioma](docs/screenshots/splash_pt.png) | ![Novo cartão: escolha da máquina](docs/screenshots/newcard_pt.png) |
| **Abertura**: versão, créditos e escolha do idioma | **Novo cartão**: escolha da máquina onde ele vai ser usado |
| ![Menu Volume](docs/screenshots/menu_pt.png) | ![Gravando um cartão CF](docs/screenshots/burn_pt.png) |
| **Menus**: o menu *Volume* acompanha o tipo do cartão (Volume, Drive, Fatia) | **Gravando um cartão CF**: grava, lê de volta e compara (captura feita com um cartão simulado) |

## Manual de uso

### 1. Primeira abertura

Na primeira vez, o programa pergunta o idioma: clique em 🇧🇷/🇵🇹 **Português** ou 🇺🇸/🇬🇧 **English** e depois em **Começar**. A escolha fica gravada. Para trocar depois, use **Ajuda › Idioma**.

No Windows o programa abre na própria janela. No Mac ele abre uma janela do Terminal, que mantém o programa rodando, e mostra a interface no navegador. Para fechar, use **Arquivo › Encerrar**.

### 2. A janela

| Área | Para que serve |
| --- | --- |
| **Menus** (barra de cima) | Tudo o que o programa faz, um assunto por menu: **Arquivo** (a imagem do cartão no computador, e a origem), **Editar** (arquivos), **Volume** (o volume selecionado; nos cartões CP/M ele se chama **Drive** ou **Fatia**), **Cartão CF** (o cartão físico no leitor USB), **Ferramentas** e **Ajuda** |
| **Barra de ferramentas** | O que mais se usa: Novo cartão, Abrir cartão, Salvar como…, Gravar no cartão CF…, Desfazer, Verificar |
| **Lateral esquerda** | O tipo do cartão (e as máquinas que usam esse tipo), a lista de volumes e as ações do volume selecionado |
| **Origem** (centro) | De onde você copia: uma imagem de disquete, outro cartão ou arquivos do computador |
| **Destino** (direita) | Os arquivos do volume marcado como **DESTINO** na lateral: para onde você copia |
| **Rodapé** | A última mensagem e os atalhos do painel em que você está |

O botão direito (no Mac, clique com Control) num arquivo ou num volume abre o menu daquele item.

### 3. Criar ou abrir um cartão

- **Novo cartão:** escolha a máquina onde o cartão vai ser usado. Para TRS-80 (LDOS), Altos, Poly e Sistema 600, o cartão novo já vem com o sistema operacional. Marque *Manter os arquivos do modelo* para levar também os utilitários do cartão de referência. *Usar outro modelo…* parte de uma imagem de cartão sua.
- **Abrir cartão:** abre uma imagem de cartão existente (`.img`), e o programa reconhece o tipo sozinho. **O arquivo aberto nunca é alterado:** as mudanças ficam na memória até você salvar um arquivo novo.
- **Arquivo › Abrir recente** lista os últimos cartões e origens abertos.

### 4. Escolher a origem

No painel **Origem**:
- **Abrir imagem…** abre uma imagem de disquete (IMG, HFE, IMD, JV1, JV3, DMK, DSK) ou outro cartão CF-Z80. A linha de resumo mostra o formato, a geometria, o sistema de arquivos e o número de arquivos. **Detalhes** mostra o relatório completo da mídia (também em **Ferramentas › Detalhes da mídia de origem**).
- **Arquivos…** e **Pasta…** carregam arquivos comuns do computador, como `.CMD`, `.COM`, `.P` ou `.TAP`.
- Você também pode arrastar arquivos ou imagens da área de trabalho e soltar no painel.

Se uma imagem não puder ser lida, o programa diz o motivo: proteção contra cópia, disco só formatado, disco de boot sem sistema de arquivos ou disco danificado.

### 5. Copiar arquivos para o cartão

1. Na lateral, clique no volume que vai receber os arquivos. Ele ganha a etiqueta **DESTINO**.
2. Na Origem, selecione os arquivos (clique, Ctrl+clique, Shift+clique, ou **Ctrl+A** para todos).
3. Clique em **Copiar →** (ou **F5**, clique duplo, ou arraste os arquivos para o Destino).
4. Antes de gravar qualquer coisa, abre um resumo com:
   - o espaço necessário e o espaço disponível;
   - os nomes propostos, quando um nome não cabe na regra do destino (nomes 8.3 no LDOS e no CP/M; no CP/M, `3/NOME.EXT` vai para a área de usuário 3);
   - o que fazer com arquivos que já existem: renomear (NOME1, NOME2…), ignorar ou substituir.
5. Confirme. A cópia é tudo ou nada: se um arquivo falhar, nada é gravado.

Arquivos de sistema da origem (SYS, DCT, DVR, FI1) não podem ser copiados: deixe-os fora da seleção. Nos cartões ZX81 e Spectrum, só entram arquivos `.P` e `.TAP` válidos.

### 6. Mexer nos arquivos do cartão

No painel **Destino**, ou no menu **Editar**:
- **Renomear** (F2) e **Excluir** (Del).
- **Extrair…** salva os arquivos selecionados no computador. Também funciona na Origem.
- **Hex** (F3) mostra os primeiros 8.192 bytes de um arquivo.
- **Limpar…** exclui todos os arquivos do volume (no LDOS, os arquivos de sistema ficam).
- **Filtro** (a caixa acima de cada lista) mostra só os nomes que contêm o texto digitado.

### 7. Gerenciar os volumes

Selecione um volume na lateral. As ações dele aparecem embaixo da lista, no menu **Volume** e no botão direito:

| Ação | TRS-80 (LDOS) | Cartões CP/M | ZX81 / Spectrum |
| --- | --- | --- | --- |
| **Criar** um volume numa posição livre (*limpo*, só com BOOT/SYS e DIR/SYS, ou com os arquivos de sistema do :0) | ✓ | — drives fixos | — volume único |
| **Renomear** | ✓ | — o CP/M não tem nome de volume | — |
| **Formatar** (diretório vazio) | ✓ | ✓ | — |
| **Clonar** para outra posição | ✓ | ✓ | — |
| **Exportar** para um arquivo / **Importar** (substituir) | ✓ `.vol` | ✓ `.cpm` | — |
| **Excluir** o volume | ✓ | — use Formatar | — |
| **Usar como origem** (copiar entre volumes) | ✓ | ✓ | — |

O volume de boot (o :0 no LDOS; o drive A: ou a fatia 0 nos cartões CP/M) é protegido: não pode ser formatado, substituído nem excluído.

Se um cartão pode ser lido como mais de um tipo compatível (por exemplo, um cartão do Poly 901 ou do Altos ACS8000), **Ferramentas › Tratar o cartão como** troca o tipo. Os dados do cartão não mudam; muda só o que o programa mostra e cria.

### 8. Conferir e salvar

- **Verificar** confere a estrutura do cartão (cabeçalho, tabela de alocação, diretório, cada volume) e lista os problemas encontrados.
- **Ferramentas › Salvar relatório completo…** salva um relatório em texto sobre o cartão.
- **Salvar como…** (Ctrl+S) grava o cartão editado num arquivo **novo** e pergunta o nome. No Windows abre a janela normal de salvar; no Mac o arquivo vai para a pasta de downloads do navegador.
- **Desfazer** (Ctrl+Z) volta as últimas mudanças, passo a passo, enquanto o cartão não for salvo. **Ferramentas › Histórico de operações** mostra o que foi feito.

### 9. Gravar um cartão CF

1. Coloque o cartão CF num leitor USB e escolha **Gravar no cartão CF…**
2. Só aparecem discos externos e removíveis. Um cartão menor que a imagem aparece, mas não pode ser escolhido. Um leitor sem cartão (ou com um cartão que não responde) aparece com um aviso.
3. Escolha o cartão, marque *Entendo que todo o conteúdo do cartão escolhido será apagado* e confirme de novo na segunda janela.
4. Responda ao pedido do sistema: a janela do UAC no Windows, a senha de administrador no Mac.
5. Duas barras mostram o andamento: **1. Gravação** e depois **2. Conferência**, que lê o cartão de volta e compara cada byte.
6. No fim, escolha se quer ejetar o cartão.

> Feche as janelas do Explorador de Arquivos abertas no cartão antes de gravar. Depois da gravação, o Windows pode oferecer formatar o disco, porque não conhece o formato da CF-Z80: clique em **Cancelar**. No Mac, escolha **Ignorar** ou **Ejetar**, nunca **Inicializar**.

### 10. Ler um cartão CF (cópia de segurança e recuperação)

**Cartão CF › Ler cartão CF…** copia um cartão para um arquivo de imagem. **O cartão só é lido.**
- A imagem fica em **Documentos › RetroLABS › Leituras**. Nada é sobrescrito: um nome repetido ganha _2, _3…
- Normalmente o programa lê os primeiros 256 MB, onde ficam todos os formatos da CF-Z80. Marque *Ler o cartão inteiro* só para recuperar outros conteúdos.
- Setores com erro são tentados de novo, um a um. Os que não se leem ficam zerados na imagem e aparecem no relatório.
- No fim, o programa diz o que encontrou: um cartão CF-Z80 de tal tipo, um cartão formatado pelo Windows ou por outro aparelho, um cartão apagado ou um conteúdo desconhecido.
- **Abrir no Studio** abre a imagem lida. Se o começo do cartão foi sobrescrito (por exemplo, por uma formatação no Windows) mas os volumes LDOS continuam lá, **Abrir com o cabeçalho refeito** refaz o cabeçalho CF-Z80 **numa cópia**. Depois use **Verificar**, e salve o resultado ou grave num cartão bom.

### 11. Atalhos de teclado

| Teclas | Ação |
| --- | --- |
| Ctrl+O · Ctrl+S | Abrir cartão · Salvar como |
| Ctrl+Z | Desfazer |
| F5 | Copiar os arquivos selecionados da origem para o destino |
| F2 · Del | Renomear · Excluir (destino) |
| F3 | Ver o arquivo selecionado em hex |
| Ctrl+A · Esc | Selecionar tudo · Limpar a seleção (no painel em que você está) |
| F10 ou Alt | Abrir os menus; depois, setas, Enter e Esc |

No Mac, use ⌘ no lugar de Ctrl. **Ajuda › Atalhos de teclado** mostra esta lista dentro do programa.

### 12. Se algo der errado

- **O cartão não aparece na lista:** confira se o leitor mostra o cartão no Explorador do Windows ou no Finder do Mac, experimente outra porta USB e olhe os pinos do leitor. Um único pino torto já impede a leitura.
- **"O leitor não detecta cartão":** o cartão está ausente, mal encaixado ou com defeito, ou o leitor tem problema.
- **A máquina não dá boot pelo cartão:** use **Verificar** na imagem e **Ler cartão CF…** para ver o que realmente está gravado no cartão.
- **O Windows oferece formatar o cartão:** é normal com cartões da CF-Z80; clique em **Cancelar**.

## Download

| Sistema | Arquivo | Situação |
| --- | --- | --- |
| **Windows 10 / 11, 64 bits** | **[RetroLABS_Image_Studio_1.0-RC22_Windows_x64.exe](download/RetroLABS_Image_Studio_1.0-RC22_Windows_x64.exe?raw=1)** (12 MB) | Candidato a versão final 1.0 RC22 |
| macOS 11 ou mais novo, Apple Silicon | — | Em breve |

- **Não precisa instalar.** Baixe o `.exe` e dê duplo clique. Ele abre na própria janela e precisa do Microsoft Edge WebView2, que já vem no Windows 11 e no Windows 10 atualizado. Sem o WebView2, o programa avisa e abre no navegador.
- **SmartScreen do Windows:** o programa ainda não tem assinatura digital, então o Windows pode mostrar *"O Windows protegeu o computador"*. Clique em **Mais informações › Executar assim mesmo**.
- **Para conferir o download:** o SHA-256 está em [`download/SHA256SUMS.txt`](download/SHA256SUMS.txt):
  `dd341253c9ffb5d2bfe379974f6469c4917de4cc46438141203d99658dc882de`.
  No PowerShell: `Get-FileHash .\RetroLABS_Image_Studio_1.0-RC22_Windows_x64.exe`.
- Gravar e ler cartões CF pede permissão de administrador (a janela do UAC). Nada mais precisa disso.
- O programa guarda só as configurações (idioma, arquivos recentes) na sua pasta de usuário. As imagens lidas dos cartões vão para *Documentos › RetroLABS › Leituras*.

## Situação

O programa é um **candidato a versão final**, em teste.

- **Testado no hardware real:** um cartão LDOS criado pelo programa, e gravado no cartão CF pelo próprio programa, dá boot num Prológica CP-300.
- **Conferido com ferramentas independentes:**
  - os cartões CP/M com o `cpmtools` (`fsck.cpm`, `cpmls`, `cpmcp`);
  - os cartões ZX81 e Spectrum byte a byte contra as ferramentas de cartão do próprio projeto CF-Z80.
- **Ainda falta testar na bancada:** os cartões CP/M no Altos 5-15 e no Poly 901, e os cartões ZX81/Spectrum no Ringo e no TK-90X.

Nos testes, use um **cartão reserva**. Depois da gravação, o Windows pode oferecer formatar o disco, porque não conhece o formato da CF-Z80: clique em **Cancelar**.

## A interface CF-Z80

A placa, a filosofia (intervenção mínima e reversível na máquina original) e a lista de computadores atendidos estão na página do projeto: **[CF-Z80 — RetroLABS](https://github.com/joseluizmartins/CF-Z80-RetroLABS)**.

## Créditos

- **Projeto CF-Z80:** JL Martins e Luiz Pacheco, RetroLABS.
- **Componentes de terceiros:**
  - Go e golang.org/x/sys (licença BSD);
  - go-webview2, de John Chadwick (MIT);
  - purego, da Ebitengine (Apache 2.0).

© 2026 RetroLABS. Todos os direitos reservados. O código-fonte ainda não está publicado.
