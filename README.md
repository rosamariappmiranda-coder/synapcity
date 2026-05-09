# Synapcity 🔬

> *Sinapses para um mundo melhor. Curadoria científica, todo dia.*

Curadoria diária de notícias científicas em português, atualizada automaticamente.

Criado por **Rosa Maria Miranda** — cientista, autora e divulgadora científica.

---

## O que é

O Synapcity coleta notícias de 8 fontes científicas confiáveis, seleciona as 20
mais relevantes do dia e publica automaticamente como site estático.

Sem reescrever notícias. Só curadoria: título original + resumo + link para a fonte.

## Fontes

- Agência FAPESP
- Pesquisa FAPESP
- Agência Bori
- Jornal da USP
- Jornal da Unicamp
- ScienceDaily
- Nature News
- NASA

## Como funciona

1. coletor.py            — busca notícias nos feeds RSS
2. filtro.py             — seleciona as 20 mais relevantes dos últimos 7 dias
3. detector_multiplas.py — detecta temas em múltiplas fontes
4. deduplicador.py       — remove notícias já publicadas antes
5. site.py               — gera o index.html final

## Como rodar localmente

Passo 1 — instalar bibliotecas (só na primeira vez):
    pip install -r requirements.txt

Passo 2 — gerar o site:
    python site.py

Abra o index.html no navegador para ver o resultado.

## Adicionar comentários pessoais

Edite o arquivo comentarios.json e adicione o link da notícia como chave
e seu comentário como valor:

    {
      "https://link-da-noticia.com": "Seu comentário aqui.",
      "https://outro-link.com": "Outro comentário."
    }

O comentário aparecerá no site com o selo:
    💭 Por Rosa Maria: [seu texto]

## Tecnologias

- Python 3
- feedparser
- Jinja2
- HTML/CSS puro

## Licença

© Rosa Maria Miranda. Todos os direitos reservados.
