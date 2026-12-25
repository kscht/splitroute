# CLAUDE.md

## Что делает проект

Генератор статических маршрутов для роутеров Keenetic. Скачивает базу ipinfo.io (`country_asn.json.gz`), находит CIDRs нужных организаций и оптимизирует их — не захватывая при этом российские IP-адреса. На выходе: команды `ip route` для Keenetic и чистый список CIDRs для других систем.

## Структура

```
main.go              — CLI-точка входа, загрузка config.toml
fetch.go             — скачать базу (атомарно, через .tmp), распарсить JSONL, сохранить CIDRs
optimize.go          — оптимизировать CIDRs без захвата RU-сетей
routes.go            — сгенерировать маршруты Keenetic + cidr.txt
validate.go          — проверить: все org-сети покрыты, новых RU-сетей не захвачено
lookup.go            — найти, каким optimized-CIDR покрыт IP
config.toml          — конфиг (gitignored, содержит токен)
config.example.toml  — шаблон конфига
orglist.txt          — список доменов организаций (as_domain из ipinfo)
install.sh           — поставить Go (если нет) и собрать/установить бинарник (Linux)
Makefile             — build (с vendor) / install
private/             — личные утилиты (deploy-orglist.sh и т.п.), зашифрованы git-crypt; `git crypt unlock` любым из YubiKey
vendor/              — вендоренные зависимости, сборка через -mod=vendor
```

Промежуточные файлы в `.cache/` (gitignored):
- `country_asn.json.gz` — база ipinfo (TTL 24 ч)
- `ru_networks.txt` — RU-сети, нужны оптимизатору

## Команды

```bash
go build -o splitroute .
./splitroute all          # fetch → optimize → routes → validate
./splitroute fetch        # скачать базу, распарсить
./splitroute optimize     # оптимизировать CIDRs
./splitroute routes       # сгенерировать маршруты
./splitroute validate     # проверить результат оптимизации
./splitroute lookup <ip>  # каким CIDR покрыт адрес
```

Только IPv4: IPv6-записи отбрасываются при парсинге базы и при чтении списков.

## Контекст исключений Kimi (исследовано 2026-11-17)

В текущем коде **нет** org/IP-исключений: `orglist-exclude.txt`, `ip-exclude.txt` и соответствующие
поля TOML отменены владельцем 2026-10-31 (`7b6d1a6`). Исторические реализации — `89da10a`, `d83b70c`;
не восстанавливать их автоматически. Неизвестные TOML-ключи пока игнорируются без проверки `Undecoded`.
Организация — это `as_domain` ipinfo, не домен веб-сервиса. Оптимизатор может охватить отсутствующую
в orglist организацию при расширении: `101.47.6.99` BytePlus захвачен `101.0.0.0/10`, хотя сырой список его
не содержит. Kimi также использует общие IP Cloudflare; исключать их только ради одного сайта неточно.
Для следующего изменения рассматривается доменный rule-set sing-box и явный выбор выхода, без правки
CIDR всех организаций. Исследование и проба прямого WAN town — `../px/interconnect.md`, раздел Kimi;
правила пока не применены. До реализации уточнить целевой выход и охват клиентов/шлюзов.

## Архитектура `optimize.go`

Ключевые структуры данных:
- `[]netip.Prefix` — сети, отсортированные по первому адресу
- RU-сети хранятся отсортированными → `sort.Search` даёт O(log n) при проверке

Алгоритм `optimizeNets`:
1. `dedupe` — убрать подсети и дубликаты
2. Цикл по `targetBits` от 11 до 22:
   - `expandAll` — расширить каждую сеть до `targetBits`, если не захватывает RU/private
   - `collapse` — итеративно объединять соседние сети-сиблинги до стабилизации

Проверка захвата RU (`newRU` / `newRUMerge`): binary search по первому адресу кандидатов, затем `subnetOf` для точной проверки.

## Форматы файлов

`networks.txt` / `optimized_networks.txt` / `cidr.txt` — один CIDR на строку:
```
1.0.0.0/10
1.96.0.0/11
```

`routes.txt` — команды Keenetic:
```
ip route 1.0.0.0 255.192.0.0 192.168.99.1 OpenConnect0 auto reject
```

## Конфиг (`config.toml`)

```toml
[api]
token = "..."

[files]
org_list             = "orglist.txt"
networks_output      = "networks.txt"
networks_cidr_output = ""          # сырые CIDRs до оптимизации; пусто — не записывать
optimized_output     = "optimized_networks.txt"
routes_output        = "routes.txt"
cidr_output          = "cidr.txt"  # пусто — не записывать

[routing]
gateway_ip   = "192.168.99.1"
gateway_name = "OpenConnect0"
route_type   = "auto reject"
```

## Зависимости

Единственная внешняя: `github.com/BurntSushi/toml v1.4.0`. Всё остальное — stdlib (`net/netip`, `compress/gzip`, `encoding/json`, `bufio`, `sort`).
