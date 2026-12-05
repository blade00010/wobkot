# Wobkot — PS4/PS5 Host

Host web do projeto Wobkot, organizado para publicação pelo GitHub Pages.

## Publicação

- Branch: `main`
- Pasta do Pages: `/(root)`
- Página inicial: `index.html`

## Arquivos do host

- `src/main.js`: inicialização e carregamento dos módulos.
- `src/misc.js`: detecção de console e firmware e utilitários.
- `src/userland.js`, `src/kernel.js`, `src/lapse.js`, `src/thread.js`, `src/worker.js`: módulos do host.
- `src/ps4/`: implementação PS4, Afterglow e `payload.bin`.
- `src/ps5/`: implementação PS5 e Relapse.

Mantenha os nomes e caminhos dos arquivos. O carregador usa caminhos relativos à raiz do site.

## Créditos e licenças

O código Wobkot incorporado neste host mantém os créditos e a licença do projeto original de ufm42. Consulte o arquivo de licença original em [WebKitty/src/wobkot/LICENSE.txt](https://github.com/ArabPixel/WebKitty/blob/main/src/wobkot/LICENSE.txt) e o README original para referências e agradecimentos.

Os componentes próprios do WebKitty são distribuídos sob AGPL-3.0. Este branch não copia a interface completa do WebKitty; ele preserva o carregador Wobkot existente e melhora a página de entrada. Consulte [ArabPixel/WebKitty](https://github.com/ArabPixel/WebKitty) para os termos e créditos de componentes que venham a ser incorporados futuramente.

Não remova avisos de copyright ou licenças de arquivos de terceiros.
