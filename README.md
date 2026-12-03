# AI First · O novo jeito de construir software

Landing page interativa usada para apresentar ao time como o trabalho de engenharia de software está mudando com agentes de IA, o que o mercado já mostra em dados e o caminho que o nosso time está seguindo.

**Página no ar:** https://icabral04.github.io/ia-first-videos/
**Player com a sequência de vídeos:** https://icabral04.github.io/ia-first-videos/videos/

> Página feita para uso interno do time. Os vídeos pertencem aos seus autores e são exibidos pelo player oficial do YouTube.

---

## Estrutura do repositório

```
.
├── index.html          # Landing page (página principal)
├── videos/
│   └── index.html      # Player que toca os trechos de vídeo em sequência
└── README.md
```

As duas páginas são HTML único, sem build e sem dependências: CSS e JavaScript ficam dentro de cada arquivo. As fontes (Space Grotesk e Inter) vêm do Google Fonts e os vídeos, da API de iframe do YouTube.

---

## Narrativa da landing page

| # | Seção | Âncora | O que mostra |
|---|---|---|---|
| 1 | **Topo** | `#inicio` | Pergunta provocativa ("E se o seu próximo projeto de 6 meses levasse 6 semanas?"), o resultado do piloto como prova e a animação do fluxo agêntico |
| 2 | **Números** | `#numeros` | Dados de 2026: código gerado por IA, uso de agentes e vagas |
| 3 | **Linha do tempo** | `#linha` | De 2013 (código escrito à mão) até agora, com filtro por fase e trechos de vídeo em cada momento |
| 4 | **Para onde vamos** | `#futuro` | Curva de capacidade dos agentes (METR), casos de bancos e empresas nativas de IA |
| 5 | **Nosso piloto** | `#piloto` | Indicadores da squad que conduz o laboratório e a democratização do uso da IA |
| 6 | **Novo papel** | `#papel` | Antes x Agora do trabalho do engenheiro, com trechos de vídeo |
| 7 | **Nosso caminho** | `#caminho` | As três frentes (Cultura, Método e Ferramentas) e a jornada em 6 ondas, com status |
| 8 | **Fechamento** | `#final` | "O trabalho ficou divertido." |
| 9 | **Fontes** | rodapé | Links para todos os dados e vídeos citados |

### Animação do topo: fluxo agêntico

Ciclo de cerca de 17 segundos, em 9 etapas, com legenda sincronizada:

1. A demanda do negócio chega
2. **Você define** o objetivo e o critério de pronto
3. O orquestrador divide o trabalho
4. Agentes de especificação, código, testes e segurança trabalham em paralelo
5. **Você revisa** a mudança
6. Homologação: testes de aceite
7. **Você aprova** a ida para produção
8. Produção
9. Monitoramento, que devolve o aprendizado para a próxima demanda

As etapas com pessoa (2, 5 e 7) reforçam a mensagem central: **os agentes executam, as decisões são humanas.**

---

## Vídeos

Os trechos tocam pelo player oficial do YouTube, com início e fim definidos e **legenda traduzida automaticamente para o português** (tradução automática do próprio YouTube, a partir do inglês). A legenda é reaplicada depois de anúncios.

