# TabMirror Android (Projeto Nativo para Tablet)

Este projeto Kotlin lê todos os aplicativos instalados no seu tablet Android usando a permissão `QUERY_ALL_PACKAGES`, consulta o site APKMirror app por app e envia notificações nativas quando há nova versão.

## Como gerar o arquivo .apk

### Opção 1: Direto na nuvem pelo GitHub (sem instalar Android Studio)
1. Crie um repositório no GitHub e envie os arquivos deste ZIP.
2. Abra a aba **Actions** no repositório e execute **Compilar TabMirror APK**.
3. Em ~2 minutos, baixe o artefato **TabMirror-APK** (`app-debug.apk`) direto no seu tablet e instale.

### Opção 2: Pelo Android Studio
1. Extraia este ZIP e abra a pasta no **Android Studio**.
2. Aguarde a sincronização do Gradle.
3. No menu superior, clique em **Build > Build Bundle(s) / APK(s) > Build APK(s)**.
4. Transfira o arquivo `app/build/outputs/apk/debug/app-debug.apk` para o seu tablet.
