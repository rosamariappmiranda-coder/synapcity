# 📋 Relatório completo dos projetos

> **Gerado em**: 09/05/2026
> **Por**: Claude (a pedido da Rosa, pra realinhar a rota)
> **Como ler**: cada seção é independente. Comece pelo "Resumo executivo" e
> vá descendo. Marque com `[x]` o que você for resolvendo.

---

## 🎯 Resumo executivo (em 4 linhas)

1. Você tem **2 pastas** em `Projetos/`: `Synapcity` (seu) e `site` (clone do gru.space)
2. Synapcity tem **plano completo escrito** mas **0 linhas de código Python**
3. **Nenhum dos dois projetos está em git** — sem rede de segurança
4. A "newsletter personalizada WhatsApp + email" está **só na lista de ideias futuras**, ainda não foi começada

---

## 📦 Inventário físico (o que está no disco)

### Synapcity/ — 0 MB, 6 arquivos
```
Synapcity/
├── README.md             1702 bytes  ← descrição do projeto
├── IDEIAS_FUTURAS.md     1241 bytes  ← roadmap (Sprint 2, 3, 4)
├── requirements.txt       199 bytes  ← bibliotecas planejadas
├── .gitignore             333 bytes  ← arquivos a ignorar
├── comentarios.json       327 bytes  ← VAZIO (só com texto de exemplo)
└── historico_links.json    18 bytes  ← VAZIO ({"links": []})
```

### site/ — 39,8 MB, 66 arquivos
```
site/
├── index.html              ← clone do site gru.space (Webflow)
└── assets/                 ← imagens, fontes, vídeo, JS
    ├── *.avif (imagens otimizadas)
    ├── *.woff2 (fontes Overused, PPMonu)
    ├── *.svg, *.png (logos e ícones)
    ├── GruSpace_LaunchVideo_v06.mp4 (vídeo do site)
    └── *.js (gsap, jquery, ScrollTrigger, webflow)
```

> **Nota**: `site/` é um clone offline de https://www.gru.space ("Hotel on the Moon").
> Trabalho de outra equipe, capturado pelo Webflow. Pode servir como **referência
> visual** mas não é código seu.

---

## ✅ O que JÁ está pronto

### No Synapcity
- [x] **Visão do projeto definida** (README): coleta de 8 fontes, top 20, site estático
- [x] **8 fontes científicas escolhidas** (FAPESP, USP, Unicamp, Bori, ScienceDaily, Nature, NASA)
- [x] **Arquitetura em 5 etapas planejada**: coletor → filtro → detector → deduplicador → site
- [x] **Roadmap em sprints definido** (IDEIAS_FUTURAS.md)
- [x] **Princípio guia**: "Lance simples. Valide. Expanda." ← **excelente princípio**
- [x] **`.gitignore` correto** (ignora `.env`, `__pycache__/`, `.venv/`, etc.)
- [x] **`requirements.txt` com bibliotecas-base** (feedparser, jinja2)
- [x] **Estrutura de comentários pessoais planejada** (sistema "💭 Por Rosa Maria")

### No ambiente da sua máquina
- [x] Python 3.14.4 instalado
- [x] Git 2.54.0 instalado
- [x] pip 26.0.1 instalado

---

## ❌ O que AINDA NÃO está pronto

### Código Python do Synapcity (0 de 5 scripts existem)

| Script | Função | Status |
|---|---|---|
| `coletor.py` | buscar notícias dos feeds RSS | ❌ não existe |
| `filtro.py` | selecionar as 20 mais relevantes (7 dias) | ❌ não existe |
| `detector_multiplas.py` | detectar temas em múltiplas fontes | ❌ não existe |
| `deduplicador.py` | remover notícias já publicadas | ❌ não existe |
| `site.py` | gerar `index.html` a partir do template Jinja2 | ❌ não existe |

### Outros arquivos faltantes

| Arquivo | Por quê falta | Quando criar |
|---|---|---|
| Template HTML do site | `site.py` precisa de um template Jinja2 pra gerar `index.html` | Junto com `site.py` |
| `noticias.json` | será criado automaticamente pelo `coletor.py` | Automático |
| `index.html` (de saída) | será gerado pelo `site.py` | Automático |
| Pasta `.venv/` | ambiente virtual Python isolado | **Antes de tudo** |

### Bibliotecas Python (instaladas globalmente: 0)
- ❌ `feedparser` (não instalado)
- ❌ `jinja2` (não instalado)

### Newsletter personalizada (Sprint 3 — pós-lançamento da v1)
- ❌ Sistema de captura de email
- ❌ Personalização por interesse do leitor
- ❌ Envio via email
- ❌ Envio via WhatsApp
- ❌ Aba "News for You"

> **Conclusão honesta**: você está no estágio de **planejamento concluído,
> implementação não iniciada**. Isso é normal e não é ruim — é um ponto de partida limpo.

---

## ⚠️ Problemas encontrados (em ordem de severidade)

### 🔴 ALTO — Sem versionamento (git)
- **O quê**: Nem `Synapcity/` nem `site/` têm `.git` inicializado.
- **Por que importa**: Sem git, qualquer arquivo apagado por engano (por você, pelo
  amigo, pelo OneDrive sincronizando algo errado) **some pra sempre**. Foi exatamente
  o problema que te deixou perdida agora.
- **Como resolver**: Inicializar git em `Synapcity/` e fazer o primeiro commit.
  Opcionalmente, criar um repositório no GitHub privado pra ter cópia na nuvem.
- **Prioridade**: Resolver **antes** de escrever qualquer linha de código nova.

### 🟡 MÉDIO — Python 3.14 é muito recente
- **O quê**: Python 3.14 é a versão mais nova (lançada em out/2025). Algumas
  bibliotecas podem não ter sido atualizadas ainda e dar erro na instalação.
