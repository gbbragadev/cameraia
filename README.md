# CameraIA

Sistema SaaS para monitoramento de câmeras de segurança com IA (Claude Vision) e alertas via WhatsApp.

> **AVISO**: Este repositório foi inicializado após perda acidental de arquivos fonte durante setup de git. O código fonte completo do backend e Android pode precisar ser restaurado de backup.

## Componentes

- `backend/` - FastAPI + Celery + pyftpdlib + PostgreSQL
- `frontend/` - Next.js 
- `whatsapp-gateway/` - Node + Baileys para WhatsApp
- `android/` - App Kotlin para discovery/config de câmeras

## Como rodar (Docker)

```bash
cp .env.example .env   # preencha chaves
docker compose up --build -d
```

Ver logs do WhatsApp para QR code:
docker compose logs -f whatsapp

## Documentação adicional

- CLAUDE.md - Instruções para agentes
- cameraia-mvp-v2-escopo.md - Escopo do projeto
- cameraia-antigravity-prompt.md

## Status

Repositório criado via gh em 2026-07-06.
