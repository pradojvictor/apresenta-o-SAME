# Briefing — apresentação SAME + Lista de Medicamentos

> **Estado:** a seção do Sistema SAME **já foi construída** (agosto/2026). Este arquivo
> deixou de ser uma tarefa e virou o registro de como a apresentação está montada e de
> como refazer as capturas de tela quando o sistema mudar.

---

## 1. O que existe

```
apresentacao/
├── index.html      ← arquivo único, sem build, sem JS
├── img/            ← 34 imagens (.jpg) + qr-apresentacao.svg
└── BRIEFING-SAME.md
```

**26 slides.** Os 8 primeiros vieram do `Apresentação SAME.pdf` (as páginas 9–14, sobre
controle de férias/folgas, ficaram de fora a pedido do autor). Do slide 09 em diante é a
seção do Sistema SAME, escrita a partir da análise do código.

| # | id | Conteúdo |
|---|----|----------|
| 01 | `#capa` | Capa "SAME." |
| 02 | `#indice` | Índice da Lista de Medicamentos |
| 03–08 | `#intro` … `#informacoes` | Lista de Medicamentos |
| 09 | `#same` | Sistema SAME — abertura, números e trilha da seção |
| 10 | `#same-portaria` | Portaria e Recepção |
| 11 | `#same-triagem` | Triagem e Acolhimento |
| 12 | `#same-pront-triagem` | Prontuário de Triagem |
| 13 | `#same-pacientes` | Pacientes |
| 14 | `#same-prontuario` | Prontuário Eletrônico (lista + prontuário aberto) |
| 15 | `#same-evolucao` | Evolução e medicação (gráfico + prescrições) |
| 16 | `#same-agenda` | Agendamento |
| 17 | `#same-farmacia` | Farmácia (ponte com a Lista de Medicamentos) |
| 18 | `#same-producao` | Produção e Relatórios |
| 19 | `#same-coletivos` | Grupos e Reuniões |
| 20 | `#same-eventos` | Eventos |
| 21 | `#same-admin` | Administrativo e acessos |
| 22 | `#same-portal` | Portal do Paciente — entrada, termo, sessão curta |
| 23 | `#same-portal-abas` | As quatro abas: Agenda, Histórico, Remédios, Boletim |
| 24 | `#same-seguranca` | Segurança e dados (LGPD) |
| 25 | `#same-estado` | Estado atual — desenvolvimento concluído, aguardando polimento |
| 26 | `#obrigado` | Encerramento |

---

## 2. ⚠️ Regra das capturas de tela

**Nenhuma imagem da apresentação pode conter dado real de paciente.**

As capturas atuais **não** vieram do banco de produção. Foi criado um banco de
demonstração isolado, `same_demo`, no mesmo PostgreSQL, com pacientes e profissionais
**inteiramente fictícios** (Joana Ribeiro Alencar, Ana Beatriz Moraes etc.). O banco real
`sistema_clinica` não foi tocado.

Refazer as capturas = repetir esse caminho, nunca apontar para o banco real.

> **Isso já quase deu errado uma vez.** Numa rodada de recaptura havia mais de um backend
> no ar; o que segurava a porta 3000 estava no banco **real**, e quatro capturas saíram com
> nomes de pacientes verdadeiros. Foram descartadas antes de virar imagem da apresentação,
> mas o episódio deixou duas regras:
>
> 1. **Rodar o backend de demonstração numa porta própria** (ex.: `PORT=3001`) e apontar o
>    front com `VITE_API_BASE`, em vez de disputar a 3000.
> 2. **Conferir o banco antes de capturar.** O de demonstração tem ~11 pacientes; o real
>    tem 4.304. Se a lista vier com milhares, é o banco errado — aborte.
>
> ```bash
> curl -s -H "Authorization: Bearer $TOKEN" \
>   "http://localhost:3001/prontuarios/lista?pagina=1&por_pagina=4"   # total deve ser ~11
> ```

### Como recriar o ambiente de demonstração

```bash
# 1. banco isolado (as migrations criam o schema inteiro no boot)
psql -h localhost -U postgres -d postgres -c "CREATE DATABASE same_demo;"

# 2. backend apontando para ele (sem token do GitHub, p/ não tocar no gist real)
cd SAME-BACK
DB_NAME=same_demo GITHUB_TOKEN= UPLOAD_DIR=/tmp/uploads-demo npx ts-node src/server.ts

# 3. dados fictícios: ver os seeds usados (profissões, profissionais, pacientes,
#    agenda, prontuário, triagens, portaria, produção)

# 4. front
npm --prefix SAME-FRONT run dev -- --port 5174 --strictPort
```

Logins do ambiente de demonstração (todos fictícios ou espelhando o cadastro do autor):
**matrícula `1000` / `demo1234`** (TOTAL) e a matrícula real do autor, recriada no banco de
demonstração para as telas saírem com o nome dele. O Portal do Paciente entra com o
**paciente de teste `999999` + o CPF dele**.

