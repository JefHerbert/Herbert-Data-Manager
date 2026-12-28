# Herbert Data Manager

Aplicação web estática para organizar jogos já cadastrados em quatro grupos e conferir os números informados de um concurso.

## Como usar
1. Abra `index.html` no navegador ou publique o repositório com GitHub Pages.
2. Cole os jogos, um por linha, no grupo correspondente. Cada linha deve conter de 6 a 20 números distintos entre 1 e 60.
3. Informe os seis números do resultado e, opcionalmente, os valores oficiais de premiação publicados para cada faixa.
4. Os jogos são ordenados automaticamente pela quantidade de acertos.
5. Use os botões para exportar CSV, imprimir/salvar em PDF ou copiar um link de visualização de um grupo.

## Dados e privacidade
- Os jogos cadastrados normalmente ficam no armazenamento local do navegador utilizado.
- Links compartilhados carregam os dados do grupo no próprio endereço e permitem visualização somente leitura. Qualquer pessoa que receba o link poderá ver os dados contidos nele.
- Não inclua informações pessoais ou dados que devam permanecer privados em links compartilhados.
- O repositório contém o código, não os dados locais dos jogos.

## Observações
- O app não realiza apostas nem consulta ou valida resultados automaticamente.
- Informe manualmente os resultados e os valores de premiação, conferindo-os com a publicação oficial da Caixa.
- Valores por faixa podem ser rateados e não representam garantia de recebimento.
- A exportação CSV pode ser aberta no Excel. Para PDF, use a opção Imprimir do navegador e selecione “Salvar como PDF”.

## Publicar com GitHub Pages
No repositório, abra **Settings → Pages**. Em **Build and deployment**, escolha **Deploy from a branch**, selecione a branch `main` e a pasta `/(root)`, e salve. Aguarde a publicação indicada pelo GitHub Pages.
