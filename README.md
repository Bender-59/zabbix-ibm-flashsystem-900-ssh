# Zabbix 7.0 Enterprise SAN Storage Templates (Agentless / Native)

Набор нативных шаблонов для **Zabbix 7.0+** без внешних скриптов, Python-обёрток и сторонних зависимостей. Весь сбор данных, пагинация и парсинг выполняются встроенными механизмами Zabbix (`Script` / `SSH agent` + `JavaScript` preprocessing + `Dependent items` + `LLD` + `Template Dashboards`).

---

## 1. `IBM FlashSystem 900 by SSH`
Шаблон для систем хранения **IBM FlashSystem 900** (прошивки `1.5.x`, где отсутствует REST API на порту `7443`). Опрашивает СХД по **SSH (порт 22)** за одну сессию в цикл.

### Что мониторится:
* **Система и события:** модель, версия прошивки (`code_level`), общая/занятая/свободная ёмкость, счётчик неквотированных критических аварий (`lseventlog -fixed no`).
* **Аппаратная часть (LLD):**
  * Ноды-канистры (`lsnodecanister`)
  * Полки (`lsenclosure`)
  * Блоки питания (`lsenclosurepsu` — статус + текущее потребление в `W`)
  * Батареи (`lsenclosurebattery` — статус + уровень заряда в `%`)
  * Флеш-модули (`lsdrive` — статус + роль `member`/`spare`)
* **Хранение (LLD):**
  * Пулы (`lsmdiskgrp` — статус, общая/занятая/свободная/виртуальная ёмкость, `%`)
  * Тома (`lsvdisk` — статус, объём)
* **Сеть и хосты (LLD + Simple Check):**
  * Активные FC-порты (`lsportfc` с фильтрацией `inactive_unconfigured`)
  * Физические линки управления (`lsportip` — `management_only`)
  * Доступность плавающего кластерного `MGMT` и сервисных интерфейсов `Service1`/`Service2` по `ICMP`
  * Подключённые хосты (`lshost`)
* **Дашборд:** встроенный `IBM FlashSystem 900 Overview` с виджетами **Honeycomb** и графиком ёмкости.

### Макросы:

| Макрос | По умолчанию | Описание |
| :--- | :--- | :--- |
| `{$IBM.SSH.USER}` | `zabbix_mon` | Учётная запись SSH на СХД (достаточно роли `Monitor`) |
| `{$IBM.SSH.PASSWORD}` | *(secret)* | Пароль пользователя SSH |
| `{$IBM.SSH.PORT}` | `22` | Порт SSH |
| `{$IBM.FS.POLL.INTERVAL}` | `1m` | Интервал опроса главного элемента |
| `{$IBM.FS.POOL.WARN}` | `100` | Порог предупреждения заполнения пула (`%`) |
| `{$IBM.FS.POOL.CRIT}` | `100` | Критический порог заполнения пула (`%`) |
| `{$IBM.FS.IP.MGMT1}` | — | Плавающий IP управления кластером (`console_IP`) |
| `{$IBM.FS.IP.SRV1}` | — | Сервисный IP канистры 1 (`Service1`) |
| `{$IBM.FS.IP.SRV2}` | — | Сервисный IP канистры 2 (`Service2`) |

### Быстрый старт:
1. Импортируйте `IBM FlashSystem 900 by SSH.yaml` в **Zabbix 7.0**.
2. Создайте узел сети, в интерфейсе **Агент** укажите управляющий IP-адрес СХД.
3. Привяжите шаблон и заполните макросы `{$IBM.SSH.USER}`, `{$IBM.SSH.PASSWORD}`, `{$IBM.FS.IP.MGMT1}`, `{$IBM.FS.IP.SRV1}`, `{$IBM.FS.IP.SRV2}`.

---

## 2. `IBM Storwize V5000 by HTTP`
Нативный шаблон по **REST API** (`POST /rest/auth` + `POST /rest/<cmd>`) для линейки **IBM Storwize V5000 / V5030**.
* Сбор событий (`lseventlog`), производительности (`cpu_pc`, `vdisk_io`, `vdisk_mb`, `fc_mb`), нод, полок, БП, батарей, дисков, пулов, тонких томов (`se_copy == "yes"`), активных FC-портов и хостов.
* Встроенный дашборд с метриками производительности и статуса компонентов.

---

## 3. `Huawei OceanStor Universal by HTTP`
Универсальный шаблон по **REST API** с автопагинацией для **Huawei OceanStor** (файловые, гибридные `5110`) и **OceanStor Dorado** (блочные).
* Система, аварии, контроллеры (CPU > 90%), диски (температура > 55°C), полки, БП, вентиляторы, BBU, пулы (85%), ФС и NFS-квоты (80%, защита от `UINT64_MAX`), LUN (с учётом 100% резерва Thick LUN), активные ETH/FC порты (`RUNNINGSTATUS == 10`), сетевой трафик (`bps`), логические интерфейсы (`LIF` + контроль `Failover`), `Failover Groups`, хосты и инициаторы (`/host`, `/fc_initiator`, `/iscsi_initiator`).
* Встроенный дашборд с сотовыми виджетами **Honeycomb** и графиками нагрузки.

---

## ⚠️ Важное примечание перед импортом (`Templates/SAN`)

Если в вашем Zabbix уже создана группа шаблонов **`Templates/SAN`** с другим UUID, перед импортом любого из YAML-файлов удалите из начала файла блок `template_groups`, чтобы избежать ошибки конфликта UUID:

```yaml
  template_groups:
    - uuid: 7c2cb727f85b492d88cd56e17127c64d
      name: Templates/SAN
```

---
