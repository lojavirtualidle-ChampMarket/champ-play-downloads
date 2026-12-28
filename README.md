# Champ Play — downloads oficiais

Este repositório é destinado exclusivamente à distribuição dos instaladores Android e Windows do Champ Play. O código independente do aplicativo e do Champ Market não está hospedado aqui.

- [Página oficial e downloads](https://champmarket.app/champ-play)
- [Publicações / Releases](https://github.com/lojavirtualidle-ChampMarket/champ-play-downloads/releases)

## Champ Play Android 0.3.5 Beta

- Android 8.0 ou superior; arquitetura ARM64 (`arm64-v8a`).
- [Baixar APK oficial](https://github.com/lojavirtualidle-ChampMarket/champ-play-downloads/releases/download/v0.3.5/Champ-Play-v0.3.5-gecko-beta.apk).
- Tamanho: 202.919.448 bytes (aprox. 203 MB).
- SHA-256: `ac0295e0822ff66fdbe8d49d8bdc37b20a10d45ff35eae9f54c487c8fd92007d`.
- Certificado de assinatura SHA-256: `847af524e8d3384c6274773701c047be053e8c8a76b4b3652fe762f2176f7151`.

Instale apenas o APK oficial. Se já tiver uma versão anterior com a mesma assinatura, instale a atualização por cima dela.

## Champ Play Windows 0.1.1 Beta

- Windows 10 ou 11 (64 bits, x64).
- [Baixar instalador oficial](https://github.com/lojavirtualidle-ChampMarket/champ-play-downloads/releases/download/windows-v0.1.1/Champ-Play-Windows-0.1.1-Setup.exe).
- Tamanho: 116.496.433 bytes (aprox. 116 MB).
- SHA-256: `c4481b8af916fedf170a26241eeb4b6b0c41d8a37c6136cabecce42a916de88a`.

Versão experimental em validação no Windows. O instalador ainda não tem certificado Authenticode; mantenha a proteção do sistema ativa. Ambas as versões têm verificação de atualizações no app, com catálogo assinado e conferência da integridade antes da instalação.

## Avisos de bibliotecas de terceiros

Champ Play inclui o Mozilla GeckoView 162.0.20261218144139 para ARM64, distribuído sob a [Mozilla Public License 2.0 (MPL)](https://www.mozilla.org/MPL/2.0/).

- [Código-fonte correspondente à revisão b9752a64d66f3a56ba7c6ae2811da23650f41a50](https://hg.mozilla.org/releases/mozilla-release/rev/b9752a64d66f3a56ba7c6ae2811da23650f41a50).
- [Artefato oficial GeckoView e metadados Maven](https://maven.mozilla.org/maven2/org/mozilla/geckoview/geckoview-arm64-v8a/162.0.20261218144139/).
- Os avisos e licenças adicionais de GeckoView estão incluídos no pacote, em `omni.ja` (página `about:license`). O APK contém também o aviso de GeckoView e uma cópia da MPL 2.0.

Mozilla e seus colaboradores mantêm os direitos sobre suas respectivas contribuições. O Champ Play é um produto independente, não afiliado à Mozilla nem aos desenvolvedores dos jogos. As licenças das bibliotecas de terceiros não são alteradas pela distribuição do aplicativo.

### Windows

A versão Windows inclui [Electron](https://www.electronjs.org/) 45.8.2 (licença MIT), Chromium e bibliotecas de terceiros. Os arquivos `LICENSE.electron.txt` e `LICENSES.chromium.html` acompanham o aplicativo instalado. O instalador é gerado com NSIS.
