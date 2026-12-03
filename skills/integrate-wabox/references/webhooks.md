# Webhooks

`POST` JSON na URL configurada por tipo. Headers: `Content-Type: application/json`, `User-Agent: Wabox-Webhook/1.0`, `X-Wabox-Event`, `X-Wabox-Event-Id`, `X-Wabox-Instance-Id`, `X-Wabox-Signature: t=<unix>,v1=<hex>`.

A assinatura é `v1 = HMAC-SHA256(secret, "<t>.<corpo cru>")`. Compare em tempo constante e rejeite `|now - t| > 300 s`. Em TS/JS, `constructWebhookEvent({ body, headers, secret })` de `@wabox/sdk/webhooks` faz isso e devolve o evento tipado. Com `use_workspace_webhooks: true`, o segredo efetivo vem de `GET /account/webhooks`; com configuração própria, de `GET /webhooks`. O GET da instância não resolve a herança. Na rotação, entregas já enfileiradas usam o segredo anterior; mantenha-o durante a janela de retries (~7 h 11 min, mais margem para atraso na fila). O timestamp da assinatura é renovado a cada tentativa; não confunda com `momment`.

Uma resposta `2xx` conta como entregue. O timeout é 10 s, com 1 entrega e 5 reenvios (`10s, 1m, 10m, 1h, 6h`), e depois disso a falha é definitiva (logs no painel). Não há garantia de ordem, porque entregas concorrentes e retries podem se ultrapassar. Valide, persista em inbox/fila durável com unicidade `(instance_id, event_id)`, responda `200` rapidamente e processe em worker. Se a persistência falhar, responda `5xx`. Eventos duplicados já persistidos recebem `200`; o worker precisa de retry próprio para não perder o evento após o ACK.

Para rotear com segurança, use `instance_id`, `type` e `event_id` do corpo verificado. Os headers correspondentes não são cobertos pelo HMAC; compare-os ao corpo e rejeite divergências. Em um workspace com vários clientes, resolva o tenant pelo mapeamento local da instância. `constructWebhookEvent` valida assinatura, JSON e tipo conhecido, não todos os campos em runtime; valide os campos necessários antes de persistir/processar.

Envelope comum: `{ type, event_id, instance_id, momment (epoch ms), … }`.

## `received`

```json
{
  "type": "received", "event_id": "01J…", "instance_id": "uuid", "momment": 1786968300000,
  "message_id": "3EB0…", "phone": "5511988887777",
  "chat_lid": "9876…@lid", "sender_lid": "9876…@lid",
  "from_me": false, "from_api": false, "is_group": false, "is_newsletter": false,
  "is_edit": false, "forwarded": false, "broadcast": false, "waiting_message": false,
  "status": "RECEIVED", "chat_name": "Maria", "sender_name": "Maria",
  "participant_phone": "5511888888888", "participant_lid": "1234@lid",
  "reference_message_id": "3EB1…",
  "text": { "message": "Olá!" }
}
```

Campos opcionais de grupo (`participant_*`), citação (`reference_message_id`) menções (`mentioned: [{ phone, lid }]`, quem o texto/legenda cita com `@<dígitos do número ou do LID>`) origem do anúncio (`referral` com `source_id`, `source_type`, `ctwa_clid`, `headline`… no formato do `referral` da API oficial da Meta, na mensagem de quem veio por anúncio Click to WhatsApp) e status respondido (`quoted_message` com `phone: "status@broadcast"`, `participant_phone`, `from_me` e o conteúdo do status em `text`/`image`/`video`; a imagem completa em `url` enquanto o status existe e a miniatura em `thumbnail_url`) só aparecem quando aplicáveis. Mensagens normalmente têm um bloco de conteúdo; notificações e placeholders podem não ter nenhum. Não exija `text`/mídia em todo evento.

Blocos de conteúdo:

