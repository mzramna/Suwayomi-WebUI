# Telas do Karasu

## Servidor 404 sem login

Segundo o `docs/karasu-integration.md` do Suwayomi-Server (fork), sem credencial o servidor pode responder 404 +
`WWW-Authenticate` nas rotas `/api/v1/karasu` (caso do modo `basic_auth`). A WebUI trata 404, 405 e 501 como servidor
upstream, sem a API do Karasu (`KarasuApiError.isUnsupported`): os recursos são escondidos sem mensagem de erro.

O resultado de `/health` fica em cache por 60 s (`HEALTH_CACHE_TTL_MS` em `hooks/useKarasu.ts`). Depois de autenticar, os
recursos podem continuar escondidos até o cache expirar e a tela ser aberta de novo, ou até a página ser recarregada.