⚠️ Duas armadilhas de ambiente já pegas aqui:

- **`npm --prefix X run dev -- --port N` não repassa a porta.** Os dois fronts subiram
  trocados (SAME em 5173, portal em 5174) e as capturas saíram da aplicação errada. Use
  `npx --prefix X vite X --port N --strictPort` e **confira o `<title>` de cada porta**.
- **Situação do prontuário só aceita `ruim`, `regular`, `aceitavel`, `bom`, `excelente`**
  (+ `falta`). Um seed com valores inventados (`estavel`, `melhorou`) faz o gráfico de
  evolução aparecer vazio, porque nada mapeia para nota.

### Como as capturas foram tiradas

Não havia Playwright/Puppeteer. Foi usado o **Microsoft Edge headless via CDP**, com um
driver de ~90 linhas sem dependências (Node 24 já tem `WebSocket` global). Três armadilhas
descobertas no caminho, todas com solução no driver:

1. `--window-size` **é ignorado**: a janela nasce 500×800 e o front cai no layout mobile.
   → resolver com **`Browser.setWindowBounds`** depois que uma página real carregou.
2. `Emulation.setDeviceMetricsOverride` acerta o viewport mas **trava o
   `Page.captureScreenshot`** neste Edge. → não usar para capturar (só para *medir* layout).
3. `Page.startScreencast` como alternativa só emite quadro quando há repintura — falha em
   página estática.
4. Reiniciar o Edge a cada lote é instável; **uma instância só** aguenta as 16 telas.

Ordem que funciona: `Page.navigate` → aguarda → `Browser.setWindowBounds` (com repetição até
`innerWidth ≥ 1200`) → injeta a sessão no `localStorage` → navega rota a rota →
`Page.captureScreenshot`.

### Conversão

```bash
# desktop
sips -s format jpeg -s formatOptions 72 --resampleWidth 1100 tela.png --out img/nome.jpg
# celular
sips -s format jpeg -s formatOptions 72 --resampleWidth 480  tela.png --out img/nome.jpg
```

Qualidade 72 (não 82): com as imagens novas, 82 levava a pasta a 2,7 MB. Em 72 o texto das
telas continua legível e o conjunto cabe melhor em rede móvel.

**Sobras não usadas** (prontas, caso queira trocar alguma imagem):
`same-triagem.jpg`, `same-recepcao.jpg`, `same-relatorios.jpg`.

---

## 3. O que a análise do código apurou

Levantado em agosto/2026, lendo o código e consultando o banco de produção (só contagens).

**Stack.** Backend Node + Express 5 + TypeScript sobre PostgreSQL (204 rotas, 60 tabelas,
42 migrations que se aplicam sozinhas no boot). Front React 19 + Vite + TypeScript. Portal do
Paciente é uma aplicação separada. ~8.100 linhas de backend e ~19.900 de front.

**16 módulos no menu**, todos com tela e rotas de verdade: Administrativo, Triagem,
Pacientes, Agendamento, Prontuário Eletrônico, Farmácia, Busca Global, Relatórios (MDAs),
Boletim, Recepção, Portaria, Consolidado, Arquivos, Grupos, Eventos e Reuniões — mais a
Evolução de Triagem e o Prontuário de Triagem.

**Números de produção** (`sistema_clinica`, agosto/2026):

| | |
|---|---|
| Cadastros migrados | 4.304 |
| Triagens migradas | 6.406 |
| Profissionais cadastrados | 26 |
| Registros de prontuário eletrônico | 8 (testes) |

**O ponto honesto da apresentação.** O PDF original dizia "Em produção". **Não está.** O
autor confirmou: o desenvolvimento está concluído e a base foi migrada, mas o sistema
**ainda não entrou em uso** — falta uma rodada de polimento e um domínio com hospedagem.
Os 8 registros de prontuário são de teste, não de atendimento real.

O slide 25 (`#same-estado`) diz isso com essas palavras, e o selo do slide 09 é
"Desenvolvimento concluído · em polimento". **Não reintroduzir "em uso" ou "implantado"
sem o autor confirmar que a virada aconteceu.**

**Integração entre os dois projetos:** o módulo Farmácia lê e escreve o mesmo GitHub Gist
que alimenta o site da Lista de Medicamentos. É o elo entre a primeira e a segunda parte da
apresentação (slide 16).

---

## 4. Como adicionar slides

`index.html` é um arquivo único, sem build e sem JavaScript. Copiar um `<section class="slide">`
e ajustar.

```html
<section class="slide" id="same-exemplo">
  <p class="etiqueta"><span class="num">24</span> Sistema SAME</p>

  <div class="colunas larga">          <!-- `inverte` troca o lado da imagem -->
    <div class="midia desktop">
      <img src="img/same-exemplo.jpg" alt="Descrição objetiva da tela"
           width="1100" height="696" loading="lazy" />
    </div>

    <div>
      <h2 class="display menor">Título</h2>
      <p class="resumo">Abertura.</p>
      <ul class="topicos">
        <li><h3>Subtítulo</h3><p>Explicação.</p></li>
      </ul>
    </div>
  </div>
</section>
```

