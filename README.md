# Experimento de interface com gluestack UI

Tela em TypeScript com campo de idade e botão de cálculo, criada para estudar componentes do gluestack UI.

## Compatibilidade

**🔴 Requer realinhamento.** Expo SDK 48 (`~48.0.17` no manifesto e `48.0.21` no lockfile), React Native `0.72.3`, React `18.2.0`. A CLI vem com o pacote `expo`. O React Native do lockfile declara Node.js `>=16`; esse requisito mínimo não garante compatibilidade com todas as versões posteriores do Node.

O SDK 48 usa a família React Native 0.71, enquanto o projeto fixa 0.72.3. Vários pacotes gluestack foram declarados como `latest`, mas o lockfile registra as versões da época. O pacote de desenvolvimento `@expo/webpack-config` é legado e foi depreciado em favor de Metro para web. O botão em `App.tsx` também não tem `onPress`.

## Como executar em uma cópia local

```bash
git clone https://github.com/murillobenicio/Expo-Gluestack.git
cd Expo-Gluestack
npm ci --legacy-peer-deps
# Na cópia de trabalho, alinhe as bibliotecas nativas ao SDK 48
npx expo install --fix
npx expo install --check
npx expo-doctor@latest
npx expo start --clear
```

Use o Expo Go correspondente ao SDK 48 em um Android físico ou emulador, se o binário estiver disponível. Com o emulador aberto, pressione `a` no terminal. Para iOS, a versão histórica pode ser usada no simulador em macOS. Em iPhone físico, esses SDKs exigem um build próprio compatível ou a atualização do projeto. [Versões do Expo Go](https://expo.dev/go)

Para preservar o exercício, porte a tela `App.tsx` para um projeto novo e conecte o campo e o botão. Para reproduzir a versão histórica, alinhe o React Native em uma cópia local antes de abrir o Expo Go.

**Verificação de dezembro de 2026.** A instalação com Node.js 22.22.1 e npm 9.2.0 foi interrompida pela indisponibilidade de DNS para o registro npm no ambiente da auditoria. A inicialização do Metro e a execução em dispositivo permanecem sem confirmação.
