# Champ Play — downloads oficiais

Este repositório é destinado exclusivamente à distribuição dos instaladores Android e Windows do Champ Play. O código independente do aplicativo e do Champ Market não está hospedado aqui.

- [Página oficial e downloads](https://champmarket.app/champ-play)
- [Publicações / Releases](https://github.com/lojavirtualidle-ChampMarket/champ-play-downloads/releases)

## Champ Play Android 0.4.10 Beta

- Android 8.0 ou superior; arquitetura ARM64 (`arm64-v8a`).
- [Baixar APK oficial](https://github.com/lojavirtualidle-ChampMarket/champ-play-downloads/releases/download/v0.4.10/Champ-Play-v0.4.10-gecko-beta.apk).
- Tamanho: 203.377.872 bytes (aprox. 203 MB).
- SHA-256: `4ac8084db612458bc8e7acc64c7a5c418ecfc6cf3f9ad051374760a28b93e004`.
- Certificado de assinatura SHA-256: `96b4f3755982d8647a429ab489cbfaa4719dd3a185900377ad3cb81917b3ab23`.

Instale apenas o APK oficial. Quem usava o Android 0.3.x precisa instalar a nova identidade de aplicativo uma única vez. A conta e os dias de assinatura permanecem; os perfis de jogo locais não migram automaticamente. Quem já instalou 0.4.x pode atualizar por cima.

## Champ Play Windows 0.2.6 Beta

- Windows 10 ou 11 (64 bits, x64).
- [Baixar instalador oficial](https://github.com/lojavirtualidle-ChampMarket/champ-play-downloads/releases/download/windows-v0.2.6/Champ-Play-Windows-0.2.6-Setup.exe).
- Tamanho: 116.560.627 bytes (aprox. 116 MB).
- SHA-256: `6317b989c576ff583f32965885911d405d129b9de4eae7e8c36c370f8c30c4cb`.

Versão experimental em validação no Windows. O instalador ainda não tem certificado Authenticode; mantenha a proteção do sistema ativa. Feche a versão anterior antes de executar o instalador. As versões atuais usam o novo catálogo assinado `updates-v2.json`, com verificação de integridade antes de instalar uma atualização. A instalação requer confirmação. O catálogo antigo e as releases anteriores permanecem disponíveis para compatibilidade.

## Avisos de bibliotecas de terceiros

Champ Play inclui o Mozilla GeckoView 162.0.20261218144139 para ARM64, distribuído sob a [Mozilla Public License 2.0 (MPL)](https://www.mozilla.org/MPL/2.0/).

- [Código-fonte correspondente à revisão b9752a64d66f3a56ba7c6ae2811da23650f41a50](https://hg.mozilla.org/releases/mozilla-release/rev/b9752a64d66f3a56ba7c6ae2811da23650f41a50).
- [Artefato oficial GeckoView e metadados Maven](https://maven.mozilla.org/maven2/org/mozilla/geckoview/geckoview-arm64-v8a/162.0.20261218144139/).
- Os avisos e licenças adicionais de GeckoView estão incluídos no pacote, em `omni.ja` (página `about:license`). O APK contém também o aviso de GeckoView e uma cópia da MPL 2.0.

Mozilla e seus colaboradores mantêm os direitos sobre suas respectivas contribuições. O Champ Play é um produto independente, não afiliado à Mozilla nem aos desenvolvedores dos jogos. As licenças das bibliotecas de terceiros não são alteradas pela distribuição do aplicativo.

### Windows

A versão Windows inclui [Electron](https://www.electronjs.org/) 45.8.2 (licença MIT), Chromium e bibliotecas de terceiros. Os arquivos `LICENSE.electron.txt` e `LICENSES.chromium.html` acompanham o aplicativo instalado. O instalador é gerado com NSIS.
