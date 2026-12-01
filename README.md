# Portal do desenvolvedor — Uenis Programador

Este repositório reúne o portal de aplicativos, as políticas de privacidade individuais e o arquivo `app-ads.txt`.

## Publicação recomendada para o AdMob

Para que o arquivo fique na raiz do domínio, crie um repositório GitHub Pages do tipo **`SEU-USUARIO.github.io`** e publique o conteúdo desta pasta na raiz desse repositório (não dentro de uma subpasta).

Depois de ativar GitHub Pages, confirme:
- `https://SEU-USUARIO.github.io/`
- `https://SEU-USUARIO.github.io/app-ads.txt`
- `https://SEU-USUARIO.github.io/calculadora-de-rotas/`

Cadastre `https://SEU-USUARIO.github.io/` como site do desenvolvedor na ficha do app na Google Play, e use a URL da política individual no campo de política de privacidade.

## Arquivo app-ads.txt

O arquivo atual contém a linha de vendedor fornecida na configuração do AdMob:
`google.com, pub-1005929281486446, DIRECT, f08c47fec0942fa0`

Se outros aplicativos usarem a mesma conta AdMob, a linha pode ser compartilhada. Se usar outra conta/publicador ou outra rede de anúncios, adicione as linhas autorizadas correspondentes.

## Adicionar um aplicativo

1. Copie `_modelo/politica.html` para uma nova pasta, por exemplo `meu-app/index.html`.
2. Substitua todos os campos de exemplo pelos dados reais do aplicativo e revise os dados coletados, permissões e SDKs utilizados.
3. Inclua o aplicativo em `apps.json`, usando o nome, descrição e nome da pasta.
4. Publique as alterações.

A pasta `_modelo` é apenas um modelo e não deve ser usada como política publicada.

## Atenção

A política da Calculadora de Rotas foi preservada do projeto enviado. Antes de publicar políticas de novos aplicativos, personalize cada uma conforme o comportamento real do respectivo app. Não declare que um aplicativo não coleta dados sem verificar seus SDKs, anúncios, permissões e funcionamento.
