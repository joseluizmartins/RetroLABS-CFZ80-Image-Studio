# RetroLABS CF-Z80 Image Studio

[English](README.md) · **Português**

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

## Download

**Em breve.** O programa vai ser publicado nesta página, em *Releases*.

| Sistema | Como roda |
| --- | --- |
| Windows 10 / 11, 64 bits | Na própria janela. Precisa do Microsoft Edge WebView2, que já vem no Windows 11 e no Windows 10 atualizado. Sem ele, o programa abre no navegador |
| macOS 11 ou mais novo, Apple Silicon | Pelo Terminal, com a interface no navegador |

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
