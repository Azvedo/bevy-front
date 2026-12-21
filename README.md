# Bevy

Aplicativo móvel para organizar e encontrar **peladas de futebol**. Quem organiza cria a partida com local no mapa, data, vagas, nível e preço; quem quer jogar busca partidas, entra e acompanha as suas inscrições. Também é possível convocar prestadores de serviço para o evento.

Este repositório contém o **front-end** do app (React Native + Expo). A API fica em um serviço separado, que não está neste repositório.

## Funcionalidades

- **Autenticação:** cadastro, login, recuperação de senha (envio e verificação de código, definição de nova senha) e renovação automática do token.
- **Criação de partidas:** local escolhido no mapa, data e hora, número de vagas, nível (casual, amador ou semiprofissional), tipo de campo e custos.
- **Busca e inscrição:** feed de partidas com filtros, entrada e saída de partidas.
- **Minhas partidas:** partidas em que o usuário está inscrito e as que ele criou, com telas de detalhes separadas para jogador e organizador.
- **Prestadores de serviço:** cadastro de serviços e busca de prestadores para convocar para uma partida.
- **Pagamento:** interface de pagamento da inscrição (Pix e cartão de crédito).
- **Perfil:** visualização do perfil em diferentes modos.

## Tecnologias

- [React Native](https://reactnative.dev/) e [Expo](https://expo.dev/) (SDK 54), com [Expo Router](https://docs.expo.dev/router/introduction/) para navegação
- TypeScript
- Axios (cliente HTTP, com interceptador para renovar o token)
- `react-native-maps` e `expo-location` (mapa e localização)
- `expo-secure-store` e AsyncStorage (armazenamento de tokens e dados locais)

## Estrutura

```
app/
├── (auth)/      # login, cadastro e recuperação de senha
├── (main)/      # home, busca, minhas partidas, detalhes e perfil
└── screens/     # criação de partida e de serviço, busca de serviços e pagamento
components/      # componentes reutilizáveis (mapa, tema, UI)
services/        # chamadas à API (auth, eventos, busca, usuário)
hooks/           # hooks de tema e esquema de cores
constants/       # tema
```

## Como rodar

Pré-requisitos: [Node.js](https://nodejs.org/) e, para testar em um dispositivo, o app Expo Go ou um emulador Android/iOS.

```bash
npm install
npx expo start
```

No terminal do Expo, pressione `a` para abrir no Android, `i` para iOS ou `w` para web.

A URL base da API é definida em `services/api.ts`. Para rodar o app com dados, é preciso ter a API em execução e apontar essa URL para ela.

## Equipe

Projeto desenvolvido em equipe. Rafael Alves ([Azvedo](https://github.com/Azvedo)) foi responsável por grande parte do front-end. Também contribuíram [iianmelo](https://github.com/iianmelo), [JoaoFellows](https://github.com/JoaoFellows) e [mbl-cin](https://github.com/mbl-cin).
