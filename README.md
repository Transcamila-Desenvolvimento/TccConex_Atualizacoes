# TccConex Atualizações

Repositório público só com os arquivos que o celular consulta para se atualizar. O código-fonte dos aplicativos continua nos repositórios privados `TccConex_App` e `TccConex_Motorista`. O ERP não hospeda esses APKs.

O IRIS OCR não usa este fluxo.

## O que o aplicativo consulta

| Aplicativo | Manifesto |
|---|---|
| TccConex | `tccconex/versao.json` |
| TccConex Motorista | `motorista/versao.json` |

Cada manifesto informa `versao`, `codigo` (`versionCode`), endereço HTTPS do APK neste repositório, `sha256` e o pacote Android.

O aplicativo só oferece a atualização quando:

1. O `codigo` publicado é maior que o instalado
2. O pacote do manifesto é o mesmo do aplicativo
3. O APK está em `https://github.com/Transcamila-Desenvolvimento/TccConex_Atualizacoes/releases/download/`
4. O SHA-256 do arquivo baixado confere com o manifesto
5. A assinatura Android do APK é a mesma da instalação atual

O Android pede a confirmação da instalação. O aplicativo não instala em silêncio.

## Como uma versão nova chega aqui

1. A versão em `pubspec.yaml` sobe no repositório privado do aplicativo, por exemplo de `0.1.1+2` para `0.1.2+3`.
2. O merge na `main` dispara o workflow `Publicar Android`.
3. O workflow assina o APK com o certificado guardado nos secrets do repositório privado, publica o release neste repositório e atualiza o `versao.json`.

Os secrets necessários em cada repositório privado:

- `ANDROID_KEYSTORE_BASE64`
- `ANDROID_KEYSTORE_PASSWORD`
- `ANDROID_KEY_ALIAS`
- `ANDROID_KEY_PASSWORD`
- `ATUALIZACOES_TOKEN`

O token precisa gravar releases e commits neste repositório. Keystore, senha e token não entram no Git.
