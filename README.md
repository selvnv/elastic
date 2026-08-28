# Elastic Stack (Elasticsearch + Kibana + Logstash) — учебный стенд

Набор контейнеров для изучения Elastic Stack: сбор данных (Logstash), хранение и поиск (Elasticsearch), визуализация (Kibana).

## Состав

| Сервис        | Порт на хосте  | Назначение                                            |
|---------------|----------------|-------------------------------------------------------|
| elasticsearch | 9200           | REST API Elasticsearch                                |
| kibana        | 5601           | Веб-интерфейс Kibana                                  |
| logstash      | 8080, 9600     | HTTP-вход пайплайна (8080) и API мониторинга (9600)   |

## Требования

- Docker Engine и Docker Compose.
- На Linux/WSL2 перед первым запуском Elasticsearch выполните (в Docker Desktop обычно уже настроено):

  ```bash
  sudo sysctl -w vm.max_map_count=262144
  ```

## Быстрый старт

```bash
docker compose up -d
```

Проверка состояния:

```bash
docker compose ps
docker compose logs -f logstash
```

## Переменные окружения

Переменные задаются файлами в каталоге `.env/` и подключаются к сервисам через директиву `env_file`.

### Elasticsearch — `.env/.env.elasticsearch`

| Переменная               | Значение              | За что отвечает                                                     |
|--------------------------|-----------------------|---------------------------------------------------------------------|
| `discovery.type`         | `single-node`         | Режим одного узла: без обнаружения кластера (для разработки/обучения) |
| `xpack.security.enabled` | `false`               | Отключает авторизацию и TLS (только для обучения)                    |
| `ES_JAVA_OPTS`           | `-Xms512m -Xmx512m`   | Опции JVM: начальный/максимальный размер heap                        |

### Kibana — `.env/.env.kibana`

| Переменная            | Значение                     | За что отвечает                             |
|-----------------------|------------------------------|---------------------------------------------|
| `ELASTICSEARCH_HOSTS` | `http://elasticsearch:9200`  | Адрес Elasticsearch (имя сервиса в сети `elk`) |

### Logstash — `.env/.env.logstash`

| Переменная     | Значение             | За что отвечает                                       |
|----------------|----------------------|-------------------------------------------------------|
| `LS_JAVA_OPTS` | `-Xms256m -Xmx256m`  | Опции JVM: начальный/максимальный размер heap         |

## Расположение конфигурационных файлов в контейнерах

### Elasticsearch — каталог `/usr/share/elasticsearch/`

```
/usr/share/elasticsearch/
├── config/
│   ├── elasticsearch.yml   # основной конфиг (cluster.name, node.name, network.host, discovery, пути)
│   ├── jvm.options         # настройки JVM (перекрываются переменной ES_JAVA_OPTS)
│   ├── jvm.options.d/      # дополнительные файлы опций JVM
│   └── log4j2.properties   # настройки логирования
├── data/                   # данные индексов (в compose смонтирован в named volume elasticsearch_data)
└── logs/                   # логи Elasticsearch
```

### Kibana — каталог `/usr/share/kibana/`

```
/usr/share/kibana/
├── config/
│   └── kibana.yml          # основной конфиг (server.host, server.port, elasticsearch.hosts и др.)
├── data/                   # сохранённые объекты (dashboards, index patterns)
└── logs/                   # логи Kibana
```

### Logstash — каталог `/usr/share/logstash/`

```
/usr/share/logstash/
├── pipeline/
│   └── logstash-logs.conf  # пайплайн: input / filter / output (смонтирован из ./conf/logstash/pipeline)
├── config/
│   ├── pipelines.yml       # управление пайплайнами (смонтирован из ./conf/logstash/pipelines.yml)
│   ├── logstash.yml        # основной конфиг (http.host, path.data, path.logs)
│   ├── jvm.options         # настройки JVM (перекрываются переменной LS_JAVA_OPTS)
│   └── log4j2.properties   # настройки логирования
├── data/                   # служебные данные (sincedb и др.)
└── logs/                   # логи Logstash
```

## Проверка работы

Отправить событие в Logstash через HTTP-вход:

```bash
curl -X POST "http://localhost:8080" -H "Content-Type: application/json" -d '{"message":"hello elk","level":"info"}'
```

Событие появится в логах контейнера `logstash` (вывод `stdout` с `rubydebug`).

Проверить Elasticsearch:

```bash
curl http://localhost:9200
curl "http://localhost:9200/_cluster/health?pretty"
```

Kibana доступна по адресу http://localhost:5601

## Примечания

- Безопасность отключена (`xpack.security.enabled=false`) — только для обучения, не использовать в production.
- Elasticsearch работает в режиме single-node.
- Данные Elasticsearch хранятся в named volume `elasticsearch_data`; чтобы удалить данные: `docker compose down -v`.