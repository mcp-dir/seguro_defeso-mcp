---
name: seguro_defeso-mcp
description: Skill da REST API do Seguro Defeso na MCP.AI: 1 endpoint em /api/seguro_defeso. Verifica o recebimento do Seguro Defeso por um beneficiário a partir do CPF e do NIS. Hospedado pela plataforma, sem credenciais, pague por consulta com crédito pré-pago. Autentique com workspace API key (sk_live) gerada em app.mcp.ai/settings/api-keys. Use quando o usuário pedir algo coberto pelos endpoints.
---

# Seguro Defeso — REST API skill

Você tem acesso à **Seguro Defeso** REST API na MCP.AI.

> Verifica o recebimento do Seguro Defeso por um beneficiário a partir do CPF e do NIS. Hospedado pela plataforma, sem credenciais, pague por consulta com crédito pré-pago.

## Base URL

```
https://api.mcp.ai/api/seguro_defeso
```

Todo endpoint é um **POST** na Base URL + o path abaixo. Os parâmetros vão no corpo JSON.

## Autenticação

Inclua em toda request:

```
Authorization: Bearer sk_live_...
Content-Type: application/json
```

> Gere sua chave em **https://app.mcp.ai/settings/api-keys** (workspace API key `sk_live_…`, não expira, revogável). Uma única chave serve pra todos os seus MCPs.

## Formato de resposta

```json
{ "ok": true, "tool": "<tool_id>", "result": <payload> }
```

## Exemplo cURL

```bash
curl -X POST https://api.mcp.ai/api/seguro_defeso/consultar \
  -H "Authorization: Bearer sk_live_..." \
  -H "Content-Type: application/json" \
  -d '{"Cpf":"...","Nis":"..."}'
```

## Reportar problemas

Se um endpoint retornar erro, vazio ou dado inesperado, reporte (não desista calado): **POST /api/seguro_defeso/report** com `{ "message": "...", "context"?: "...", "conversation"?: [...] }`. Isso notifica o time da MCP.AI.

## Endpoints (1)

#### `seguro_defeso_consultar`

Verifica o recebimento do Seguro Defeso por um beneficiário a partir do CPF e do NIS. _(POST /api/seguro_defeso/consultar)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `Cpf` | string | Sim | Parâmetro de consulta "Cpf". |
| `Nis` | string | Sim | Parâmetro de consulta "Nis". |
| `completo` | boolean | Não | Opcional. Por padrão (false) listas longas vêm resumidas aos primeiros itens, com a contagem total preservada. Use true para a resposta COMPLETA na mesma consulta. |

---

Este MCP também funciona via **conexão MCP** (Claude / Cursor) em `https://api.mcp.ai/p_seguro_defeso` — veja o [README](../../README.md). A skill acima é pra consumir a **REST API** direto (agente próprio / código).
