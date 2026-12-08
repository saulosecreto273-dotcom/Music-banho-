# Banho no Tempo

## Como gerar o APK

1. Crie um repositório novo no GitHub e suba todos os arquivos desta pasta (incluindo a pasta `.github`, que costuma ficar oculta).
2. Vá na aba **Actions** do repositório — o build começa sozinho.
3. Espere o run terminar (ícone verde, geralmente 3-5 min).
4. Abra o run, role até **Artifacts**, baixe `app-debug-apk.zip`, descompacte: dentro está o `app-debug.apk`.
5. Transfira o `.apk` pro celular Android (por e-mail, Drive, cabo) e instale (pode precisar permitir "fontes desconhecidas" nas configurações do Android).

Esse é um APK de debug — ótimo pra testar no seu próprio aparelho. Para publicar na Play Store é preciso assinar uma versão de release (chave própria) — peça ajuda pra isso quando for a hora.

## Detalhes do app

- Nome: Banho no Tempo
- ID do pacote: `com.musicbanho.app`
- O ícone (`icon-source.png`) é um placeholder genérico — troque por um ícone seu se quiser, mantendo 1024x1024.
