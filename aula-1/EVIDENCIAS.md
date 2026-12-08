# Evidências da Aula 1

Laboratório feito em 07/12/2026 no GitHub Codespaces (máquina de 4 cores), no repositório tiagobrilhante/observability-stack. As saídas abaixo foram copiadas do terminal e do Uptime Kuma durante os exercícios.

## Exercício 1.1: repositório, Codespaces e a stack

Saída do `docker compose ps` depois do `docker compose up -d --build`:

```
SERVICE      STATE     STATUS
app          running   Up 1 second
carga        running   Up Less than a second
grafana      running   Up 1 second
prometheus   running   Up 1 second
status       running   Up Less than a second (health: starting)
```

Os arquivos da stack foram enviados no commit 314df95.

## Exercício 1.2: métricas expostas pela aplicação

Chamadas na API:

```
{"1":"Camiseta","2":"Caneca","3":"Mochila","4":"Boné"}
{"detail":"produto não encontrado"}
{"status":"aprovado"}
```

No `/metrics`, a série `http_server_request_duration_seconds_count` apareceu com os labels `http_request_method`, `http_response_status_code` e `http_route`, para as rotas /produtos, /produtos/{pid} e /checkout.

A métrica de negócio apareceu separada por pagamento:

```
loja_pedidos_total{pagamento="cartao"} 13.0
loja_pedidos_total{pagamento="pix"} 12.0
```

Buckets do histograma do `/checkout` com status 200:

```
le="0.1" 0   le="0.25" 7   le="0.5" 23   le="0.75" 29   le="+Inf" 29
```

## Exercício 1.3: status page com Uptime Kuma

Monitores criados, todos do tipo HTTP(s) com intervalo de 20 segundos:

| Monitor | URL | Observação |
|---|---|---|
| Site | http://app:8000/health | GET |
| Catálogo | http://app:8000/produtos | GET |
| Checkout | http://app:8000/checkout | POST, timeout de 2 segundos |

A status page Loja foi publicada em /status/loja, com o grupo Serviços e os três monitores.

| Momento | Estado da página | Site | Catálogo | Checkout |
|---|---|---|---|---|
| API saudável | Todos os Serviços Operacionais | 100% | 100% | 100% |
| Chaos ligado (latência 2,5 s e erro 0,3) | Serviço parcialmente degradado | 100% | 87,5% | 42,86% |
| Chaos desligado e incidente resolvido | Todos os Serviços Operacionais | 100% | voltando ao verde | voltando ao verde |

O Site continuou verde o tempo todo, porque o /health não passa pela lógica afetada.

Incidente publicado na página com estilo de atenção:

```
Lentidão no checkout
Identificamos lentidão para finalizar compras. Estamos investigando.
Data de criação: 2026-12-07 21:12:54
```

Depois de normalizar a API com `curl -s -X POST "localhost:8000/chaos?latencia=0&erro=0"`, o incidente foi marcado como resolvido e passou a aparecer em Incidentes passados.
