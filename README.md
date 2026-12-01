# Pantry

Aplicação Android para gerir a despensa de casa e as compras. Projeto escolar desenvolvido em 2018.

## O que faz

- Regista produtos e categorias da despensa.
- Cria listas de compras e guarda o histórico das listas anteriores.
- Gere supermercados e campanhas de desconto.
- Calcula a distância até um supermercado com o Google Maps.
- Envia a lista de compras por SMS a um contacto.

## Tecnologias

- Java e Android SDK (compileSdk 27, minSdk 15)
- SQLite (`SQLiteOpenHelper`) para guardar os dados no dispositivo
- Google Maps Android API
- `SmsManager` para envio de SMS

## Estrutura

```
app/src/main/java/com/example/ipca02/pantry/
├── Activitys/   # ecrãs da aplicação
├── Adapters/    # adaptadores de listas (CursorAdapter)
└── Database/    # DatabaseHelper (SQLite)
```

## Como correr

1. Abre o projeto no Android Studio.
2. Cria uma chave da Google Maps Android API na Google Cloud Console.
3. Acrescenta-a ao ficheiro `local.properties`, na raiz do projeto:
   ```
   MAPS_API_KEY=a_tua_chave
   ```
4. Corre a app num emulador ou dispositivo.

## Limitações

- Projeto de 2018: usa as bibliotecas antigas `com.android.support` e uma versão antiga do Gradle. Para compilar no Android Studio atual é preciso migrar para AndroidX e atualizar o Gradle.
- Pede permissões que hoje teriam de ser pedidas em tempo de execução e justificadas (SMS e contactos).
- Não tem testes automáticos.
