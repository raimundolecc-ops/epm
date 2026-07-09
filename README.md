# EPM — Portfólio

Portfólio profissional da **Equipe EPM** (maquiadoras especializadas em beleza, acabamento e atendimento personalizado).

Site estático, leve e sem dependências — apenas HTML, CSS e JavaScript.

## Estrutura

```
.
├── index.html          # Página única do portfólio
└── assets/
    └── img/            # Logo, foto da profissional e trabalhos
```

## Como visualizar localmente

Basta abrir o arquivo `index.html` no navegador (duplo clique).
Ou servir com um servidor simples:

```bash
python -m http.server 8000
# acesse http://localhost:8000
```

## Deploy na Vercel

Este é um site estático — não precisa de build.

1. Acesse https://vercel.com e faça login com a conta do GitHub.
2. **Add New… → Project** e importe o repositório `Mayaramac`.
3. Em **Framework Preset**, selecione **Other**.
4. Deixe *Build Command* e *Output Directory* em branco (padrão).
5. Clique em **Deploy**.

A cada `git push` na branch `main`, a Vercel publica automaticamente a nova versão.

## Seções do site

- Capa · Sobre · Projetos (5 trabalhos) · Competências · Galeria · Contato

## Contato

- WhatsApp: (63) 98401-2628
- Instagram: @mayara.maquiagem
