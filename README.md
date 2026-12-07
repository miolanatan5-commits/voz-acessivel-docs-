# Documentação da API de Plugins Lua — Voz Acessível

Documentação aberta da API de plugins Lua do leitor de tela **Voz Acessível**, publicada no GitHub Pages.

- **Site:** https://miolanatan5-commits.github.io/voz-acessivel-docs-/
- **Repositório:** https://github.com/miolanatan5-commits/voz-acessivel-docs-

## Conteúdo

1. O que é um plugin Lua
2. Formato `.ppk` — um ZIP com `main.lua` na raiz, sem manifesto, e como importar
3. Começando — exemplo mínimo que fala uma mensagem
4. API completa (Jieshuo / AndroLua): `service.speak`, `service.postSpeak`, `this.getText(node)`, `Http.get`/`Http.post`, `AlertDialog`, threads com `Handler`/`Looper`, `require "import"` e `luajava.bindClass`
5. API do protótipo Host Lua (alternativa aberta): `speak`, `mostrarMsg`, `mostrarTexto`, `pedirTexto`, `pedirEscolha`, `httpGet`, `jsonDecode`/`jsonEncode`, `urlEncode` — com o aviso de que plugins Jieshuo precisam de adaptação
6. Exemplo completo 1 — Radar Meteorológico com Open-Meteo (cidade, geocoding, previsão hoje/7/14 dias)
7. Exemplo completo 2 — Agregador de notícias de tecnologia (Dev.to, TabNews, Hacker News, Lobsters, leitor de artigo e salvamento em `.txt`)
8. Assinatura e proteção contra plágio: SHA256 + assinatura com a chave privada do autor, verificação no telefone antes de rodar
9. Boas práticas de acessibilidade (falar o resultado, não só mostrar na tela)

## Publicação

O site é um único arquivo `index.html` na raiz da branch `main`, servido pelo GitHub Pages. Para atualizar, edite `index.html` e faça o push para `main`.

Nada de segredos, chaves, vozes ou APKs neste repositório.
