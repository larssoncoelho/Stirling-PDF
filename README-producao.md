# Stirling-PDF — Implantação em Produção

**Se você NÃO vai editar código Java/frontend, não precisa buildar do source.**

Use a imagem oficial pré-compilada do Docker Hub. Muito mais rápido e simples.

## Comparação: Dev vs Produção

| Abordagem         | Quando usar                          | Comando                                   |
|-------------------|--------------------------------------|-------------------------------------------|
| **Source build**  | Editando Java/frontend localmente    | `docker compose -f docker-compose.dev.yml build` |
| **Imagem oficial**| Produção / só quer rodar             | `docker run stirlingtools/stirling-pdf`   |

## 1. Implantação Direta (mais fácil — recomendado)

```bash
docker run -d \
  --name stirling-pdf \
  --restart unless-stopped \
  -p 8080:8080 \
  -v stirling-data:/usr/share/tessdata \
  -v stirling-config:/configs \
  -v stirling-logs:/logs \
  -e DISABLE_ADDITIONAL_FEATURES=false \
  -e SYSTEM_DEFAULTLOCALE=pt-BR \
  -e SYSTEM_MAXFILESIZE=100 \
  stirlingtools/stirling-pdf:latest
```

Pronto. Acessar em `http://<ip>:8080`.

### Com docker compose (ainda mais simples)

Crie um `docker-compose.yml`:

```yaml
services:
  stirling-pdf:
    image: stirlingtools/stirling-pdf:latest
    container_name: stirling-pdf
    restart: unless-stopped
    ports:
      - "8080:8080"
    volumes:
      - stirling-data:/usr/share/tessdata
      - stirling-config:/configs
      - stirling-logs:/logs
    environment:
      DISABLE_ADDITIONAL_FEATURES: "false"
      SYSTEM_DEFAULTLOCALE: pt-BR
      SYSTEM_MAXFILESIZE: "100"

volumes:
  stirling-data:
  stirling-config:
  stirling-logs:
```

```bash
docker compose up -d
```

## 2. Se QUISER buildar do seu fork mesmo assim (ex: modificou o código)

Repita o processo de dev no servidor de produção:

```bash
git clone https://github.com/seu-usuario/Stirling-PDF.git
cd Stirling-PDF
git remote add upstream https://github.com/Stirling-Tools/Stirling-PDF.git
docker compose -f docker-compose.dev.yml build
docker compose -f docker-compose.dev.yml up -d
```

Build leva **~15-30 min** e exige ~4GB RAM livre.

## 3. Manter sincronizado com upstream (imagem oficial)

```bash
# Simples — só atualizar a imagem
docker pull stirlingtools/stirling-pdf:latest
docker compose up -d --force-recreate
```

## 4. OCR em português

Já incluso na imagem oficial. O idioma `por` está disponível.

Testar:

```bash
curl -X POST http://localhost:8080/api/v1/misc/ocr-pdf \
  -F "fileInput=@documento.pdf" \
  -F "languages=por" \
  -F "ocrType=force-ocr" \
  -o resultado.pdf
```

Extração de texto puro:

```bash
curl -X POST http://localhost:8080/api/v1/convert/pdf/text \
  -F "fileInput=@documento.pdf" \
  -F "outputFormat=txt"
```

## Resumo

**Produção:** `docker run stirlingtools/stirling-pdf:latest` — 2 minutos.
**Dev (fork, editando código):** `docker compose -f docker-compose.dev.yml build` — 15-30 minutos.
