# Guia de Marca — Viminas Vidros Especiais

Repositório oficial da identidade visual da Viminas. É a **fonte normativa** da
marca: o manual de 2021 em formato legível, as 17 páginas renderizadas e os
arquivos de logotipo autorizados para uso.

Nenhuma peça, aplicação ou interface da Viminas deve usar logotipo, cor ou
tipografia obtidos de outro lugar — apresentação antiga, site, e-mail, cópia de
outro projeto ou reconstrução feita por IA. Se não veio deste repositório, não é
material oficial.

---

## Sumário

- [O essencial em um minuto](#o-essencial-em-um-minuto)
- [Estrutura do repositório](#estrutura-do-repositório)
- [Referência rápida](#referência-rápida)
- [Qual arquivo de logotipo usar](#qual-arquivo-de-logotipo-usar)
- [O que nunca fazer](#o-que-nunca-fazer)
- [Como usar em projetos de software](#como-usar-em-projetos-de-software)
- [Estado atual dos arquivos](#estado-atual-dos-arquivos)
- [Como contribuir](#como-contribuir)
- [Uso e propriedade](#uso-e-propriedade)
- [Créditos e referências](#créditos-e-referências)

---

## O essencial em um minuto

| Item | Valor |
|---|---|
| Azul institucional | `#1376AF` — Pantone 2383 c |
| Azul institucional secundário | `#1B8FC9` — Pantone P 109-6 c |
| Tipografia | **Montserrat** |
| Borda de respiro | `1 cm` livre nos quatro lados |
| Redução mínima — impressão | `30 mm` |
| Redução mínima — digital | `85 px` |
| Versões autorizadas | Original (cor), monocromática negativa (branca), monocromática positiva (preta) |
| Documento normativo | [`Manual_Marca_Viminas_2021_markdown/Manual_Viminas_2021.md`](Manual_Marca_Viminas_2021_markdown/Manual_Viminas_2021.md) |

> **Atenção:** os arquivos PNG entregues hoje reproduzem o azul em `#287CB3`, e
> não em `#1376AF`. Em meio digital, use o HEX institucional no código (CSS,
> tokens, gráficos) e o arquivo apenas para o logotipo. Detalhes em
> [Estado atual dos arquivos](#estado-atual-dos-arquivos).

---

## Estrutura do repositório

```
guia-marca-viminas/
├── README.md                                  ← este arquivo
├── Modelos_Apresentacao/2027/                 ← modelo de PowerPoint 2027 (.potx e .pptx)
└── Manual_Marca_Viminas_2021_markdown/        ← material sincronizado nos projetos
    ├── Manual_Viminas_2021.md                 ← manual completo (documento normativo)
    ├── images/                                ← 21 arquivos de apoio visual
    │   ├── page-01.png … page-17.png          ← as 17 páginas do manual, 100 dpi
    │   ├── foto_carro.png                     ← foto da pág. 11, 300 dpi
    │   ├── foto_janela_hotel.png              ← foto da pág. 11, 300 dpi
    │   ├── foto_atrio_vidro.png               ← foto da pág. 11, 300 dpi
    │   └── contato_logos.png                  ← índice visual dos 9 logotipos
    └── Logos_VIMINAS/                         ← 9 arquivos de logotipo
        ├── Logo Vertical - Azul Cobalto.png
        ├── Logo horizontal - Azul Cobalto.png
        ├── Logo vertical BRANCA.png
        ├── Logo horizontal branca .png
        ├── Logo Vertical -  Branca com Azul Cobalto.png
        ├── Logo horizontal - Branca com fundo Azul Cobalto.png
        ├── Logo Vertical - Azul Cobalto com branca.png
        ├── Logo vertical BRANCA.jpg           ← redundante — não usar
        └── Logo Vertical - Preto.jpg          ← fora de especificação — não usar
```

O manual em Markdown existe para ser **lido por pessoas e por agentes de IA**
durante o desenvolvimento. É por isso que o formato é texto e não PDF: o agente
consegue consultar a regra enquanto constrói a interface.

> Alguns nomes de arquivo contêm espaços — inclusive **espaço antes da extensão**
> (`Logo horizontal branca .png`) e **espaço duplo**
> (`Logo Vertical -  Branca com Azul Cobalto.png`). Em linha de comando use
> aspas; em URLs, `%20`. Há proposta de padronização em
> [Estado atual dos arquivos](#estado-atual-dos-arquivos).

---

## Referência rápida

### Paleta principal — pág. 05

| Pantone | HEX | RGB | CMYK |
|---|---|---|---|
| Pantone 2383 c | `#1376AF` | 19, 118, 175 | 87% 48% 9% 0% |
| Pantone P 109-6 c | `#1B8FC9` | 27, 143, 201 | 78% 32% 3% 0% |
| Pantone 000 c | `#FFFFFF` | 255, 255, 255 | 0% 0% 0% 0% |
| Pantone 6 c | `#000000` | 0, 0, 0 | 100% 100% 100% 100% |

As duas primeiras são as **cores institucionais** (pág. 06) — as que identificam
a Viminas. As demais paletas do manual (monocromática, tríade e complementares,
págs. 07–08) são de apoio para peças de comunicação e **não substituem** o azul
institucional na assinatura da marca.

### Apresentações

Use o [modelo de PowerPoint 2027](../Modelos_Apresentacao/2027/README.md), já configurado com
as cores, a tipografia e os logotipos deste manual.

### Tipografia — pág. 12

**Montserrat**, de Julieta Ulanovsky. Licença SIL Open Font License 1.1, gratuita
para uso comercial. Disponível em
[fonts.google.com/specimen/Montserrat](https://fonts.google.com/specimen/Montserrat).

O manual apresenta a família em três pesos. Para interfaces digitais, a
recomendação prática é Regular (400) para texto corrido, Semibold (600) para
títulos e Bold (700) para destaque.

### Espaçamento e escala — págs. 03 e 04

| Regra | Valor |
|---|---|
| Borda de respiro | `1 cm` nos quatro lados — equivale à altura e à largura da estrela do símbolo |
| Redução mínima, impressão | `30 mm` |
| Redução mínima, digital | `85 px` |

O manual não define limite **superior**. Como todos os arquivos são raster, o
teto prático é a resolução do próprio arquivo: a horizontal maior chega a
`310 × 130 mm` a 300 dpi. Para fachada, adesivagem, serigrafia ou jateamento em
vidro é necessário arquivo vetorial — que hoje **não existe** neste repositório.

### Formas — págs. 15 e 16

Quadrado (solidez, segurança, ordem), círculo (harmonia, conforto, proteção) e o
**quadrado de extremidades arredondadas**, que combina os dois e é a forma
característica da comunicação Viminas. Em interfaces, isso se traduz em cantos
arredondados — não em cantos vivos nem em elementos totalmente circulares.

---

## Qual arquivo de logotipo usar

| Situação | Arquivo |
|---|---|
| Fundo claro, com cor — vertical | `Logo Vertical - Azul Cobalto.png` |
| Fundo claro, com cor — horizontal | `Logo horizontal - Azul Cobalto.png` |
| Fundo escuro ou saturado — vertical | `Logo vertical BRANCA.png` |
| Fundo escuro ou saturado — horizontal | `Logo horizontal branca .png` |
| Sobre fotografia | `Logo vertical BRANCA.png` em transparência 80%, ou a versão original em modo *multiply* |
| Selo / bloco de assinatura — vertical | `Logo Vertical -  Branca com Azul Cobalto.png` |
| Selo / bloco de assinatura — horizontal | `Logo horizontal - Branca com fundo Azul Cobalto.png` |
| Avatar de rede social (1:1) | `Logo Vertical - Azul Cobalto com branca.png` |
| Monocromática positiva (preta) | **Nenhum arquivo válido disponível** — ver pendência ② |

### Regras de fundo — págs. 10 e 11

| Fundo | Versão |
|---|---|
| Claro e homogêneo, até 10% de saturação | Original, em cor |
| Escuro ou saturado | Monocromática negativa (branca) |
| Fotografia | Transparência 80% ou modo *multiply* |

### Inventário técnico

| Arquivo | Formato | Dimensões | Fundo |
|---|---|---|---|
| `Logo Vertical - Azul Cobalto.png` | PNG RGBA | 1928 × 2372 | transparente |
| `Logo horizontal - Azul Cobalto.png` | PNG RGBA | 3408 × 1222 | transparente |
| `Logo vertical BRANCA.png` | PNG RGBA | 1856 × 2282 | transparente |
| `Logo horizontal branca .png` | PNG RGBA | 3320 × 1192 | transparente |
| `Logo Vertical -  Branca com Azul Cobalto.png` | PNG RGBA | 2246 × 2600 | bloco azul |
| `Logo horizontal - Branca com fundo Azul Cobalto.png` | PNG RGBA | 3662 × 1536 | bloco azul |
| `Logo Vertical - Azul Cobalto com branca.png` | PNG RGBA | 1080 × 1080 | branco |
| `Logo vertical BRANCA.jpg` | JPEG RGB | 1856 × 2282 | preto — **não usar** |
| `Logo Vertical - Preto.jpg` | JPEG RGB | 1080 × 1080 | off-white — **não usar** |

> Cuidado com dois nomes quase espelhados que designam coisas opostas:
> `Azul Cobalto com branca` é a marca **azul sobre fundo branco**;
> `Branca com Azul Cobalto` é a marca **branca sobre bloco azul**.

---

## O que nunca fazer

Do manual, pág. 14 — o logotipo não deve ser alterado em cores, diagramação ou
proporções:

- ❌ Alterar a cor do logotipo
- ❌ Alterar a construção — remover o símbolo, isolar o texto, recompor elementos
- ❌ Rotacionar
- ❌ Distorcer, esticar ou achatar (sempre redimensione com proporção travada)

E, por decorrência das regras de operação deste repositório:

- ❌ Recortar o logotipo de um PDF, de uma apresentação ou de captura de tela
- ❌ Pedir a uma IA que desenhe, redesenhe ou vetorize a marca
- ❌ Recolorir um arquivo existente para produzir uma variante que não existe
- ❌ Editar arquivos deste repositório dentro de um projeto — a correção é feita
  aqui, por Pull Request, e volta aos projetos pela sincronização

---

## Como usar em projetos de software

Aplicações desenvolvidas na Viminas não copiam o material de marca à mão: elas o
**sincronizam deste repositório por Pull Request**, seguindo a Seção 2.2 do
`VIMINAS_DEV_SKILL.md`. O procedimento está documentado no Anexo F daquele
arquivo, com scripts prontos para Linux/macOS e Windows.

O fluxo, em resumo:

1. O script busca apenas a pasta `Manual_Marca_Viminas_2021_markdown/`, por
   *sparse checkout*, sem histórico;
2. Cria a branch `chore/atualizar-material-marca-AAAA-MM-DD` **no repositório do
   projeto**;
3. Substitui integralmente a pasta `marca/` do projeto — nunca mescla parcial;
4. Grava `marca/VERSAO.md` com o commit de origem, as datas e o responsável;
5. Abre o Pull Request para revisão.

```bash
git clone --depth 1 --filter=blob:none --sparse \
  https://github.com/viminas-ti/guia-marca-viminas.git /tmp/marca-src
git -C /tmp/marca-src sparse-checkout set Manual_Marca_Viminas_2021_markdown
```

**O fluxo é de mão única.** Projetos leem daqui; nenhum projeto envia código para
este repositório. Precisou de uma variação que não existe? Abra Pull Request
**aqui**, com aprovação de quem responde pela identidade visual — não improvise
no projeto.

O `marca/VERSAO.md` gerado é o que torna a coisa auditável: permite ao Comitê
Técnico verificar, na avaliação da aplicação, qual versão da marca ela aplicou.

### Tokens sugeridos para interfaces

```css
:root {
  --viminas-azul:            #1376AF;  /* Pantone 2383 c — institucional */
  --viminas-azul-claro:      #1B8FC9;  /* Pantone P 109-6 c */
  --viminas-branco:          #FFFFFF;
  --viminas-preto:           #000000;
  --viminas-fonte:           "Montserrat", system-ui, -apple-system, sans-serif;
  --viminas-raio:            8px;      /* quadrado de extremidades arredondadas */
}
```

Em divergência entre estes tokens e o
[manual](Manual_Marca_Viminas_2021_markdown/Manual_Viminas_2021.md), **o manual
prevalece** — e a divergência deve ser comunicada à TI.

---

## Estado atual dos arquivos

Os 9 arquivos de logotipo foram auditados contra as especificações das págs.
05–14. O resultado completo está no
[Anexo A.4 do manual](Manual_Marca_Viminas_2021_markdown/Manual_Viminas_2021.md#a4-auditoria--divergências-encontradas).
Resumo das pendências, em ordem de impacto:

| # | Pendência | Impacto | Situação |
|---|---|---|---|
| ④ | **Não há arquivos vetoriais** (SVG, AI, EPS, PDF) | **Alto** — impede fachada, adesivagem, serigrafia e jateamento em vidro, que exigem contorno vetorial | Aberta |
| ② | `Logo Vertical - Preto.jpg` **não é preto**: o tom medido está na faixa `#48`–`#4B` de marrom-oliva escuro, a ~ΔE₂₀₀₀ 19,7 do preto | **Alto** — a versão monocromática positiva é autorizada pela pág. 09, mas não tem arquivo válido | Aberta |
| ⑤ | Nomenclatura inconsistente: espaços sobrando, capitalização divergente, nomes quase espelhados | Médio — causa erro em servidores web e sistemas *case-sensitive* | Aberta |
| ① | Azul dos arquivos em `#287CB3`, contra `#1376AF` institucional (ΔE₂₀₀₀ 2,44) | Médio — tolerável em impressão (ISO 12647 aceita ≤ 3,5), perceptível lado a lado; em digital não há motivo para o desvio | Aberta |
| ③ | `Logo vertical BRANCA.jpg` é a mesma arte do PNG, com fundo preto queimado e ruído de compressão | Baixo — o PNG resolve | Aberta |

**Enquanto as pendências ① e ② estiverem abertas:**

- Em **código e interfaces**, use `#1376AF` — o HEX institucional, não a cor
  amostrada do PNG;
- Se a peça exigir a marca **em preto**, solicite o arquivo à TI. Não converta o
  `.jpg` existente nem aplique filtro sobre outra versão;
- Para peças em **grande formato**, solicite o vetor antes de aprovar a arte.

Falta ainda a **horizontal monocromática preta**, hoje inexistente em qualquer
formato.

### Convenção de nomes proposta

```
viminas-{vertical|horizontal}-{cor|branca|preta}-{transp|bloco-azul|bloco-branco}.{png|svg}
```

Tudo em minúsculas, sem acentos e sem espaços. A renomeação está pendente de
decisão porque quebra referências existentes; quando ocorrer, será anunciada e
versionada como mudança maior.

### Sobre o sumário do manual

O sumário original (pág. 02) omite a seção **"Versões monocromáticas" (pág. 09)**
e, por isso, aponta a página anterior à correta em quatro entradas. A tabela de
correção está na seção
[Erratas](Manual_Marca_Viminas_2021_markdown/Manual_Viminas_2021.md#erratas-e-notas-de-extração)
do manual. Guie-se pelo fólio impresso, não pelo sumário.

---

## Como contribuir

Toda alteração entra por **Pull Request**. Não há commit direto na branch
principal.

| Tipo de mudança | O que anexar ao PR |
|---|---|
| Novo arquivo de logotipo ou nova variante | Justificativa de uso, arquivo em PNG **e** SVG, e aprovação de quem responde pela identidade visual |
| Correção de arquivo existente | Antes/depois, e qual pendência da tabela acima é resolvida |
| Correção de texto do manual | Referência à página do PDF original de 2021 |
| Ajuste de nomenclatura | Lista dos projetos que referenciam o nome antigo |

Antes de abrir o PR, confirme que:

- [ ] O arquivo respeita a borda de respiro de `1 cm`;
- [ ] O azul é `#1376AF`, quando houver cor;
- [ ] PNGs de logotipo têm **fundo transparente** (canal alpha), salvo as
      variantes de bloco;
- [ ] Não há JPEG novo para logotipo — JPEG não suporta transparência;
- [ ] O nome do arquivo não tem espaço sobrando nem acento.

Mudanças que afetem projetos em andamento devem ser comunicadas à TI, porque cada
aplicação precisará rodar a sincronização para incorporá-las.

---

## Uso e propriedade

A marca **Viminas Vidros Especiais** e todo o material deste repositório são
propriedade da Viminas Vidros Especiais Ltda. O uso é restrito a peças,
aplicações e comunicações da empresa, por colaboradores e parceiros autorizados.

Terceiros — fornecedores, agências, integradores — só podem usar o material
mediante autorização formal, e ficam sujeitos às mesmas regras deste documento.

A tipografia **Montserrat** é licenciada sob a SIL Open Font License 1.1 e não é
propriedade da Viminas. Os sistemas de cor Pantone referenciados no manual
(escalas C, CP, XGC, TCX e TPG) são padrões proprietários da Pantone LLC.

---

## Créditos e referências

**Manual de Identidade da Marca — Viminas Vidros Especiais**, 2021, 17 páginas.
Criação: **Soma Marketing | Creative Studio**.

Conversão do PDF original para Markdown, extração das imagens e auditoria dos
arquivos de logotipo realizadas em agosto de 2026, com registro completo de
método e erratas no próprio
[manual](Manual_Marca_Viminas_2021_markdown/Manual_Viminas_2021.md#erratas-e-notas-de-extração).

Métrica de diferença de cor citada na auditoria: **CIEDE2000** (CIE 142-2001).
Tolerância de reprodução: **ISO 12647-2** — ΔE₂₀₀₀ ≤ 3,5 é a faixa usual de
aceitação em impressão comercial; ≤ 1,0 é tida como imperceptível.

---

**Dúvidas sobre aplicação da marca:** procure a área responsável pela identidade
visual.
**Dúvidas sobre a sincronização em projetos:** procure a TI, ou consulte a Seção
2.2 e o Anexo F do `VIMINAS_DEV_SKILL.md`.
