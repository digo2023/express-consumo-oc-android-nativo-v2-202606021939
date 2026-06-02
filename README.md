# Express Consumo OC Android Nativo V2 Build Fix - By Maicon

Projeto Android nativo Java/Gradle para gerar APK pelo GitHub Actions.

## Correções V2
- Removido Buildozer/Kivy/Python do APK.
- Workflow instala Android SDK 34 e aceita licenças.
- Gradle/AGP estabilizados: Gradle 8.7 + Android Gradle Plugin 8.5.2.
- compileSdk/targetSdk 34.
- Java 17 configurado no projeto.
- Artifact de logs `gradle-build-logs` em caso de falha.

## Funções
- Abrir PDF do analítico pelo seletor de arquivos.
- Abrir PDF da ordem de compra pelo seletor de arquivos.
- Escolher pasta de saída pelo seletor do Android.
- Gerar consumo semanal.
- Conferir ordem de compra.
- Gerar PDF de faltantes, PDF de sobras e XLSX.
- Rodapé: período - By Maicon.
