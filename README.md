# Suinocultura App

[![Build](https://img.shields.io/badge/build-passing-brightgreen)](https://github.com/mannowell/suinocultura-app)
[![License](https://img.shields.io/badge/license-MIT-blue)](./LICENSE)
[![Version](https://img.shields.io/badge/version-1.0.0-orange)](https://github.com/mannowell/suinocultura-app/releases)
[![Expo](https://img.shields.io/badge/expo-~53.0.20-black?logo=expo)](https://expo.dev/)
[![React Native](https://img.shields.io/badge/react%20native-0.79.5-61DAFB?logo=react)](https://reactnative.dev/)
[![TypeScript](https://img.shields.io/badge/typescript-~5.8.3-3178C6?logo=typescript)](https://www.typescriptlang.org/)

Aplicativo mobile para gerenciamento de granjas de suínos, desenvolvido com React Native, Expo e TypeScript.

---

## 🛠️ Tecnologias

- **Framework:** React Native 0.79.5
- **Plataforma:** Expo ~53.0.20
- **Linguagem:** TypeScript ~5.8.3
- **Roteamento:** Expo Router
- **Estado:** Zustand, Immer
- **Validação:** Zod
- **Utilitários:** date-fns, nanoid
- **Arquivos:** expo-file-system, expo-sharing

---

## ✨ Funcionalidades

- Interface mobile nativa para gestão de granjas
- Navegação com Expo Router
- Gerenciamento de estado com Zustand
- Validação de dados com Zod
- Persistência local com AsyncStorage
- Exportação de dados com expo-sharing
- Suporte a Android, iOS e Web

---

## 📋 Pré-requisitos

- [Node.js](https://nodejs.org/) >= 18.0.0
- [npm](https://www.npmjs.com/) >= 6.0.0
- [Expo CLI](https://docs.expo.dev/get-started/installation/) (opcional)
- [Expo Go](https://expo.dev/client) (para teste em dispositivo físico)

---

## 🚀 Instalação e Execução

```bash
# Clonar o repositório
git clone https://github.com/mannowell/suinocultura-app.git
cd suinocultura-app

# Instalar dependências
npm install

# Iniciar o servidor de desenvolvimento
npm start
```

### Plataformas:

```bash
# Android
npm run android

# iOS (requer macOS)
npm run ios

# Web
npm run web
```

Escaneie o QR code exibido no terminal com o app **Expo Go** para testar no dispositivo físico.

---

## 📁 Estrutura do Projeto

```
suinocultura-app/
├── App.tsx                    # Componente raiz da aplicação
├── app.json                   # Configuração do Expo
├── index.ts                   # Ponto de entrada (registerRootComponent)
├── tsconfig.json              # Configuração do TypeScript
├── package.json
├── assets/                    # Recursos estáticos
│   ├── adaptive-icon.png
│   ├── favicon.png
│   ├── icon.png
│   └── splash-icon.png
└── ...
```

---

## 📖 Uso

1. Inicie o servidor com `npm start`
2. Escaneie o QR code com o Expo Go (Android) ou Câmera (iOS)
3. O aplicativo será carregado no dispositivo
4. Navegue pelas funcionalidades de gestão da granja

---

## 🤝 Contribuindo

1. Faça um fork do projeto
2. Crie uma branch para sua feature (`git checkout -b feature/nova-feature`)
3. Commit suas alterações (`git commit -m 'Adiciona nova feature'`)
4. Push para a branch (`git push origin feature/nova-feature`)
5. Abra um Pull Request

---

## 👤 Autor

**Wellison Oliveira (mannowell)**

- GitHub: [@mannowell](https://github.com/mannowell)

---

## 📄 Licença

Este projeto está sob a licença MIT. Veja o arquivo [LICENSE](./LICENSE) para mais detalhes.
