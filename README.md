# Upuai Domain Connect Templates

Templates do protocolo [Domain Connect](https://www.domainconnect.org/) que descrevem as mudanças DNS que o Upuai precisa aplicar quando um cliente conecta um domínio próprio a um service na plataforma.

Padrão de arquivo: `<providerId>.<serviceId>.json` (mesma convenção do repo upstream [`Domain-Connect/Templates`](https://github.com/Domain-Connect/Templates)).

## Templates

| Arquivo | Provider ID | Service ID | Records |
|---|---|---|---|
| [`upuai.com.br.custom.json`](upuai.com.br.custom.json) | `upuai.com.br` | `custom` | CNAME (proxy) + TXT (verification) |

## Variáveis

| Nome | Descrição |
|---|---|
| `host` | Top-level canonical param. `@` para apex, `www`/`app`/etc. para subdomínios. Enviado fora de `vars`. |
| `target` | CNAME target (proxy do upuai.cloud). |
| `verifyHost` | Literal `_upuai-verify`. Host do TXT de verificação. |
| `verification` | Token hex (32 bytes). O prefixo `upuai-verify=` é aplicado pelo template. |

## Assinatura

Todas as apply URLs são assinadas com RSA-SHA256. A chave pública correspondente está publicada como TXT em:

```
$ dig +short TXT _dck1.upuai.com.br
"p=1,a=RS256,d=<base64-DER>"
```

O canonical signed query inclui `sig=` excluído (apenas ele) e `key=` incluso, em ordem alfabética com os outros params (Railway-style).

## Onboarding por DNS provider

- **Cloudflare**: allowlist manual. Submeter via email `domain-connect@cloudflare.com` apontando pra raw URL deste repo. Doc: <https://developers.cloudflare.com/dns/reference/domain-connect/>.
- **GoDaddy / IONOS / outros**: aceitam self-serve via discovery DNS. Funciona desde que `_domainconnect.<apex>` resolva e a chave pública esteja válida.

## Histórico

Modelado em cima do [template do Railway](https://github.com/railwayapp/Domain-Connect-Templates/blob/add-railway-template/railway.com.custom.json) — caso de uso quase idêntico (custom domain de plataforma, CNAME + TXT verification).
