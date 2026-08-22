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
├── data/
│   ├── dao/            # PasswordDao, PreferencesDao
│   ├── di/              # DataDiModule (Room + Hilt)
│   ├── model/           # Entities (Password) e modelos de UI (PasswordInfo)
│   └── repository/      # PasswordDBStore
├── ui/
│   ├── screens/          # Composables: login, list, editList, preferences, hello
│   ├── viewmodel/        # ListViewModel, PreferencesViewModel, SensorsViewModel
│   └── theme/            # Cores, tipografia, tema Compose
└── utils/                # Helpers (ex.: NavType para argumentos parcelable)
```