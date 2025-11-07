# ATV-projeto-ECOTRACK
Uma aplicação web (ou mobile) que ajuda usuários a monitorar e melhorar seus hábitos sustentáveis do dia a dia — como reduzir consumo de energia, reciclar lixo, usar transporte público e economizar água.
# EcoTrack

EcoTrack é uma aplicação web para rastrear e incentivar hábitos sustentáveis do dia a dia. O objetivo do projeto é ajudar os usuários a monitorar ações positivas para o meio ambiente, como reduzir o consumo de energia, reciclar resíduos e utilizar transportes mais ecológicos.

## Funcionalidades

- Cadastro e login de usuários
- Registro de hábitos sustentáveis
- Visualização de estatísticas semanais e mensais
- Sistema de pontos e conquistas
- Ranking global de sustentabilidade
- Notificações e lembretes personalizados

## Tecnologias Utilizadas

**Frontend**
- HTML, CSS, JavaScript
- Framework sugerido: React.js ou Next.js

**Backend**
- Python (FastAPI)
- Banco de dados: PostgreSQL ou MongoDB
- Autenticação via JWT

**Infraestrutura**
- Deploy: Vercel (frontend) e Render/Railway (backend)

## Estrutura do Projeto


## Instalação e Execução

### Backend (FastAPI)

1. Clone o repositório:
   ```bash
   git clone https://github.com/SEU_USUARIO/EcoTrack.git
   cd EcoTrack/backend
python -m venv venv
source venv/bin/activate  # Linux/Mac
venv\Scripts\activate     # Windows
pip install -r requirements.txt
uvicorn app.main:app --reload
cd ../frontend
npm install
npm run dev
