# Portal Uenis Programador

Portal central dos aplicativos, políticas de privacidade, suporte e arquivo `app-ads.txt`.

## Adicionar uma nova política (somente enviar um HTML)

1. Abra a pasta `politicas/` no GitHub.
2. Clique em **Add file → Upload files**.
3. Envie o arquivo `.html` completo da política e faça o commit.
4. O GitHub Actions vai ler o texto da tag `<title>` e atualizar `apps.json` automaticamente.
5. Aguarde o GitHub Pages publicar a alteração. O novo aplicativo aparecerá na página inicial.

Não crie pasta para cada política e não edite `apps.json` manualmente. Use um nome de arquivo único, por exemplo `meu-aplicativo.html`.

### Como o nome aparece no portal

O nome é extraído do `<title>`. Exemplo: `<title>Política de Privacidade — Meu Aplicativo</title>`. O prefixo “Política de Privacidade” é removido do nome exibido.

### Endereços

- Página inicial: `/`
- Catálogo: `/apps.json`
- Gemas Mágicas: `/politicas/gemas-magicas.html`
- Calculadora de Rotas: `/calculadora-de-rotas/`
- Publicidade: `/app-ads.txt`

O arquivo `app-ads.txt` permanece na raiz do domínio, como já estava.
