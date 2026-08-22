<!-- slide -->

### Pré-requisitos
* Android Studio (Ladybug ou superior).
* SDK Android instalado (API 34).
* Dispositivo físico ou emulador configurado.

### Passo a Passo
1. **Clone o repositório** e abra a pasta `PlainText/` no Android Studio.
2. **Configure o SDK**: Crie o arquivo `PlainText/local.properties` (se não existir):
   ```properties
   sdk.dir=/seu/caminho/Android/Sdk
   ```
3. **Versão do Java**: Garanta que o Gradle JDK está configurado para **Java 17 ou 21** em `File > Settings > Build Tools > Gradle`.
4. **Execução**:
   * Pela IDE: Clique no bot�o **Run**.
   * Pelo Terminal:
     ```bash
     cd PlainText
     ./gradlew :app:installDebug
     ```