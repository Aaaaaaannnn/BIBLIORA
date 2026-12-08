# BIBLIORA

**Conhecimento sem fronteiras. Criado em Angola. Aberto ao mundo.**

Protótipo 0.2 de uma biblioteca digital internacional. Site estático, responsivo, sem dependências externas.

## Executar localmente

```sh
python -m http.server 8000 --directory public
```

Abrir http://localhost:8000.

## Cloudflare

- Pages: branch main; framework None; comando de build vazio; directório de saída public; raiz do repositório.
- Workers: configuração em wrangler.jsonc, com assets em public; usar npx wrangler deploy se o projecto estiver configurado como Worker. Não são necessárias chaves no código.
- O tipo de projecto e o estado do deploy precisam de confirmação no painel Cloudflare.

## Navegação 0.2

Quatro abas: Início (feed da comunidade), Explorar (catálogo), Ler (obras em leitura, biblioteca pessoal e histórico) e Criar (livros, artigos e projectos). Perfil circular com fotografia, nome, biografia, país e interesses. Todos os dados continuam locais.

## Funcionalidades

Catálogo de obras fictícias, filtros e pesquisa, biblioteca pessoal, leitura com tamanho de letra e tema, tradução demonstrativa de um excerto, publicação local de livros e artigos, editor com rascunho automático e contagem de palavras, avaliação local, comunidade e perfil de demonstração, compra simulada, passaporte literário básico, manifest e cache offline.

## Limitações

Os dados vivem no localStorage e não são partilhados. Não há contas reais, pagamentos, traduções automáticas, direitos digitais, revisão por pares, armazenamento remoto, moderação ou sincronização. A formatação do editor é visual, guardando-se apenas texto simples. Os preços e obras são fictícios. Não introduzir dados sensíveis. O repositório é público.

Próximas fases: autenticação, modelo de dados, políticas de acesso, armazenamento de obras, gestão de capítulos e versões, formatação persistente, fluxos de revisão e denúncias, tradução autorizada, pagamentos e direitos autorais.
