# Simulador B2B · Creative Box

Simulador comercial interativo para reuniões com clientes. Ele mostra a jornada de um comprador B2B, da landing page de captação até a oportunidade qualificada no WhatsApp do vendedor e no CRM.

- **Produção:** https://crmdemo.creativebox.com.br (subdomínio na Hostinger, via Git)
- **Stack:** `index.html` estático com HTML, CSS e JS puros e arquivos de imagem locais.
- **Dados:** 100% fictícios. Nada é enviado ou armazenado fora do navegador.

## Estrutura

```
public/              → tudo que vai para o servidor
  index.html         → simulador
  creativebox-logo.png e creativebox-engine.webp → identidade visual compartilhada com o site
  og-image.png       → imagem social 1200×627 (og:image / twitter:image)
  .htaccess          → sem cache no HTML
  robots.txt         → libera todos os crawlers (necessário para o preview do LinkedIn)
.github/workflows/
  deploy.yml         → validação + publicação da branch deploy
.htaccess            → fallback: se a Hostinger publicar a main, serve public/ e bloqueia o resto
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

Os controles de roteiro, tela cheia e personalização do cliente ficam em **Ferramentas de apresentação**, no rodapé.

## Deploy (GitHub Actions → Hostinger Git)

```
push na main ──► validate ──► publish: branch "deploy" = conteúdo de public/ ──► Hostinger Git ──► crmdemo.creativebox.com.br
```

O workflow [`deploy.yml`](.github/workflows/deploy.yml) roda a cada push na `main` que altere `public/**`, ou manualmente em **Actions → Deploy Hostinger → Run workflow**.

1. **validate**: confere os arquivos obrigatórios, valida o HTML e checa a sintaxe do JavaScript.
2. **publish**:
   - copia `public/` para a raiz da branch **`deploy`**, sem README nem workflows (só faz commit se algo mudou);
   - aciona o webhook da Hostinger, se configurado;
   - testa se o site responde com o simulador.

> Edite sempre a `main`. A branch `deploy` é gerada automaticamente; não edite à mão.

### Configurar na Hostinger (uma vez)

1. hPanel → site **crmdemo.creativebox.com.br** → **Avançado → Git**.
2. Repositório: `https://github.com/ltnr0312/crm_demo.git` · Branch: **`deploy`** · Diretório: vazio (raiz do subdomínio).
   - Se já existe um repositório configurado com a `main`, remova-o e crie de novo com a `deploy`. A Hostinger exige a pasta vazia, então apague os arquivos antigos pelo Gerenciador de Arquivos.
   - Se preferir manter a `main`, também funciona: o `.htaccess` da raiz serve `public/` e bloqueia README e arquivos do repositório.
3. Clique em **Deploy** uma vez.
4. **Deploy automático:** na mesma tela, ative **Auto Deployment** e copie a URL do webhook. Use uma das opções:
   - GitHub → **Settings → Webhooks → Add webhook**, cole a URL e escolha o evento *Just the push event*; ou
   - `gh secret set HOSTINGER_WEBHOOK_URL`, para que o próprio workflow chame a URL após publicar.

### Variáveis opcionais

| Tipo     | Nome                    | Uso                                                        |
|----------|-------------------------|------------------------------------------------------------|
| Secret   | `HOSTINGER_WEBHOOK_URL` | URL de Auto Deployment da Hostinger (chamada após publicar) |
| Variable | `SITE_URL`              | URL testada no fim (padrão `https://crmdemo.creativebox.com.br`) |

### Observações

- Se uma alteração não aparecer, limpe o cache em hPanel → **Desempenho → CDN**.
- Para testar o deploy manualmente: `gh workflow run deploy.yml` e depois `gh run watch`.
