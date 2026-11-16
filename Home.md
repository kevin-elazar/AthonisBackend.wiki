# Athonis API (backend)

Servidor do **Athonis**, sistema de roteirização e acompanhamento de entregas B2B desenvolvido como TCC de Engenharia de Software na Católica SC, com piloto na empresa parceira.

- **Stack:** NestJS + TypeORM + PostgreSQL, Docker Compose, Prometheus/Grafana, Sentry
- **Ambientes:** staging (push em `desenvMobile`) e produção (release em `master`), numa VPS Linux com HTTPS automático
- **CI/CD:** GitHub Actions (lint, testes com cobertura, e2e contra PostgreSQL, SonarCloud, imagem no GHCR e deploy por runner self-hosted)

## Documentação

A documentação completa do projeto (requisitos, casos de uso, arquitetura C4, modelo de dados, ADRs, deploy, monitoramento e LGPD) fica na Wiki do repositório principal:

➡️ **[Wiki do Athonis](https://github.com/kevin-elazar/AthonisMobile/wiki)**

## Repositórios

| Repositório | Papel |
|---|---|
| [AthonisMobile](https://github.com/kevin-elazar/AthonisMobile) | App do motorista (Expo / React Native), repositório principal do TCC |
| [AthonisBackend](https://github.com/kevin-elazar/AthonisBackend) | Esta API e a infraestrutura (`infra/`) |
| [athonis-front-end](https://github.com/kevin-elazar/athonis-front-end) | Painel web (Next.js) |

Como rodar localmente: veja o [README](https://github.com/kevin-elazar/AthonisBackend#readme) e [`infra/README.md`](https://github.com/kevin-elazar/AthonisBackend/blob/master/infra/README.md).
