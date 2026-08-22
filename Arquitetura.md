# Arquitetura
O projeto segue o padrão **MVVM (Model-View-ViewModel)**:

### Fluxo de Comunicação
```text
ui/screens/ (View)        ui/viewmodel/ (ViewModel)       data/ (Model)
   Composables      <--->     @HiltViewModel         <--->   Room DAO
   (Login, List,              expõe um ViewState             + Repository
   Preferences,               único por tela                 (converte
   EditList)                  (mutableStateOf)                Entity <-> Info)
```

### Divisão de Camadas
* **Model** (`data/`): Contém entidades Room (`Password`), DAOs, `PasswordDBStore` (repositório) e módulos Hilt para provisãoo de dependências.
* **ViewModel** (`ui/viewmodel/`): Gerencia o estado de cada tela (ex: `ListViewState`) de forma centralizada usando `.copy()`.
* **View** (`ui/screens/`): Composables que consomem o estado do ViewModel via `hiltViewModel()`.
* **Navegação**: Rotas tipadas definidas em `PlainTextAppState.kt` via `Screen` (@Serializable).

### Estrutura de Pastas
```text
PlainText/app/src/main/java/com/example/plaintext/
??? data/
?   ??? dao/            # PasswordDao, PreferencesDao
?   ??? di/              # M�dulos Hilt
?   ??? model/           # Entidades e modelos de UI
?   ??? repository/      # PasswordDBStore
??? ui/
?   ??? screens/          # Composables (Telas)
?   ??? viewmodel/        # ViewModels (L�gica de UI)
?   ??? theme/            # Estilos Compose
??? utils/                # Helpers globais
```