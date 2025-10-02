# `Pixel tchat` Application

A full-stack tchat application built with modern technologies.


<img src="../assets/pixel-tchat.png" alt="Pixel-tchat logo">  


## 🚀 Quick Start

### For New Developers
```bash
cd infra
./setup-dev-env.sh
```

### Start Development Environment
```bash
cd infra
./start.sh
```

## 📁 Project Structure

```
├── frontend/          # Next.js frontend application
├── backend/           # NestJS backend API
├── infra/            # Docker infrastructure & scripts
└── eslint-config/    # Shared ESLint configuration
```

## 🛠️ Development

All infrastructure management is handled in the `infra/` directory:

- **Environment Setup**: `infra/setup-dev-env.sh`
- **Start Services**: `infra/start.sh`
- **Configuration**: `infra/docker-compose.yml`

## 📚 Documentation

- [Infrastructure Setup](./infra/README.md) - Detailed setup and configuration
- [Backend API](./backend/README.md) - API documentation and development
- [Frontend App](./frontend/README.md) - Frontend development guide

## 🔧 Services

When running, the application provides:

- **Frontend**: http://localhost:3000
- **Backend API**: http://localhost:4000  
- **Database**: PostgreSQL on localhost:5432
- **pgAdmin**: http://localhost:8081
- **Redis**: localhost:6379

## 🔒 Security

- All sensitive configuration is auto-generated
- `.env` files are excluded from version control
- Only `.env.example` templates are committed