| Vídeo | Trechos usados |
|---|---|
| [The New Job of a Software Engineer](https://www.youtube.com/watch?v=v5FYtD1hy6w) (Tech With Tim) | 0:00–2:12 · 1:54–2:12 · 2:24–3:52 · 10:51–11:09 |
| [Boris Cherny no Computer History Museum](https://www.youtube.com/watch?v=djDt8J2_YVs) | 34:04–35:03 · 1:01:40–1:02:54 |
| [Every company should have a Brain](https://www.youtube.com/watch?v=eBUyTS7SzV4) (Garry Tan) | 1:32–2:35 · 7:52–8:33 |
| [Software Is Changing (Again)](https://www.youtube.com/watch?v=LCEmiRjPEtQ) (Andrej Karpathy) | 2:53–4:28 · 27:45–29:01 |

> O vídeo de 3:57 a 5:40 do Tech With Tim é patrocínio e foi evitado de propósito.

---

## Como editar

Todo o conteúdo editável fica em listas no `<script>` de cada página.

| O que mudar | Arquivo | Onde |
|---|---|---|
| Trechos de vídeo da landing | `index.html` | `const CLIPS = { ... }`: `id` do YouTube, `start` e `end` em segundos, `label` e `src` |
| Itens da linha do tempo | `index.html` | `const EVENTS = [ ... ]`: use `clips:"chave1,chave2"` para ligar trechos a um item |
| Cartões Antes x Agora | `index.html` | `const BA = { antes:[...], agora:[...] }` |
| Etapas e tempos da animação | `index.html` | `const STEPS = [ ... ]` e a função `frame(t)` |
| Indicadores do piloto | `index.html` | seção `id="piloto"`: o valor fica em `data-to` (a contagem animada usa esse número) |
| Ondas da jornada e status | `index.html` | seção `id="caminho"`: classe `wave done` (concluída) ou `wave cur` (em andamento) |
| Sequência do player | `videos/index.html` | `const SEQ = [ ... ]` e o tempo das telas de título em `CARD_MS` |

**Cores** (variáveis CSS em `:root`): azul-noite `#121826`, papel `#F7F5F0`, laranja de destaque `#EC7000`.

**Para testar localmente:** os vídeos só tocam com a página servida por http(s). Abrir o arquivo direto no navegador (`file://`) gera o erro 153 do YouTube. Rode, por exemplo:

```bash
python3 -m http.server 8000
# e abra http://localhost:8000
```

---

## Publicação (GitHub Pages)

1. **Settings › Pages**
2. **Source:** Deploy from a branch
3. **Branch:** `main`, pasta `/ (root)`, e depois **Save**

A publicação leva de 1 a 2 minutos (acompanhe na aba **Actions**). O navegador pode guardar a versão antiga por alguns minutos: force a atualização com **Cmd+Shift+R** no Mac ou **Ctrl+Shift+R** no Windows.

### Como tirar do ar

| Opção | Como | Efeito |
|---|---|---|
| **Despublicar** (recomendado) | Settings › Pages › **Unpublish site** | O link para de funcionar e o código fica guardado |
| **Tornar privado** | Settings › General › Danger Zone › **Change visibility** | No plano gratuito, o Pages também para de funcionar |
| **Apagar** | Settings › General › Danger Zone › **Delete this repository** | Remove tudo, sem volta |

---

## Checklist antes de apresentar

- [ ] Abrir a página alguns minutos antes e forçar a atualização
- [ ] Confirmar que a rede libera `github.io` e `youtube.com`
- [ ] Tocar um trecho antes, para "gastar" um possível anúncio
- [ ] Testar o som no computador ligado ao projetor
- [ ] Usar a tela cheia (F11 no Windows, Ctrl+Cmd+F no Mac)

---

## Fontes dos dados

- METR: [Q4 2026 capability update](https://metr.org/blog/2026-11-20-q4-2026-capability-update/) (nov. 2026)
- Google: [DORA 2025, State of AI-assisted Software Development](https://blog.google/technology/developers/dora-report-2025/)
- Reuters: [JPMorgan engineers' efficiency jumps as much as 20%](https://finance.yahoo.com/news/jpmorgan-engineers-efficiency-jumps-much-190410471.html)
- American Banker: [Marco Argenti (Goldman Sachs)](https://www.americanbanker.com/news/goldman-sachs-marco-argenti-is-3-on-the-most-innovative-people-in-finance) e [Citi is rolling out agentic AI to its 40,000 developers](https://www.americanbanker.com/news/citi-is-rolling-out-agentic-ai-to-its-40-000-developers)
- Estudo AWS "Engines of Growth" (2026), via [Tarento](https://www.tarento.com/articles/how-ai-is-redefining-startup-success/)
- Os indicadores da seção "Nosso piloto" são da squad que conduz o laboratório, comparados ao período anterior a ele.
