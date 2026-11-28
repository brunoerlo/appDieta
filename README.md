# -Frango

O **-Frango** reúne alimentação, hidratação, treinos de força e evolução corporal em um aplicativo para Android e iOS. No painel inicial, você acompanha as metas do dia, registra água e retoma um treino em rascunho.

## Funcionalidades

| Aba | O que você pode fazer |
| --- | --- |
| **Início** | Conferir calorias e macronutrientes do dia, adicionar água e abrir os registros de treino e peso. |
| **Dieta** | Montar o diário por refeição, buscar alimentos na base brasileira TACO/IBGE, cadastrar itens próprios e consultar produtos por código de barras via Open Food Facts. As porções de alimentos são registradas em gramas e as de bebidas em mililitros. |
| **Treino** | Usar uma ficha pronta ou criar uma rotina, escolher a data do treino e registrar carga e repetições por série com a última sessão como referência. O histórico mostra a progressão de cargas e a estimativa de uma repetição máxima (1RM) por exercício. |
| **Evolução** | Acompanhar o peso diário e sua média móvel de sete dias, registrar gordura corporal e circunferências e comparar fotos da mesma pose lado a lado entre duas datas. |
| **Perfil** | Ajustar metas de calorias, macronutrientes, hidratação e peso, atualizar dados corporais e alternar entre os temas claro e escuro. |

## Conta e armazenamento

O cadastro e o login usam e-mail e senha pelo Supabase Auth. Durante o cadastro, você informa seus dados e define as metas iniciais. Os repositórios usam o Supabase para armazenar os registros da conta, com políticas de acesso por usuário (RLS). A busca de alimentos também consulta um catálogo SQLite no aparelho. As imagens de evolução ficam no armazenamento local do dispositivo.

## Como executar

O projeto usa Expo SDK 58, React Native 0.88, TypeScript e Expo Router. Para desenvolver, você precisa de Node.js, npm e um projeto Supabase com as migrações de [supabase/migrations](./supabase/migrations) aplicadas em ordem.

1. Instale as dependências com `npm ci`.
2. Copie [.env.example](./.env.example) para `.env`. Preencha `EXPO_PUBLIC_SUPABASE_URL` com a URL do projeto e `EXPO_PUBLIC_SUPABASE_KEY` com a chave pública (publishable ou anon).
3. Inicie o servidor com `npx expo start` e abra o aplicativo no dispositivo ou simulador.

## Estrutura do projeto

- [src/app](./src/app) reúne as cinco abas e as telas de autenticação, nutrição, treino e evolução.
- [src/database](./src/database) contém os repositórios, o catálogo local e as migrações SQLite.
- [src/services](./src/services) integra o cliente Supabase, o Open Food Facts e o armazenamento de fotos.
- [tests](./tests) contém a suíte automatizada.

## Qualidade e testes

```bash
npx expo lint
npx tsc --noEmit
npm test
```

## Licença

Distribuído sob a [licença MIT](./LICENSE).
