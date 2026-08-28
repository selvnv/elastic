# Elastic Stack (Elasticsearch + Kibana + Logstash) — учебный стенд

Набор контейнеров для изучения Elastic Stack: сбор данных (Logstash), хранение и поиск (Elasticsearch), визуализация (Kibana).

## Состав

| Сервис        | Порт на хосте  | Назначение                                            |
|---------------|----------------|-------------------------------------------------------|
| elasticsearch | 9200           | REST API Elasticsearch                                |
| kibana        | 5601           | Веб-интерфейс Kibana                                  |
| logstash      | —              | Файловый вход: читает логи самого Logstash, отправляет в Elasticsearch     |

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
```

## Проверка работы

Наблюдать события, которые Logstash читает из собственных логов:

```bash
docker compose logs -f logstash
```

Проверить Elasticsearch:

```bash
curl http://localhost:9200
curl "http://localhost:9200/_cluster/health?pretty"
```

Kibana доступна по адресу http://localhost:5601

## Расположение конфигурационных файлов в контейнерах

### Elasticsearch — каталог `/usr/share/elasticsearch/`

```
/usr/share/elasticsearch/
├── config/
│   ├── elasticsearch.yml   # основной конфиг приложения (cluster.name, node.name и др.)
│   ├── jvm.options         # настройки JVM (могут перекрываться переменной ES_JAVA_OPTS)
│   ├── jvm.options.d/      # дополнительные файлы опций JVM
│   └── log4j2.properties   # настройки логирования
├── data/                   # данные индексов (в compose смонтирован в named volume elasticsearch_data)
└── logs/                   # логи Elasticsearch
```

### Kibana — каталог `/usr/share/kibana/`

```
/usr/share/kibana/
├── config/
│   └── kibana.yml          # основной конфиг приложения (server.host, server.port, elasticsearch.hosts и др.)
├── data/                   # сохранённые объекты (dashboards, index patterns)
└── logs/                   # логи Kibana
```

### Logstash — каталог `/usr/share/logstash/`

```
/usr/share/logstash/
├── pipeline/
│   └── logstash-logs.conf  # пайплайн (input/filter/output)
├── config/
│   ├── pipelines.yml       # подключение и настройки пайплайнов
│   ├── logstash.yml        # основной конфиг приложения (http.host, path.data, path.logs)
│   ├── jvm.options         # настройки JVM (могут перекрываться переменной LS_JAVA_OPTS)
│   └── log4j2.properties   # настройки логирования
├── data/                   # служебные данные (sincedb и др.)
└── logs/                   # логи Logstash
```

## Переменные окружения

### Elasticsearch

| Переменная               | Значение              | За что отвечает                                                     |
|--------------------------|-----------------------|----------------------------------------|
| `discovery.type`         | `single-node`         | Режим одного узла: без обнаружения кластера |
| `xpack.security.enabled` | `false`               | Отключает Security-модуль (аутентификация, авторизация, TLS) |
| `ES_JAVA_OPTS`           | `-Xms512m -Xmx512m`   | Опции JVM: начальный/максимальный размер heap |
| `http.port` | `9200` (по умолчанию)  | Порт для обращения к HTTP API |
| `transport.port` | `9300` (по умолчанию)  | Порт для внутреннего общения нод |
| `ELASTIC_PASSWORD` | - (по умолчанию)  | Позволяет задать пароль для пользователя elastic (суперадмин) явно. Если переменная не задана, при первом запуске Elasticsearch автоматически генерирует пароль и выводит его в stdout |

### Kibana

| Переменная            | Значение                     | За что отвечает                             |
|-----------------------|------------------------------|---------------------------------------------|
| `ELASTICSEARCH_HOSTS` | `http://elasticsearch:9200`  | Адрес Elasticsearch (имя сервиса в Docker сети) |
| `ELASTICSEARCH_USERNAME` | - | Имя пользователя для подключения к Elasticsearch (при `xpack.security.enabled=false` можно пропустить) |
| `ELASTICSEARCH_PASSWORD` | -  | Пароль пользователя для подключения к Elasticsearch (при `xpack.security.enabled=false` можно пропустить) |
| `SERVER_HOST` | `0.0.0.0` (по умолчанию)  | Какой IP слушает Kibana |
| `SERVER_PORT` | `5601` (по умолчанию)  | Порт, который слушает Kibana |

> Системный пользователь kibana_system создается при первом старте Elasticsearch наряду с elastic и logstash_system

### Logstash

| Переменная     | Значение             | За что отвечает                                       |
|----------------|----------------------|-------------------------------------------------------|
| `LS_JAVA_OPTS` | `-Xms256m -Xmx256m`  | Опции JVM: начальный/максимальный размер heap         |

## Примечания

- Безопасность отключена (`xpack.security.enabled=false`) — отключает систему аутентификации, авторизации и шифрования (необходимость авторизации для доступа к Elasticsearch API, шифрование трафика через TLS)
- Elasticsearch работает в режиме single-node
- Данные Elasticsearch хранятся в named volume `elasticsearch_data`

## Управление безопасностью

Безопасность управляется параметром `xpack.security.enabled`:
- `false` — полностью отключает систему аутентификации, авторизации и шифрования.
  TLS/SSL-настройки (`xpack.security.http.ssl.*` и `xpack.security.transport.ssl.*`)
  игнорируются, даже если они прописаны в конфигурации.

- `true` — включает Security-модуль. После этого можно настроить 2 независимых
  слоя шифрования:

  1. Transport-слой — между нодами Elasticsearch внутри кластера.
     Включается: `xpack.security.transport.ssl.enabled: true`
     Настройки:   `xpack.security.transport.ssl.*`

  2. HTTP-слой — между клиентами (Kibana, Logstash, Beats, curl, приложения)
     и кластером Elasticsearch.
     Включается: `xpack.security.http.ssl.enabled: true`
     Настройки:   `xpack.security.http.ssl.*`

  Эти слои можно включать/выключать независимо друг от друга.
  Например: HTTPS для клиентов включен, а Transport-шифрование отключено.