- **Por que importa**: Você pode tentar `pip install feedparser` e dar erro
  estranho. Se acontecer, **não é culpa sua** — é incompatibilidade temporária.
- **Como resolver**: Tentar instalar normalmente. Se der erro, instalar Python
  3.12 (versão estável e compatível com tudo).

### 🟡 MÉDIO — Sem ambiente virtual (`.venv`)
- **O quê**: Você instalaria `feedparser` no Python global do sistema.
- **Por que importa**: Quando começar outro projeto Python, as bibliotecas vão
  todas se misturar. É boa prática ter cada projeto isolado.
- **Como resolver**: Criar `.venv` antes de instalar bibliotecas (1 comando).

### 🟢 BAIXO — `comentarios.json` ainda tem dado de exemplo
- **O quê**: O arquivo tem um link `https://exemplo.com/noticia-aqui` falso.
- **Por que importa**: Quando o `site.py` rodar, vai tentar mostrar esse link
  falso no site.
- **Como resolver**: Limpar o arquivo antes de gerar o primeiro site real.
  Pode deixar pra depois.

### 🟢 OBSERVAÇÃO — `site/` ocupa 39,8 MB
- **O quê**: O clone do gru.space é grande (vídeos, fontes, imagens em alta).
- **Por que importa**: Se um dia for pro git, vai inflar o repositório. E é
  conteúdo de outra empresa — você não pode publicar.
- **Como resolver**: Manter local, **nunca** commitar pro GitHub público.

---

## 🧭 Próximos passos sugeridos (em ordem)

### Etapa 0 — Salvar o que já existe (15 min)
- [ ] **Inicializar git em Synapcity/** (`git init`)
- [ ] Fazer o primeiro commit dos arquivos atuais
- [ ] *(Opcional)* Criar repositório privado no GitHub e fazer o primeiro push

> **Por que primeiro**: assim, todo trabalho daqui pra frente fica salvo. Se
> algo der errado, dá pra voltar.

### Etapa 1 — Preparar o ambiente Python (10 min)
- [ ] Criar ambiente virtual: `python -m venv .venv`
- [ ] Ativar: `.venv\Scripts\activate` (PowerShell) ou `source .venv/Scripts/activate` (bash)
- [ ] Instalar bibliotecas: `pip install -r requirements.txt`
- [ ] *(Se feedparser falhar)*: instalar Python 3.12 e refazer

### Etapa 2 — Construir o motor (Synapcity v1) — em pedaços
Cada um desses é uma sessão independente:

- [ ] **2.1** — Escrever `coletor.py`: ler os 8 feeds RSS e salvar em `noticias.json`
- [ ] **2.2** — Escrever `filtro.py`: selecionar as 20 mais relevantes
- [ ] **2.3** — Escrever `deduplicador.py`: comparar com `historico_links.json`
- [ ] **2.4** — Escrever `detector_multiplas.py`: marcar temas em várias fontes
- [ ] **2.5** — Criar template HTML em Jinja2
- [ ] **2.6** — Escrever `site.py`: juntar tudo e gerar `index.html`
- [ ] **2.7** — Rodar o pipeline completo e abrir `index.html` no navegador

### Etapa 3 — Lançar o Synapcity v1 (deploy)
- [ ] Decidir onde hospedar (sugestão: **Vercel** — gratuito, push = deploy)
- [ ] Configurar o site pra atualizar sozinho todo dia (GitHub Actions)
- [ ] Compartilhar o link com os primeiros leitores
- [ ] **Validar**: as pessoas estão lendo? Voltam? O que acham?

### Etapa 4 — Só DEPOIS, partir pra newsletter (Sprint 3)
Quando o Synapcity v1 já estiver no ar e validado por leitores reais, aí sim:
- [ ] Captura de email (formulário)
- [ ] Personalização por interesse
- [ ] Envio por email (sugestão: Resend ou Brevo, gratuitos no início)
- [ ] **Newsletter via WhatsApp**: avaliar se é viável (a API oficial é paga;
      alternativas como Z-API e Twilio têm custo). Pode começar só com email
      e adicionar WhatsApp depois.

---

## 🔑 Decisões que precisam da sua resposta

Antes de continuar, vale você decidir essas questões — elas vão moldar os próximos passos:

1. **Quer salvar o projeto no GitHub** (privado é grátis e ilimitado), ou prefere
   manter só local por enquanto?
2. **Vai manter Python 3.14**, ou topa instalar a 3.12 que dá menos dor de cabeça?
3. **Vai trabalhar comigo aqui pelo Claude Code** ou também usa outro editor?
4. **A pasta `site/` tem propósito** (referência visual) ou pode ser arquivada/apagada?
5. **Newsletter por WhatsApp** ainda é prioridade pro futuro, ou se contentaria
   com email só (mais simples, gratuito)?

---

## 📌 Onde estamos no mapa geral

```
[Plano Synapcity escrito]              ✅  CONCLUÍDO
            ↓
[Versionamento (git)]                  ❌  ← PRÓXIMO PASSO
            ↓
[Ambiente Python pronto]               ❌
            ↓
[5 scripts Python do Synapcity v1]     ❌
            ↓
[Site Synapcity rodando local]         ❌
            ↓
[Site Synapcity no ar (Vercel)]        ❌
            ↓
[Synapcity validado com leitores]      ❌
            ↓
[Captura de email]                     ❌
            ↓
[Newsletter por email]                 ❌
            ↓
[Newsletter por WhatsApp]              ❌
```

**Você está aqui** ↑ na transição do plano para a primeira linha de código.

---

*Fim do relatório. Quando você decidir o próximo passo, é só me chamar.*
