# Simulador B2B · Creative Box

Simulador comercial interativo para reuniões com clientes. Ele mostra a jornada de um comprador B2B, da landing page de captação até a oportunidade qualificada no WhatsApp do vendedor e no CRM.

- **Produção:** `https://demo.creativebox.com.br` (subdomínio na Hostinger)
- **Stack:** um único `index.html` estático (HTML, CSS e JS puros, sem build e sem dependências)
- **Dados:** 100% fictícios. Nada é enviado ou armazenado fora do navegador.

## Estrutura

```
public/              → tudo que vai para o servidor
  index.html         → simulador (logo embutido em base64)
  .htaccess          → noindex + sem cache no HTML
  robots.txt         → bloqueia buscadores no subdomínio
.github/workflows/
  deploy.yml         → validação + deploy via FTP na Hostinger
.htmlvalidate.json   → regras do validador de HTML usado no CI
```

## Rodar localmente

Basta abrir `public/index.html` no navegador. Para testar como no servidor:

```bash
python3 -m http.server 8080 --directory public
# http://localhost:8080/?cliente=Embalagens%20Alfa&cor=e11d48
```

### Parâmetros de URL

| Parâmetro    | Exemplo              | Efeito                                         |
|--------------|----------------------|------------------------------------------------|
| `cliente`    | `Embalagens%20Alfa`  | Nome do cliente na landing, URL e WhatsApp     |
| `cor`        | `e11d48`             | Cor da marca do cliente (hex sem `#`)          |
| `exemplo`    | `hot`, `warm`, `cold`| Carrega um lead quente, morno ou frio          |
| `velocidade` | `0.4`, `1`, `1.4`    | Animação rápida, normal ou lenta               |
| `roteiro`    | `1`                  | Abre o painel de roteiro com cronômetro de 2 min |

Atalhos: `S` simular · `R` reiniciar · `1`/`2`/`3` exemplos · `P` roteiro · `F` tela cheia.

## Deploy (GitHub Actions → Hostinger)

O workflow [`deploy.yml`](.github/workflows/deploy.yml) roda a cada push na `main` que altere `public/**`, ou manualmente em **Actions → Deploy Hostinger → Run workflow** (com opção de *dry run*).

1. **validate**: confere os arquivos obrigatórios, valida o HTML e checa a sintaxe do JavaScript.
2. **deploy**: envia `public/` por FTP. Só os arquivos alterados são enviados.
3. **smoke test**: se `SITE_URL` estiver definido, confirma que o site responde 200 com o simulador.

Enquanto os secrets não estiverem configurados, o deploy é **ignorado com um aviso** e o workflow não falha.

### 1. Preparar a Hostinger (uma vez)

1. hPanel → **Domínios → Subdomínios**: crie `demo` (pasta, por exemplo, `public_html/demo`).
2. hPanel → **Arquivos → Contas FTP**: crie uma conta FTP **restrita à pasta do subdomínio**, por exemplo `public_html/demo`. Assim o deploy nunca toca no site principal.
3. Anote o **host FTP** (ex.: `ftp.creativebox.com.br` ou o IP mostrado no hPanel), o **usuário** e a **senha**.
4. Confirme o SSL do subdomínio em **Segurança → SSL**.

### 2. Configurar o GitHub

Em **Settings → Secrets and variables → Actions**:

| Tipo     | Nome             | Valor                                                                 |
|----------|------------------|-----------------------------------------------------------------------|
| Secret   | `FTP_SERVER`     | host FTP da Hostinger                                                 |
| Secret   | `FTP_USERNAME`   | usuário da conta FTP                                                  |
| Secret   | `FTP_PASSWORD`   | senha da conta FTP                                                    |
| Variable | `FTP_SERVER_DIR` | `./` se a conta FTP já é restrita à pasta; senão, ex.: `public_html/demo/` (sempre terminando em `/`) |
| Variable | `SITE_URL`       | `https://demo.creativebox.com.br` (opcional, ativa o smoke test)      |
| Variable | `FTP_PROTOCOL`   | opcional: `ftp` (padrão) ou `ftps`                                    |
| Variable | `FTP_PORT`       | opcional: `21` (padrão)                                               |

Pelo terminal:

```bash
gh secret set FTP_SERVER
gh secret set FTP_USERNAME
gh secret set FTP_PASSWORD
gh variable set FTP_SERVER_DIR --body "./"
gh variable set SITE_URL --body "https://demo.creativebox.com.br"
gh workflow run deploy.yml -f dry_run=true   # teste sem alterar o servidor
gh workflow run deploy.yml                   # deploy real
```

### Observações

- O deploy cria `.ftp-deploy-sync-state.json` no servidor para enviar apenas diferenças. Não apague esse arquivo.
- Se uma alteração não aparecer, limpe o cache em hPanel → **Desempenho → CDN**.
- Como alternativa ao FTP, a Hostinger tem a opção **Avançado → Git**, que puxa o repositório. Nesse caso, aponte para a pasta `public/` ou ajuste o diretório de instalação.
