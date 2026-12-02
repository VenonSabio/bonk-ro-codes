# BONK RO promo codes

[Português](#português) · [English](#english)

`codes.json` is the list of BONK RO (Roblox) promo codes. The game servers
download it from
https://raw.githubusercontent.com/VenonSabio/bonk-ro-codes/main/codes.json
without a token, which is why this repo is public. It holds only `codes.json`,
this README and [schema.md](schema.md): no game code and no secrets. Secret
codes are stored only as hashes.

---

## Português

`codes.json` é a lista de códigos promocionais do BONK RO. Os servidores do
jogo baixam o arquivo pelo link acima, sem token, por isso o repositório é
público. Não coloque aqui código do jogo nem segredos.

### Editar um código no site do GitHub

1. Abra [codes.json](https://github.com/VenonSabio/bonk-ro-codes/blob/main/codes.json)
   e clique no lápis (**Edit this file**).
2. Faça a alteração (exemplos abaixo).
3. Clique em **Commit changes...**, escreva uma mensagem curta (por exemplo
   `codes: add NATAL2026`) e confirme com **Commit directly to the main branch**.
4. Os servidores veem a mudança em até uns 8 minutos (veja
   [Quanto tempo demora](#quanto-tempo-demora)).

Cuidados com o JSON: aspas duplas, vírgula entre um item e o próximo, nenhuma
vírgula depois do último item, `true`/`false` em minúsculas, sem comentários.
O nome do código vai em MAIÚSCULAS, só com `A-Z 0-9 - _`, de 3 a 32 caracteres.

**Adicionar um código.** Dentro de `"codes"`, acrescente um bloco (com vírgula
entre os blocos):

```json
"NATAL2026": {
  "enabled": true,
  "rewards": { "bonks": 750 },
  "maxUsesPerPlayer": 1,
  "label": "Evento de Natal"
}
```

**Ativar ou desativar.** Troque `"enabled": true` por `"enabled": false` (ou o
contrário). Desativar mantém o código no arquivo para reativar depois.

**Mudar recompensas.** Edite `"rewards"`. Dá para juntar tipos:

```json
"rewards": { "bonks": 1000, "items": ["TitleFirstBonk"], "xpBoostMinutes": 60 }
```

- `bonks`: de 1 a 100000.
- `items`: de 1 a 10 ids de cosméticos; o servidor confere no catálogo.
- `xpBoostMinutes`: de 1 a 1440 (24 horas).

**Prazo.** `"startsAt"` (começa) e `"expiresAt"` (acaba), sempre em UTC no
formato `AAAA-MM-DDTHH:MM:SSZ`. Pode usar só um dos dois.

```json
"startsAt": "2026-12-24T00:00:00Z",
"expiresAt": "2027-01-06T23:59:59Z"
```

UTC é a hora de Lisboa no inverno. No verão Lisboa é UTC+1, então 23:59 em
Lisboa vira `22:59:59Z`. Brasília é UTC-3.

**Lista exclusiva.** Só estes usuários do Roblox podem resgatar:

```json
"userIds": [12345678, 87654321]
```

O id aparece no link do perfil: `roblox.com/users/12345678/profile`.

**Limite global.** No máximo N resgates, somando todos os jogadores:

```json
"maxTotalUses": 100
```

### Códigos secretos

Tudo o que está em `"codes"` qualquer pessoa pode ler. Para sorteios,
streamers e códigos exclusivos, use a ferramenta `tools/codes.py` do
repositório privado `bonk-ro`. Ela grava só o hash em `"hashed"`:

```
cd %USERPROFILE%\Documents\bonk-ro
python tools\codes.py add K7QP-ZX93-MW2R --bonks 2000 --max-total 50 --secret --label "Sorteio dezembro"
```

- Ela mostra o hash, nunca o código, e imprime os comandos git para publicar.
  Ela não faz commit nem push sozinha.
- Ativar, desativar ou apagar: `python tools\codes.py disable K7QP-ZX93-MW2R`
  (também aceita o hash).
- Use códigos longos e aleatórios (12 caracteres ou mais). O hash é público, e
  um código curto ou óbvio pode ser descoberto testando palpites.
- Nunca escreva o código no `label`, na mensagem de commit ou em qualquer
  arquivo deste repositório. O `label` também é público aqui.
- A ferramenta espera este repositório clonado ao lado do `bonk-ro`
  (`Documents\bonk-ro-codes`), ou use `--file CAMINHO`.

### Quanto tempo demora

- O GitHub guarda o arquivo em cache (raw.githubusercontent.com) por até ~5 minutos.
- O jogo baixa a lista de novo a cada ~3 minutos.
- No total, até uns 8 minutos para os servidores verem a mudança. Não precisa
  reiniciar servidores.

### Se o arquivo ficar inválido

- Se o arquivo inteiro estiver inválido (JSON quebrado, `schema` errado), os
  servidores continuam com a última configuração boa que carregaram.
- Uma entrada inválida é pulada; os outros códigos continuam funcionando.
- Para achar o erro: `git pull` aqui e `python tools\codes.py validate` no
  `bonk-ro`. Ele mostra cada problema e onde está.

### Referência dos campos

Resumo; as regras exatas estão em [schema.md](schema.md).

| Campo | Obrigatório | O que é |
|---|---|---|
| `enabled` | sim | `true` ou `false` |
| `rewards` | sim | pelo menos uma recompensa: `bonks`, `items`, `xpBoostMinutes` |
| `maxUsesPerPlayer` | não | usos por jogador, 1–100 (padrão 1) |
| `startsAt`, `expiresAt` | não | início e fim em UTC, `AAAA-MM-DDTHH:MM:SSZ` |
| `userIds` | não | só estes usuários do Roblox podem resgatar |
| `maxTotalUses` | não | limite global de resgates, 1–10000 |
| `label` | não | nota para o admin, até 80 caracteres; os jogadores não veem |

---

## English

`codes.json` is the BONK RO promo code list. The game servers download it from
the link at the top without a token, so this repo is public. Don't put game
code or secrets here.

### Editing a code on the GitHub website

1. Open [codes.json](https://github.com/VenonSabio/bonk-ro-codes/blob/main/codes.json)
   and click the pencil (**Edit this file**).
2. Make the change (examples below).
3. Click **Commit changes...**, write a short message (for example
   `codes: add XMAS2026`) and confirm with **Commit directly to the main branch**.
4. Servers see the change within about 8 minutes (see [Timing](#timing)).

JSON pitfalls: double quotes, a comma between one item and the next, no comma
after the last item, lowercase `true`/`false`, no comments. Code names are
UPPERCASE, only `A-Z 0-9 - _`, 3 to 32 characters.

**Add a code.** Inside `"codes"`, add a block (with a comma between blocks):

```json
"XMAS2026": {
  "enabled": true,
  "rewards": { "bonks": 750 },
  "maxUsesPerPlayer": 1,
  "label": "Christmas event"
}
```

**Enable or disable.** Change `"enabled": true` to `"enabled": false` (or back).
Disabling keeps the code in the file so it can be switched on again.

**Change rewards.** Edit `"rewards"`. Types can be combined:

```json
"rewards": { "bonks": 1000, "items": ["TitleFirstBonk"], "xpBoostMinutes": 60 }
```

- `bonks`: 1 to 100000.
- `items`: 1 to 10 cosmetic ids; the server checks them against the catalog.
- `xpBoostMinutes`: 1 to 1440 (24 hours).

**Set a deadline.** `"startsAt"` and `"expiresAt"`, always UTC, written
`YYYY-MM-DDTHH:MM:SSZ`. Either one can be used alone.

```json
"startsAt": "2026-12-24T00:00:00Z",
"expiresAt": "2027-01-06T23:59:59Z"
```

UTC is Lisbon time in winter. In summer Lisbon is UTC+1, so 23:59 in Lisbon is
`22:59:59Z`. Brasília is UTC-3.

**Exclusive user list.** Only these Roblox users may redeem the code:

```json
"userIds": [12345678, 87654321]
```

The id is in the profile link: `roblox.com/users/12345678/profile`.

**Global cap.** At most N redemptions across all players:

```json
"maxTotalUses": 100
```

### Secret codes

Anyone can read what is in `"codes"`. For giveaways, streamers and exclusive
codes, use `tools/codes.py` from the private `bonk-ro` repo. It stores only the
hash, under `"hashed"`:

```
cd %USERPROFILE%\Documents\bonk-ro
python tools\codes.py add K7QP-ZX93-MW2R --bonks 2000 --max-total 50 --secret --label "December giveaway"
```

- It prints the hash, never the code, plus the git commands to publish. It
  never commits or pushes by itself.
- Enable, disable or remove: `python tools\codes.py disable K7QP-ZX93-MW2R`
  (the hash works too).
- Use long random codes (12+ characters). The hash is public, so a short or
  obvious code can be found by hashing guesses.
- Never write the code in the `label`, a commit message or any file in this
  repo. Labels are public here too.
- The tool expects this repo cloned next to `bonk-ro`
  (`Documents\bonk-ro-codes`), or pass `--file PATH`.

### Timing

- GitHub caches the file (raw.githubusercontent.com) for up to ~5 minutes.
- The game downloads the list again about every 3 minutes.
- In total, up to about 8 minutes before servers see a change. No server
  restart needed.

### Bad configs

- If the whole file is invalid (broken JSON, wrong `schema`), servers keep the
  last good config they loaded.
- An invalid entry is skipped; the other codes keep working.
- To find the mistake: `git pull` here, then `python tools\codes.py validate`
  in `bonk-ro`. It lists every problem and where it is.

### Field reference

Summary; the exact rules are in [schema.md](schema.md).

| Field | Required | Meaning |
|---|---|---|
| `enabled` | yes | `true` or `false` |
| `rewards` | yes | at least one reward: `bonks`, `items`, `xpBoostMinutes` |
| `maxUsesPerPlayer` | no | uses per player, 1–100 (default 1) |
| `startsAt`, `expiresAt` | no | start and end in UTC, `YYYY-MM-DDTHH:MM:SSZ` |
| `userIds` | no | only these Roblox users may redeem it |
| `maxTotalUses` | no | global redemption cap, 1–10000 |
| `label` | no | admin note, at most 80 characters; players never see it |
