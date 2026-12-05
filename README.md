# Tudix TV — canal público de atualizações

Este repositório contém o manifesto consultado pelo app Tudix TV. Os APKs são distribuídos como ativos das GitHub Releases, e não como arquivos versionados neste repositório.

## Publicar uma versão

1. Aumente `versionCode` e atualize `versionName` no projeto Android.
2. Compile o APK e assine com o mesmo certificado usado nas instalações existentes.
3. Crie uma GitHub Release com uma tag `v<versão>` e anexe o APK.
4. Calcule o SHA-256 do arquivo exatamente como publicado.
5. Atualize `latest.json` com a versão, URL do ativo da Release e o SHA-256 correto.

Não envie keystore, senha, token ou chave privada para este repositório. A versão instalada anteriormente precisa conter o atualizador para consultar este canal; atualizações comuns continuam exigindo a confirmação do instalador do Android.