| Bloco | Campos |
| --- | --- |
| `text` | `message`, e com prévia de link: `title`, `description`, `url`, `thumbnail_url` |
| `image` / `video` / `audio` / `document` / `sticker` | `mime_type`, `url` (assinada, 24 h), `thumbnail_url`, `caption`, `width`, `height`, `file_size`, `sha256`, `view_once`; `video.seconds/is_gif`, `audio.ptt/seconds`, `document.file_name/title/page_count`, `sticker.animated`; se falhou o download: sem `url` + `download_error` |
| `location` | `latitude`, `longitude`, `name`, `address`, `url` |
| `contact` / `contacts[]` | `display_name`, `vcard`, `phones[]` |
| `reaction` | `value` (vazio = removida), `time`, `reaction_by`, `referenced_message { message_id, from_me, phone }` |
| `poll` / `poll_vote` | `question`, `options[{name}]`, `poll_max_options` / `poll_message_id`, `options[]` |
| `buttons_response` / `list_response` | `button_id`, `message` / `selected_row_id`, `title`, `message` (e `reference_message_id`, que aponta para a mensagem interativa) |
| `buttons` / `list` | interativos recebidos de outras contas |
| `event` / `event_response` | `name`, `description`, `start_at`, `end_at`, `location`, `canceled` / `event_message_id`, `response` (going…), `extra_guests` |
| `product` / `order` | snapshot do card / pedido (`order_id`, `token`, `item_count`, `status`, `total`); consulte o pedido em `GET /business/orders/{id}?token=` |
| `newsletter_invite` | `newsletter_id`, `name`, `caption` |
| `notification` + `notification_parameters[]` | eventos de chat sem conteúdo: `REVOKE`, `GROUP_CREATE`, `GROUP_CHANGE_SUBJECT|DESCRIPTION|ICON`, `GROUP_PARTICIPANT_ADD|REMOVE|PROMOTE|DEMOTE|LEAVE|INVITE`, `MEMBERSHIP_APPROVAL_REQUEST`, `CALL_RECEIVED|MISSED|MISSED_VOICE|MISSED_VIDEO`, `E2E_ENCRYPTED`, `CIPHERTEXT`, `PROFILE_NAME_UPDATED`, `PROFILE_PICTURE_UPDATED` |
| `unsupported` | `{ wa_type }` |

Outros campos de `received`: `sender_photo`, `message_expiration_seconds` + `expires_at` (mensagens temporárias).

Notas: `waiting_message: true` é placeholder (o definitivo vem depois com o mesmo `message_id`, outro evento). Edições também reutilizam o ID, então deduplicar toda mensagem por `message_id` descartaria atualizações legítimas. Faça upsert por instância/chat/mensagem e aplique eventos de edição, revogação e reação. `from_me` só chega com `notify_sent_by_me` ligado e cobre só o que o número envia por fora da API (celular, WhatsApp Web): o WhatsApp não devolve ao Wabox o que ele mesmo envia, então envio pela API não gera `received` (confirme por `delivery`/`message_status`) e `from_api` vem sempre `false` no webhook. Grave `from_me` como mensagem enviada pelo atendente no aparelho, sem disparar automação de entrada. Numa mensagem de grupo, `phone` é o grupo (use-o para responder no grupo) e `participant_phone` é quem enviou (use-o para responder no privado).

## `delivery`

```json
{ "type": "delivery", "event_id": "…", "instance_id": "…", "momment": 1786968420000,
  "operation": "send", "wabox_id": "wbx_…", "message_id": "3EB0…", "phone": "5511988887777",
  "error": "phone is not on WhatsApp", "error_code": "phone_not_on_whatsapp" }
```

Só para envios e ações pela API. Significa envio concluído (ou falhou), não entrega ao destinatário. `error`/`error_code` só em falha. `phone` é o destino como foi enviado; `canonical_phone` (quando o Wabox conhece, via `verify_phone` ou cache) é o número para onde a mensagem foi, que pode diferir no nono dígito, e é o número com que `received`/`message_status` dessa conversa chegam. Use-o para ligar respostas à conversa. `message_id` é o mesmo da resposta HTTP: o da mensagem nova ou, em ações, o da mensagem referenciada. `operation` (`send`, `edit`, `delete`, `reaction`, `remove_reaction`, `pin`, `unpin`, `poll_vote`, `event_response`) diz o que foi feito. Só `operation: "send"` com `error_code` é erro de envio. Nas outras, a ação falhou e a mensagem referenciada continua como estava. `wabox_id` também correlaciona com a chamada original.

