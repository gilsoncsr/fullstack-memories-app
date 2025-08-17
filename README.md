# Fullstack Memories App

Aplicação fullstack de recordação de memórias, onde o usuário pode adicionar à uma timeline textos, fotos e vídeos de acontecimentos marcantes da sua vida, organizados por mês e ano.

## 🚀 Tecnologias

### Frontend (Web)

- **Next.js 13.4.2**: Framework React com SSR
- **React 18.2.0**: Biblioteca para interfaces de usuário
- **TypeScript**: Superset JavaScript com tipagem estática
- **Tailwind CSS 3.3.2**: Framework CSS utility-first
- **Axios**: Cliente HTTP
- **Day.js**: Manipulação de datas

### Backend (Server)

- **Node.js**: Runtime JavaScript
- **TypeScript**: Superset JavaScript com tipagem estática
- **Fastify**: Framework web rápido
- **Prisma**: ORM para banco de dados
- **PostgreSQL**: Banco de dados

### Mobile

- **React Native**: Framework para aplicações mobile
- **Expo**: Plataforma para desenvolvimento React Native
- **NativeWind**: Tailwind CSS para React Native
- **Expo Router**: Navegação entre telas

## 📁 Estrutura do Projeto

```
fullstack-memories-app/
├── web/           # Frontend Next.js
│   ├── src/       # Código fonte
│   ├── package.json # Dependências
│   └── next.config.js # Configuração Next.js
├── server/        # Backend Node.js
│   ├── src/       # Código fonte da API
│   ├── package.json # Dependências
│   └── prisma/    # Schemas do banco
├── mobile/        # Aplicação React Native
│   ├── src/       # Código fonte
│   ├── package.json # Dependências
│   └── app/       # Telas da aplicação
└── LICENSE        # Licença MIT
```

## ⚙️ Configuração

### Frontend (Web)

1. **Navegue para a pasta web:**

   ```bash
   cd web
   ```

2. **Instale as dependências:**

   ```bash
   npm install
   ```

3. **Execute em desenvolvimento:**
   ```bash
   npm run dev
   ```

### Backend (Server)

1. **Navegue para a pasta server:**

   ```bash
   cd server
   ```

2. **Instale as dependências:**

   ```bash
   npm install
   ```

3. **Configure o banco de dados:**

   ```bash
   npx prisma migrate dev
   ```

4. **Execute em desenvolvimento:**
   ```bash
   npm run dev
   ```

### Mobile

1. **Navegue para a pasta mobile:**

   ```bash
   cd mobile
   ```

2. **Instale as dependências:**

   ```bash
   npm install
   ```

3. **Execute o projeto:**
   ```bash
   npm start
   ```

## 🎯 Funcionalidades

- **Web**: Interface para visualização e criação de memórias
- **Mobile**: Aplicação mobile para captura e visualização
- **Server**: API para gerenciamento de memórias
- **Upload**: Suporte a fotos e vídeos
- **Timeline**: Organização por data
- **Autenticação**: Sistema de login com GitHub

## 🌐 Acesso

- **Web**: `http://localhost:3000`
- **Server**: `http://localhost:3333`
- **Mobile**: Via Expo Go

## 📝 Licença

Este projeto está sob a licença MIT e foi desenvolvido durante o NLW da Rocketseat.