| Classe | Uso |
|---|---|
| `.colunas` | grade imagem + texto (empilha abaixo de 860px) |
| `.colunas.inverte` | imagem à direita no desktop |
| `.colunas.larga` | dá mais espaço à imagem — **já corrigido para funcionar junto com `.inverte`** |
| `.midia.telefones` / `.midia.telefone-unico` / `.midia.desktop` | tipo de captura |
| `.display` / `.display.menor` | título em caixa alta |
| `.topicos` | lista de subtítulo + parágrafo |
| `.numeros` | indicadores grandes (`<dl>` com `<div><dt>/<dd>`) |
| `.trilha` | índice curto de seção, em 2 colunas |
| `.aviso` / `.aviso.ok` / `.aviso.adocao` | selo de estado |

**Ao adicionar um slide:** renumerar as etiquetas seguintes, incluir na `.trilha` do slide 09,
e preencher `alt`, `width` e `height` (as duas últimas evitam o pulo do layout).

---

## 5. Regras de estilo que precisam ser mantidas

Decisões deliberadas, não preferências:

- **Sem JavaScript e sem animação.** Pedido do autor. Navegação por rolagem e âncoras — abre
  em qualquer aparelho e funciona offline depois de carregada.
- **Sem requisição externa.** Nenhuma fonte do Google, nenhum CDN. Precisa abrir com internet
  ruim no auditório.
- **Título dimensionado por container query** (`12cqw`, ou `10cqw` no `.menor`), medido para
  a palavra mais longa caber. "ADMINISTRATIVO" (14 caracteres) só cabe com `.menor` — ao
  introduzir palavra mais longa, remedir.
- **Empilhado, o texto vem antes da imagem** (`.midia { order: 2 }`).
- **Verificar overflow horizontal a cada slide novo.** O conjunto atual foi conferido em
  1448px, 492px, 375px e 320px: `scrollWidth - clientWidth = 0` em todos.

---

## 6. Publicação e QR de acesso

A pasta é independente e não entra em build. **Está publicada no GitHub Pages:**

```
https://pradojvictor.github.io/apresenta-o-SAME/
```

O slide 01 traz um **QR code** para a plateia abrir a apresentação no próprio celular.

### Refazer o QR (se a URL mudar)

O QR é um **SVG local** (`img/qr-apresentacao.svg`) — nunca um serviço externo de QR, que
quebraria a regra de "nenhuma requisição externa" e falharia com internet ruim no auditório.

```bash
mkdir -p /tmp/qr && cd /tmp/qr && npm init -y && npm install qrcode jsqr pngjs
# gerar em SVG, ECC 'M', margin 3 (a zona de silêncio é obrigatória p/ leitores)
```

Decisões: **ECC 'M'** (não Q/H) porque a redundância maior adensa o símbolo e atrapalha a
leitura à distância numa projeção — o código na tela não sofre desgaste físico. Fundo
**branco** sob os módulos escuros, mesmo no slide preto: leitor espera escuro-sobre-claro.

**Sempre verificar decodificando**, e não só olhando: QR errado num slide só é descoberto
quando alguém tenta escanear na plateia. Aqui foi verificado duas vezes — o arquivo gerado
e, depois, o QR **já renderizado na página**, recortado da captura e decodificado com `jsqr`.

⚠️ Se um dia for servida sob o mesmo domínio do site principal, atenção: a CSP em
`vercel.json` usa `style-src 'self'`, o que **bloquearia o `<style>` inline** desta
apresentação. Nesse caso, extrair o CSS para um `.css` separado.

---

## 7. Dados de contato usados

```
Autor dos projetos   João Victor Prado de Lima
  e-mail             joaovictorred@gmail.com
  WhatsApp           (86) 99424-0220        → wa.me/5586994240220
CAPS II Leste
  e-mail             caps2leste@hotmail.com
  WhatsApp           (+55) 86 99447-8042    → número do serviço, exibido no site público
Endereço             Rua Visconde da Parnaíba, 2435 — Horto, Teresina - PI, 64052-825
Projeto              https://list-of-medicines.vercel.app/
Código               https://github.com/pradojvictor/List-of-Medicines
Data                 15 de maio de 2026
```

Os créditos da capa e do encerramento trazem **"Autor dos projetos"** com o contato pessoal
do autor. O bloco "CAPS II Leste" e os botões do slide 08 continuam com o contato do
serviço — o slide 08 descreve o que o site público mostra, não o autor.

Os repositórios do SAME (`SAME-BACK`, `SAME-FRONT`, `PACIENTE-FRONT`) são privados e **não**
foram divulgados na apresentação — são dados de saúde. Se um dia houver URL pública do
sistema, acrescentar aos botões do slide 09.
