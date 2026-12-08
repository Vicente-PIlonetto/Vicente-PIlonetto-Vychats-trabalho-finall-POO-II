[English](README.md) · **Português (Brasil)**

# VyChat (trabalho de POO II)

> Esta é a primeira versão do VyChat. O projeto continua no [VyChat Small](https://github.com/Vicente-PIlonetto/VychatSmall), reescrito em Node.js.

Aplicativo de chat auto-hospedado com servidores, mensagens diretas, amigos, anexos de arquivos e um launcher integrado para iniciar o backend. Feito como trabalho final da disciplina de Programação Orientada a Objetos II.

## Visão geral

O VyChat é um projeto full-stack com:

- Backend em FastAPI com WebSockets para atualizações em tempo real.
- Frontend estatico em HTML/CSS/JS.
- Dados no PostgreSQL (via `psycopg`), com exportações diárias em JSON e arquivos de mídia em disco.
- Launcher interativo para iniciar e configurar o servidor.
- Suporte opcional ao Tailscale Funnel para acesso externo.
- Login opcional com Google, quando há um client ID configurado.

## Requisitos

- Python 3.10 ou superior
- Pip atualizado
- Um servidor PostgreSQL, configurado no `.env` (`DATABASE_HOST`, `DATABASE_PORT`, `DATABASE_DB`, `DATABASE_USER`, `DATABASE_PASSWORD`)

## Instalação rápida

1. Instale as dependências:

```bash
pip install -r requirements.txt
```

2. Inicie o launcher:

```bash
python launcher.py
```

3. Abra no navegador:

```
http://127.0.0.1:8000/login
```

## Como Usar o Launcher

O `launcher.py` oferece um menu interativo para:

- Definir host e porta do servidor.
- Abrir o navegador automaticamente.
- Definir diretório de dados personalizado.
- Iniciar o Tailscale Funnel.

Atalhos:

- `Ctrl+R` recarrega o servidor.
- `Ctrl+C` encerra o servidor.

## Armazenamento de Dados

Por padrão, os arquivos de dados ficam em:

```
backend/data/
```

Você pode alterar o caminho com a variável de ambiente:

Windows (PowerShell):

```bash
$env:CIPHERLINE_DATA_DIR="C:\caminho\para\dados"
```

Windows (CMD):

```bash
set CIPHERLINE_DATA_DIR=C:\caminho\para\dados
```

Linux/macOS:

```bash
export CIPHERLINE_DATA_DIR="/caminho/para/dados"
```

O launcher salva as configurações em `backend/data/launcher_config.json`.

## Estrutura do Projeto

- `backend/` aplicação FastAPI, rotas, storage e modelos.
- `frontend/` interface web estática.
- `launcher.py` menu interativo para subir o servidor.
- `requirements.txt` dependências Python.
- `api/index.py` ponto de entrada para hospedagem serverless (Vercel).

## Deploy

O `api/index.py` serve de ponto de entrada no Vercel. Os arquivos `render.yaml` e `vercel.json` citados em versões anteriores deste README não estão no repositório.

Para deploy local ou em VPS, basta seguir a instalacao rapida e manter o processo rodando.

## Observações

- O launcher abre o navegador automaticamente (configuravel).
- Tailscale Funnel exige o CLI do Tailscale instalado e autenticado.

## Limitações conhecidas

- Trabalho acadêmico; não há testes automatizados.
- Um arquivo `.env` e dados de exemplo estão versionados no repositório. Trate as credenciais deles como expostas e troque-as.
- O `backend/crypto.py` (embaralhamento de texto com XOR e Base64) não é usado pela aplicação e não é criptografia.

## Créditos

Contribuidores do repositório: Vicente Pilonetto e [cauan-riffel](https://github.com/cauan-riffel). Veja o histórico de commits para detalhes.
