<div align="center">

<img src="docs/imagens/banner.png" alt="L.A. Rush em português do Brasil" width="100%">

# L.A. Rush — Tradução PT-BR

**Tradução para português do Brasil do L.A. Rush de PlayStation 2 (versão americana).**

[![Baixar o patch](https://img.shields.io/github/v/release/SaveSincero/la-rush-traducao-ptbr?include_prereleases&label=baixar%20o%20patch&style=for-the-badge&color=F97316)](https://github.com/SaveSincero/la-rush-traducao-ptbr/releases/latest)
![Plataforma](https://img.shields.io/badge/PlayStation%202-USA-1f6feb?style=for-the-badge)
![Idioma](https://img.shields.io/badge/idioma-PT--BR-009c3b?style=for-the-badge)
[![Downloads](https://img.shields.io/github/downloads/SaveSincero/la-rush-traducao-ptbr/total?style=for-the-badge&color=B91C1C&label=downloads)](https://github.com/SaveSincero/la-rush-traducao-ptbr/releases)

Tradução do canal **[Save Sincero](https://www.youtube.com/@SaveSincero)**.

[Mídia](#-mídia) · [Baixar](#-baixar) · [Qual ISO usar](#-qual-iso-usar) · [Como aplicar](#%EF%B8%8F-como-aplicar) · [Como jogar](#%EF%B8%8F-como-jogar) · [Limitações](#%EF%B8%8F-limitações-conhecidas) · [Dúvidas](#-dúvidas-frequentes) · [Relatar problema](#-encontrou-um-problema)

</div>

---

## 🎮 O que vem traduzido

- **Legendas da história**: 269 falas das cenas, das ligações e da oficina West Coast Customs.
- **Menus, dicas, objetivos e resultados**: 608 textos.
- **Textos desenhados em imagem**: as frases das fotos dos bairros e o visor do celular.
- **Avisos da tela durante as provas**, como *Volta*, *Vel. Mínima* e *Novo Recorde!* (só no patch **Completo**).
- **Acentos funcionando** em todos os textos.
- **As vozes continuam em inglês.** Só os textos mudam.

## 🎬 Mídia

<div align="center">

<a href="docs/video/la-rush-ptbr.mp4"><img src="docs/video/la-rush-ptbr.webp" alt="Vídeo do L.A. Rush em português: corrida, menus, cenas legendadas, ligações e provas" width="720"></a>

*Clique para abrir o vídeo em alta qualidade (39 segundos, sem som).*

</div>

### Fotos

| | |
|:---:|:---:|
| <img src="docs/imagens/01-menu.png" width="420"><br>Menu principal | <img src="docs/imagens/02-corrida-rapida.png" width="420"><br>Corrida rápida e frase do bairro |
| <img src="docs/imagens/03-legenda-cena.png" width="420"><br>Legendas das cenas | <img src="docs/imagens/04-legenda-cor.png" width="420"><br>Cores por personagem |
| <img src="docs/imagens/05-cruzeiro.png" width="420"><br>Avisos da prova (patch Completo) | <img src="docs/imagens/06-resultado.png" width="420"><br>Tela de resultado |

## 📥 Baixar

Na página de **[versões (Releases)](https://github.com/SaveSincero/la-rush-traducao-ptbr/releases/latest)**, baixe **um** dos dois patches:

| | Completo | RetroAchievements |
|---|:---:|:---:|
| **Arquivo** | `LA.Rush.USA.PT-BR.v1.0.1.Completo.xdelta` | `LA.Rush.USA.PT-BR.v1.0.1.RetroAchievements.xdelta` |
| Legendas, menus, fotos e celular | ✅ | ✅ |
| Avisos da tela (*Volta*, *Vel. Mínima*, *Polegadas*...) | ✅ | ❌ em inglês |
| Conquistas do RetroAchievements | ❌ | ✅ |

**Na dúvida:** quer o máximo em português? Use o **Completo**. Joga por conquistas? Use o **RetroAchievements**.

> [!IMPORTANT]
> O patch **não contém o jogo**. Você precisa da sua própria cópia do L.A. Rush americano, em ISO, feita a partir do seu disco.

## 💿 Qual ISO usar

O patch só funciona nesta versão exata:

| | |
|---|---|
| **Jogo** | L.A. Rush (USA) |
| **Código** | SLUS-21112 |
| **Tamanho** | 4.085.874.688 bytes |
| **CRC32** | `C783B04A` |
| **MD5** | `fbf0c90134fa846f2a04616e2f02848d` |
| **SHA-1** | `c03968b225f0b9cde83ed118468eb3ebd961f227` |

Para conferir o MD5 no Windows, abra o PowerShell na pasta da ISO e rode:

```powershell
Get-FileHash "L.A. Rush (USA).iso" -Algorithm MD5
```

Versão europeia (PAL) ou ISO modificada não servem.

## 🛠️ Como aplicar

### Jeito fácil: Delta Patcher (Windows)

1. Baixe o **[Delta Patcher](https://github.com/marco-calautti/DeltaPatcher/releases)** e abra o programa.
2. Em **Original file**, escolha a ISO do L.A. Rush americano.
3. Em **XDelta patch**, escolha o patch que você baixou.
4. Clique em **Apply patch**.

> [!TIP]
> Faça uma cópia da ISO antes. O Delta Patcher grava a tradução por cima do arquivo escolhido.

### Pela linha de comando (xdelta3)

```
xdelta3 -d -s "L.A. Rush (USA).iso" "LA.Rush.USA.PT-BR.v1.0.1.Completo.xdelta" "L.A. Rush (USA) PT-BR.iso"
```

A ISO traduzida tem o mesmo tamanho da original. Para conferir se deu certo:

| Patch | MD5 da ISO traduzida |
|---|---|
| **Completo** | `331a3772bc73299019673859a808e7e6` |
| **RetroAchievements** | `11b0b3f8f55445395db0abab7bb1f918` |

## ▶️ Como jogar

1. Abra a ISO traduzida no **[PCSX2](https://pcsx2.net/)**.
2. Pronto: o jogo já abre em português. Não há opção de idioma para mudar.

> [!WARNING]
> Não carregue *save states* feitos no jogo em inglês: eles trazem os textos em inglês de volta. Os saves normais, do memory card, não são alterados pelo patch.

## ⚠️ Limitações conhecidas

- Os avisos legais do começo continuam em inglês, porque são um vídeo.
- Palavras desenhadas no mapa, como *(RESIDENTIAL)*, continuam em inglês.
- Nomes de carros, marcas, bairros e músicas não foram traduzidos.
- O ponto do "i" aparece um pouco para a esquerda em algumas letras. É assim na fonte original do jogo.
- O modo de dois jogadores foi traduzido, mas ainda não foi testado.

## ❓ Dúvidas frequentes

<details>
<summary><b>O Delta Patcher deu erro de checksum. E agora?</b></summary>

A sua ISO não é a versão exata que o patch espera. Confira o MD5 na seção [Qual ISO usar](#-qual-iso-usar).
</details>

<details>
<summary><b>Por que existem dois patches?</b></summary>

O RetroAchievements reconhece o jogo pelo programa principal do disco. Alguns avisos da tela ficam guardados dentro desse programa, então traduzi-los faz o jogo deixar de ser reconhecido. O patch **RetroAchievements** não mexe no programa.
</details>

<details>
<summary><b>Posso trocar de um patch para o outro?</b></summary>

Pode. Aplique o outro patch na ISO **original**, nunca na que já está traduzida.
</details>

<details>
<summary><b>As vozes ficam em português?</b></summary>

Não. A tradução cobre só os textos e as legendas.
</details>

<details>
<summary><b>Funciona no PS2 de verdade?</b></summary>

A ISO traduzida tem o mesmo tamanho e a mesma estrutura da original, então deve rodar onde a original roda. Os testes foram feitos só no PCSX2.
</details>

<details>
<summary><b>Encontrei um erro de tradução.</b></summary>

[Abra uma issue](https://github.com/SaveSincero/la-rush-traducao-ptbr/issues/new/choose) em **Erro de tradução**, com uma foto da tela e o texto certo.
</details>

## 🐞 Encontrou um problema?

Veja antes as [dúvidas frequentes](#-dúvidas-frequentes). Se não resolver, **[abra uma issue](https://github.com/SaveSincero/la-rush-traducao-ptbr/issues/new/choose)** e escolha o tipo:

| Tipo | Quando usar |
|---|---|
| **Algo não funciona** | Erro no patch, legendas que não aparecem ou travamento |
| **Erro de tradução** | Texto errado, estranho, cortado ou em inglês |
| **Sugestão** | Ideias para melhorar a tradução ou as instruções |

> [!CAUTION]
> Não envie a ISO nem arquivos do jogo na issue.

## 📝 Versões

Veja o [CHANGELOG](CHANGELOG.md).

## 👤 Créditos

Tradução por **[Save Sincero](https://github.com/SaveSincero)** (LamarcKz).

## ⚖️ Aviso legal

Projeto de fã, sem fins lucrativos e sem ligação com a Midway, com os atuais donos dos direitos do jogo ou com a Sony Interactive Entertainment. L.A. Rush e as marcas citadas pertencem aos seus donos. Este repositório distribui apenas patches com as diferenças da tradução: **o jogo não é distribuído**. Use o patch só com uma cópia do jogo que você possui.
