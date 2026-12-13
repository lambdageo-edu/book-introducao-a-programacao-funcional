# Introdução à Programação Funcional

Livro didático da disciplina de Introdução à Programação Funcional, em três unidades de 20 horas (60 horas no total). Escrito em Markdown e publicado como site com [MkDocs](https://www.mkdocs.org/) e o tema Material. Faz parte da coleção de livros do LambdaGeo (UFMA).

<!-- CONFERIR: endereço publicado. O mkdocs.yml não tem site_url; pelo padrão do GitHub Pages deve ser https://lambdageo-edu.github.io/book-introducao-a-programacao-funcional/ -->
**Leia online:** https://lambdageo-edu.github.io/book-introducao-a-programacao-funcional/

## O que cobre

- **Unidade 1 — Paradigmas e Haskell básico:** instalação com Cabal, GHCi, tipos e classes, funções e casamento de padrões, listas e recursão, funções de alta ordem.
- **Unidade 2 — Haskell avançado e qualidade:** tipos algébricos e typeclasses, programas interativos (IO), uma biblioteca JSON, testes com QuickCheck, aplicações em interpretadores e em dados geoespaciais, e o trabalho prático hs2json.
- **Unidade 3 — Clojure e Elixir:** fundamentos de Clojure (coleções, alta ordem, threading macros, sequências preguiçosas, macros, interop com Java) e de Elixir (casamento de padrões, módulos e testes, processos e concorrência, metaprogramação), com dois trabalhos: um ToDo full-stack em Clojure e um ToDo com Phoenix LiveView.

## Como gerar o site localmente

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
mkdocs serve      # abre em http://127.0.0.1:8000
mkdocs build      # gera o site estático em site/
```

## Publicação

O workflow `.github/workflows/deploy.yml` roda `mkdocs gh-deploy` a cada push na `main` e publica na branch `gh-pages`. Em pull requests ele só valida o build.

## Estrutura

```
docs/
├── index.md       # apresentação e plano da disciplina
├── unidade1/
├── unidade2/
└── unidade3/
referencias/       # material de trabalho, não publicado (ver referencias/README.md)
mkdocs.yml
```

A pasta `referencias/` guarda uma tradução não oficial de capítulos do *Real World Haskell* (O'Sullivan, Stewart e Goerzen), usada como fonte de texto para as adaptações. Ela não entra no site, e a tradução segue a licença do original (Creative Commons Attribution-Noncommercial 3.0).

## Autor

Sérgio Souza Costa — LambdaGeo / UFMA.

## Licença

O texto segue a [CC BY-NC-SA 4.0](LICENSE). O código dos exemplos segue a licença MIT ([LICENSE-CODIGO](LICENSE-CODIGO)).