## `message_status`

```json
{ "type": "message_status", "event_id": "01J…", "instance_id": "uuid",
  "ids": ["3EB0…"], "phone": "5511988887777", "status": "READ",
  "momment": 1786968420000, "is_group": false, "phone_device": 0 }
```

Estados: `PENDING`, `SENT`, `RECEIVED`, `READ`, `READ_BY_ME`, `PLAYED`. Processe cada ID de `ids[]`. Há um recibo por aparelho do contato. `phone_device` vale `0` para o celular principal e `1+` para aparelho vinculado, e é só o slot, sem identificar o aparelho. Cada recibo tem `event_id` próprio, e o primeiro `RECEIVED` já é ✓✓. `SENT` vem do próprio celular da instância (não é ack do servidor; ✓ equivale a `delivery` sem `error`) e pode chegar depois de `RECEIVED`. `READ_BY_ME` indica leitura pelo próprio número, não pelo destinatário. Em grupos pode haver `participant_phone`: `RECEIVED` vem uma vez por mensagem (o primeiro participante), `READ`/`PLAYED` vêm por participante; preserve-os. Recibos podem chegar antes do `delivery` ou da resposta HTTP; guarde-os para reconciliação e não regrida um estado confirmado por causa de um evento atrasado.

## `instance_status`

```text
{ "type": "instance_status", "status": "starting|qr|connecting|connected|disconnected|logged_out|banned|stopped", "previous_status": "…", "phone": "5511999998888", "disconnect_reason": "network|stream_replaced|logged_out|banned|stopped|engine_shutdown|qr_timeout|unknown", "reason": "…", … }
```

É o único webhook de conexão e substituiu `connected`/`disconnected` (`connected_url`/`disconnected_url` não existem mais). Cada mudança de status gera um evento, com o mesmo `status` de `GET /status`. `previous_status`, `phone` (só em `connected`), `disconnect_reason` (só quando a mudança veio de uma queda) e `reason` (texto livre, só para log) são opcionais. Com `qr`, o número aguarda leitura: comece a mostrar `GET /qr-code`. O código nunca vem no webhook e não há um evento por QR gerado. Com `connected`, libere o canal. `logged_out` precisa de novo QR. Em `banned`, suspenda os envios e investigue com o suporte; o evento não garante se o bloqueio é permanente. `disconnected` é queda temporária (`network`, `stream_replaced`, `engine_shutdown`, `unknown`) e o Wabox cuida da reconexão. A exceção é `qr_timeout`: ninguém leu o QR em ~13 min e o pareamento parou, então chame `GET /qr-code` quando o usuário quiser conectar. Um `stream_replaced` repetido indica que outra sessão assumiu a credencial, então investigue. `stopped` é instância parada: confira `GET /status` e retome conforme a operação desejada. Não dispare `POST /restart` automático a cada queda. Use `momment` e reconciliação de status para que eventos antigos não derrubem um canal já reconectado. Configure com `instance_status_url` (ou a URL única) e silencie com `ignore_instance_status_callback`.

## `chat_presence`

`{ "type": "chat_presence", "phone": "…", "status": "AVAILABLE|UNAVAILABLE|COMPOSING|PAUSED|RECORDING", "last_seen": … }` — `AVAILABLE`/`UNAVAILABLE` só de contatos consultados em `GET /contacts/{phone}/presence` e com `always_online` ligado

## Filtros (em `PUT /webhooks`)

`ignore_groups`, `ignore_private`, `ignore_text|image|video|audio|document`, `notify_sent_by_me`, `notify_status` (status/stories dos contatos em `status@broadcast`; desligado por padrão). Prefira filtrar aqui a descartar no seu lado.
