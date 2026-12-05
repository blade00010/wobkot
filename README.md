# Wobkot — PS4 Host

Host web do projeto Wobkot, organizado para publicação pelo GitHub Pages.

## Publicação de teste

- Branch de teste: `wobkot-webkitty-adaptado`
- Pasta do Pages: raiz (`/`)
- Página inicial: `index.html`
- A branch `main` deve permanecer separada até os testes no console serem concluídos.

## Painel

- Mostra se o navegador parece ser o navegador do PlayStation.
- Exibe o modelo e a versão de firmware informados pelo user-agent.
- Indica o estado da conexão e oferece botão para limpar o log.
- O painel não declara compatibilidade apenas pela versão detectada: a validação final continua sendo feita pelo código do exploit.
- O Service Worker tenta armazenar os arquivos principais para visitas posteriores. O primeiro acesso ainda exige que o domínio resolva e que os arquivos sejam carregados.

## Arquivos do host

- `src/main.js`: inicialização e carregamento dos módulos.
- `src/misc.js`: detecção de console e firmware e utilitários.
- `src/userland.js` e `src/kernel.js`: componentes do host.
- `src/ps4/`: implementação PS4, Afterglow e `payload.bin`.
- `sw.js`: cache offline do host.

Mantenha os nomes e caminhos dos arquivos. O carregador usa caminhos relativos à raiz do site.

## Compatibilidade e segurança

Não selecione nem anuncie exploits de PS5 ou de firmwares diferentes como compatíveis com PS4 12.50. O painel é diagnóstico, não prova de que o jailbreak foi concluído. O navegador do PS4, o firmware e os arquivos servidos precisam ser compatíveis.

## Créditos e licenças

O código Wobkot incorporado neste host mantém os créditos e a licença do projeto original de ufm42. Consulte o arquivo de licença original em [WebKitty/src/wobkot/LICENSE.txt](https://github.com/ArabPixel/WebKitty/blob/main/src/wobkot/LICENSE.txt) e o README original para referências e agradecimentos.

Os componentes próprios do WebKitty são distribuídos sob AGPL-3.0. O Afterglow é um projeto separado; antes de incorporar ou redistribuir arquivos dele, preserve os avisos e os termos aplicáveis, incluindo AGPL-3.0-or-later e a licença de raw13g. Não remova avisos de copyright ou licenças de terceiros.
