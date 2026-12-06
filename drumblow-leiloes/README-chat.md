# Chat Hermes — provisionamento e operação (1.6.5)

A aba **💬 Chat** do painel conversa com um agente Hermes que roda **no servidor**, junto do app,
com acesso somente-leitura aos bancos dos leilões. Ele analisa lotes, calcula o desembolso com as
taxas de cada casa e **propõe** grupos "quero só 1" — quem cria os vigias é o painel, e só depois do
seu "Confirmar".

## 1. Chave do provedor (passo único, por instalação)

O agente usa `deepseek-v4.1-flash` pelo provider `opencode-go`, com a **mesma chave** que o Hermes
principal já usa. Ela vive em `chat-hermes/.env` (fora do backup, dono `1000:1000`, modo `600`).

```bash
KEY_LINE="$(grep -E '^OPENCODE_GO_API_KEY=' ~/umbrel/app-data/hermes-agent/data/hermes/.env)"
[ -n "$KEY_LINE" ] || { echo "chave não encontrada no Hermes principal"; exit 1; }
printf '%s\n' "$KEY_LINE" > ~/umbrel/app-data/drumblow-leiloes/chat-hermes/.env
chmod 600 ~/umbrel/app-data/drumblow-leiloes/chat-hermes/.env
chown 1000:1000 ~/umbrel/app-data/drumblow-leiloes/chat-hermes/.env
```

Nada é impresso. Se a chave do Hermes principal for rotacionada, repita o bloco.

## 2. Conferir que subiu

```bash
# de dentro da rede (o app_proxy do umbrelOS responde 302 antes do painel)
curl -s -o /dev/null -w '%{http_code}\n' http://127.0.0.1:8790/api/chat/state     # 302

# saúde do bridge (sonda pública, sem token)
docker ps --format '{{.Names}}\t{{.Status}}' | grep drumblow-leiloes_chat        # healthy

# dentro do container web: estado real, com a sessão admin
#   GET /api/chat/state → {disponivel:true, thinking_ok:true, motivo:null}
```

Se `disponivel:false`, o `motivo` diz o que falta: `sem_chave` (§1), `patch_ausente` (o patch do
thinking não está no `src/` — rode `deploy/publicar.sh`), `chat_nao_configurado` (token ausente;
o `pre-start` recria no próximo start do app).

## 3. Thinking

O raciocínio do modelo aparece na tela porque três arquivos do `hermes_cli` da imagem são
**montados** por cima com o patch do thinking (`chat/patches/0.23.1-patch.1/`, com `SHA256SUMS`).
O bridge recusa subir se o hash não bater — nesse caso o chat responde 503 `patch_ausente` e o resto
do app continua funcionando.

Atualizar a imagem do Hermes exige **rebase do patch** (o `BASELINE.json` guarda os hashes da
`0.23.1-patch.1`); sem rebase, o chat fica desligado por segurança.

## 4. Dados e backup

| O quê | Onde | Backup |
|---|---|---|
| Transcripts das conversas | `chat-data/transcripts/*.jsonl` | **sim** |
| Logs do bridge | `chat-data/logs/` | não |
| Home do agente (sessões do Hermes, config) | `chat-hermes/` | não |
| Token interno do bridge | `chat-token.env` | não (segredo) |
| Chave do provedor | `chat-hermes/.env` | não (segredo) |

## 5. Escopo

Admin-only, e **só na rede local/tailnet**: no domínio público a aba aparece desabilitada. A ação de
dinheiro (criar vigia/grupo) só acontece via card de confirmação no painel — o agente nunca escreve
no `bot.db`.
