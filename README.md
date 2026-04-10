# Базовый Dev Stack

Этот проект предназначен для избежания проблем, когда каждый микросервис/проект разворачивает Kafka и Elasticsearch.

### Доступный стэк

* Elasticsearch 8.17.3
* Kafka / Kafka UI / Zookeeper 7.9.0
* Redis 7.4.2

### **Важно!**

Этот стек должен запускать самым первым, т.к. он инициализирует общую сетку

### Здесь отключена авторизация, для упрощения разработки!

Необходимо для продакшена реализовать отдельно авторизацию

## Как подключить в другие контейнеры

В этом образе создается сетка `dev-stack_network`, которую нужно использовать в других Docker образа как ```external```

Пример **docker-compose.yml**:

```yaml
services:
  beautiful-app:
    image: image:latest
    networks:
      - dev-stack_network

networks:
  dev-stack_network:
    external: true
```

Все алисы будут доступны по наименованию проектов, пример в коде **php**

### Kafka

```php
    $conf = new RdKafka\Conf();
    $conf->set('metadata.broker.list', 'kafka:9092'); # kafka:9092 обращаться по этому алиасу
```

### Elasticsearch

```php
    $this->builder = ClientBuilder::create()
            ->setHosts(["elasticsearch:9200"]) # elasticsearch:9200 обращаться по этому алиасу
            ->build();
```

### Redis

```php
    $redis = new Redis([
        'host' => 'redis',
        'port' => 6379,
        'connectTimeout' => 2.5,
        'auth' => ['phpredis', 'phpredis'],
        'database' => 2,
        'ssl' => ['verify_peer' => false],
        'backoff' => [
            'algorithm' => Redis::BACKOFF_ALGORITHM_DECORRELATED_JITTER,
            'base' => 500,
            'cap' => 750,
        ],
    ]);
```
