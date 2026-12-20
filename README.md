# slowdns-installer

Instalador do servidor SlowDNS (DNSTT) para VPS Linux amd64 com systemd.

## Instalar (um comando, como root)

```sh
bash <(curl -fsSL https://raw.githubusercontent.com/Willapela/slowdns-installer/main/setup.sh)
```

O script pergunta o **domínio NS** e o **destino SSH**, gera as chaves, cria o serviço `slowdns`
e mostra no final o IP, o domínio e a chave pública para colocar no app cliente.

Depois use o menu:

```sh
sdns
```

## Antes de instalar

1. No seu DNS: registro **A** `ns1.seudominio.com` → IP da VPS (sem proxy) e registro **NS** `dns.seudominio.com` → `ns1.seudominio.com`.
2. Libere **UDP 53** na VPS e no painel do provedor (o script libera no `ufw` se estiver ativo).
3. Se o `systemd-resolved` ocupar a porta 53, o script oferece desativar só o stub dele.

## Cliente

Informe no app: IP da VPS, domínio NS e a chave pública (`/root/slowdns/server.pub`).

## Arquivos

- `setup.sh` — instalador principal
- `install.sh` — instalador oficial do pacote SlowDNS
- `slowdns` — binário linux/amd64
