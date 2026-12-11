# 🌊 Maré LN — Plataforma de Eventos do Litoral Norte

Plataforma web desenvolvida para facilitar a descoberta, divulgação e exploração de eventos no Litoral Norte de São Paulo.

O projeto reúne funcionalidades para explorar eventos, visualizar localizações no mapa, gerenciar favoritos e administrar conteúdos.

## 🚀 Funcionalidades

- Exploração de eventos por categorias e cidades.
- Visualização de detalhes dos eventos.
- Mapa interativo com localização dos eventos.
- Cadastro e autenticação de usuários.
- Recuperação e redefinição de senha.
- Gerenciamento de perfil.
- Sistema de favoritos.
- Divulgação e gerenciamento de eventos.
- Área administrativa para moderação de eventos.
- Integração com API para consulta e gerenciamento de dados.
- Renovação de tokens de autenticação.
- Upload de imagens dos eventos.

## 🛠️ Tecnologias utilizadas

| Tecnologia | Aplicação |
|---|---|
| Next.js | Estrutura da aplicação web |
| React | Construção das interfaces |
| TypeScript | Tipagem estática |
| Tailwind CSS | Estilização |
| Leaflet | Mapas interativos |
| Lucide React | Ícones |
| JavaScript | Lógica da aplicação |
| API REST | Comunicação com o servidor |

## 📁 Organização do projeto

```text
mareln-desktop/
├── public/
│   └── image/
├── src/
│   ├── app/
│   │   ├── admin/
│   │   ├── dashboard/
│   │   ├── eventos/
│   │   ├── explorar/
│   │   ├── favoritos/
│   │   ├── mapa/
│   │   ├── perfil/
│   │   └── ...
│   ├── components/
│   │   ├── admin/
│   │   ├── auth/
│   │   ├── eventos/
│   │   ├── mapa/
│   │   └── ...
│   ├── data/
│   └── lib/
├── package.json
└── README.md
```

## ⚙️ Como executar

### Pré-requisitos

- Node.js
- npm
- API do projeto em execução

### 1. Clone o repositório

```bash
git clone https://github.com/andradejvc/mareln-desktop.git
```

### 2. Acesse a pasta

```bash
cd mareln-desktop
```

### 3. Instale as dependências

```bash
npm install
```

### 4. Configure a API

Crie um arquivo `.env.local` na raiz do projeto e configure o endereço da API:

```env
NEXT_PUBLIC_API_URL=http://localhost:PORTA_DA_API
```

Substitua pela porta e pelo endereço corretos do servidor utilizado.

### 5. Inicie a aplicação

```bash
npm run dev
```

Acesse:

http://localhost:3000

## 📱 Versão Mobile

O projeto também possui uma versão desenvolvida com React Native e Expo.

[Maré LN Mobile](https://github.com/andradejvc/mareln-mobile)

## 👨‍💻 Desenvolvedor

João Victor Camargo Andrade

[GitHub](https://github.com/andradejvc)

---

Projeto desenvolvido para fins de aprendizado e aprimoramento de habilidades em desenvolvimento de software.
