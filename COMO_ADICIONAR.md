# Como adicionar a política de outro app

1. Crie uma pasta com o nome do app em letras minúsculas e sem espaço, por exemplo `meu-outro-app`.
2. Copie `_modelo/politica.html` para dentro dela com o nome `index.html`.
3. Troque todos os textos de exemplo pelos dados reais do app: nome, identificador, funcionamento, dados coletados, permissões, anúncios e serviços de terceiros.
4. Inclua o app em `apps.json`, separando por vírgula:
```json
{
  "nome": "Meu Outro App",
  "descricao": "Uma frase sobre o app.",
  "pasta": "meu-outro-app"
}
```
5. Faça o commit e aguarde a publicação do GitHub Pages.

Endereço da política:
`https://SEU-USUARIO.github.io/meu-outro-app/`

O arquivo de anúncios fica sempre no mesmo endereço:
`https://SEU-USUARIO.github.io/app-ads.txt`

A pasta `_modelo` é apenas um modelo e não deve ser usada como política publicada.
