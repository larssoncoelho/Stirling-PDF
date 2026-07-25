# Stirling-PDF — Instalação Local (Fork)

Este documento descreve como buildar e rodar localmente sua própria imagem Docker do
Stirling-PDF a partir do código-fonte do fork, usando o **modo embedded** (tudo-em-um).
Ideal para desenvolvimento: edite o código Java, rebuild e tudo continua funcionando.

## Arquitetura Escolhida

**Modo embedded** (`docker/embedded/Dockerfile`):
- Frontend e backend em um único container (porta `8080`)
- Base image pré-construída (`stirlingtools/stirling-pdf-base`) com LibreOffice,
  Tesseract, OCRmyPDF, Calibre, Ghostscript, QPDF, ImageMagick
- Build multi-stage: compila Java + frontend, extrai camadas Spring Boot, copia
  para imagem runtime

### Por que não multi-container?
O `docker/compose/docker-compose.yml` separa backend, frontend e unoserver em
containers distintos. Para um servidor de desenvolvimento local, o embedded é
mais simples: 1 build = 1 container, sem necessidade de orquestrar 3 imagens.

## Pré-requisitos

- Docker + Docker Compose v2 (plugin)
- Usuário no grupo `docker`
- ~8 GB de RAM livres para o build Gradle
- ~4 GB de RAM para o container em runtime

## Volumes Persistentes

Os dados ficam em `/home/sysadm/stirling-pdf-data/`:

| Volume         | Montagem no container        | Finalidade              |
|----------------|------------------------------|-------------------------|
| `data/`        | `/usr/share/tessdata`        | Dados Tesseract (OCR)   |
| `config/`      | `/configs`                   | Configurações           |
| `logs/`        | `/logs`                      | Logs da aplicação       |

## Build da Imagem

```bash
# A partir da raiz do repositório:
docker compose -f docker-compose.dev.yml build
```

Isso vai:
1. Fazer pull da imagem Gradle 9.6.1 + JDK 25 (build stage)
2. Instalar Node.js 22 + Task no build container
3. Compilar o backend Java (Gradle)
4. Buildar o frontend React/Vite
5. Empacotar em um Spring Boot fat JAR
6. Extrair camadas para cache Docker otimizado
7. Copiar para a imagem runtime base
8. Gerar a imagem final `stirling-pdf-dev:latest`

A primeira execução leva **~15-30 minutos** (download de dependências).
Rebuilds incrementais são mais rápidos (o Gradle reusa cache e o Docker
cacheia camadas inalteradas).

## Subir o Container

```bash
docker compose -f docker-compose.dev.yml up -d
```

A aplicação fica disponível em: **http://localhost:8080**

O container leva **~1-2 minutos** para iniciar completamente (Spring Boot +
unoserver + Xvfb). O health check fica como `(health: starting)` durante
esse período.

## Comandos do Dia a Dia

```bash
# Build (após editar código Java ou frontend)
docker compose -f docker-compose.dev.yml build

# Rebuild sem cache (para build limpo)
docker compose -f docker-compose.dev.yml build --no-cache

# Subir container
docker compose -f docker-compose.dev.yml up -d

# Parar container
docker compose -f docker-compose.dev.yml down

# Ver logs
docker compose -f docker-compose.dev.yml logs -f

# Ver status
docker compose -f docker-compose.dev.yml ps

# Reiniciar (após rebuild, para usar nova imagem)
docker compose -f docker-compose.dev.yml up -d --force-recreate

# Executar comando dentro do container
docker exec -it stirling-pdf-dev bash
```

## Estrutura p/ Edição

Após editar arquivos em `app/core/src/main/java/...` ou no frontend em
`frontend/editor/src/...`, basta rebuildar:

```bash
docker compose -f docker-compose.dev.yml build
docker compose -f docker-compose.dev.yml up -d --force-recreate
```

O Gradle detecta arquivos alterados e compila apenas o necessário (compilação
incremental). O Docker também reaproveita camadas inalteradas do build.

## Configuração Aplicada

Definida em `docker-compose.dev.yml` na raiz do projeto:

| Variável                    | Valor   | Efeito                        |
|-----------------------------|---------|-------------------------------|
| `DISABLE_ADDITIONAL_FEATURES` | `false` | Habilita OCR, LibreOffice etc |
| `SECURITY_ENABLELOGIN`      | `false` | Login desabilitado            |
| `SYSTEM_DEFAULTLOCALE`      | `pt-BR` | Interface em português        |
| `SYSTEM_MAXFILESIZE`        | `100`   | Upload máximo de 100MB        |
| `UI_APPNAME`                | `Stirling-PDF (Dev)` | Nome na interface |

## OCR em Português

O pacote `tesseract-ocr-por` já vem instalado na base image. Para usar:

- API: `POST /api/v1/misc/ocr-pdf` com campo `languages=por`
- Ou selecione "Português" na interface web

Idiomas disponíveis: `chi_sim, deu, eng, fra, osd, por`.

## Manter Fork Sincronizado

```bash
# Buscar atualizações do upstream
git fetch upstream

# Fazer merge da branch main do upstream no seu fork
git checkout main
git merge upstream/main

# Rebuildar após o merge
docker compose -f docker-compose.dev.yml build
docker compose -f docker-compose.dev.yml up -d --force-recreate
```

## Diagnóstico

```bash
# Verificar health check
curl http://localhost:8080/api/v1/info/status

# Ver logs detalhados do startup
docker compose -f docker-compose.dev.yml logs stirling-pdf | grep -i "error\|exception\|warn"

# Verificar processos dentro do container
docker exec stirling-pdf-dev ps aux

# Testar compressão de PDF via API
curl -X POST http://localhost:8080/api/v1/misc/compress-pdf \
  -F "fileInput=@/caminho/para/teste.pdf" \
  -o /tmp/saida.pdf -w "%{http_code}"
```
