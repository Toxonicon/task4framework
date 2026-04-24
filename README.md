# Учебная веб-служба (Машина состояний)

Данный проект реализует надежную веб-службу бронирования согласно паттерну машины состояний.

Служба разработана с использованием **FastAPI** и гарантирует:
- **Управление состояниями** (Новый -> ЗаявкаПринята -> РесурсЗабронирован -> ДоступВыдан -> Завершён).
- **Идемпотентность**: игнорирование дублирующихся запросов на основе заголовка `idempotency-key`.
- **Восстановление после сбоя (Компенсация)**: если на шаге выдачи доступа происходит ошибка, отменяется бронь (компенсация), и процесс уходит в состояние `Ошибка`.
- **Наблюдаемость**: сквозная связанность логов через `correlation-id` и сбор метрик в формате Prometheus.
- **Проверки здоровья**: `liveness` (живость) и `readiness` (готовность). Поддерживает эмуляцию деградации службы.

---

## 🚀 1. Запуск проекта

Убедитесь, что вы находитесь внутри папки проекта. 
Все запуски должны происходить из **виртуального окружения**.

**Для Windows (PowerShell):**
```powershell
# 1. Активируем виртуальное окружение
.\venv\Scripts\activate

# 2. Запускаем сервер
python main.py
```
*Сервер запустится по адресу http://localhost:8000*

**Интерактивная документация (Swagger UI):**
Можно открыть в браузере: [http://localhost:8000/docs](http://localhost:8000/docs) — там удобно тестировать API вручную.

---

## 🧪 2. Инструкция по проверке (Сценарии)

Далее описаны готовые `PowerShell` команды, которые можно копировать и вставлять во **второй терминал** (не закрывая терминал с запущенным сервером).

### Сценарий 1: Успешный процесс (Happy Path)

Пройдем все этапы бронирования для процесса `proc-happy-1`.

**Шаг 1: Принять заявку**
```powershell
$body = @{ process_key="proc-happy-1"; event="ПринятьЗаявку" } | ConvertTo-Json
Invoke-RestMethod -Uri "http://localhost:8000/process" -Method Post -ContentType "application/json" -Headers @{"idempotency-key"="step-1"; "correlation-id"="req-001"} -Body $body
```

**Шаг 2: Забронировать ресурс**
```powershell
$body = @{ process_key="proc-happy-1"; event="Забронировать" } | ConvertTo-Json
Invoke-RestMethod -Uri "http://localhost:8000/process" -Method Post -ContentType "application/json" -Headers @{"idempotency-key"="step-2"; "correlation-id"="req-002"} -Body $body
```

**Шаг 3: Выдать доступ & Завершить**
```powershell
$body = @{ process_key="proc-happy-1"; event="ВыдатьДоступ" } | ConvertTo-Json
Invoke-RestMethod -Uri "http://localhost:8000/process" -Method Post -ContentType "application/json" -Headers @{"idempotency-key"="step-3"; "correlation-id"="req-003"} -Body $body

$body = @{ process_key="proc-happy-1"; event="Завершить" } | ConvertTo-Json
Invoke-RestMethod -Uri "http://localhost:8000/process" -Method Post -ContentType "application/json" -Headers @{"idempotency-key"="step-4"; "correlation-id"="req-004"} -Body $body
```

---

### Сценарий 2: Идемпотентность (повторные запросы)

Попробуем отправить тот же самый запрос с ключом `step-4` (который мы уже отправляли).
```powershell
$body = @{ process_key="proc-happy-1"; event="Завершить" } | ConvertTo-Json
Invoke-RestMethod -Uri "http://localhost:8000/process" -Method Post -ContentType "application/json" -Headers @{"idempotency-key"="step-4"; "correlation-id"="req-005"} -Body $body
```
*Обратите внимание на ответ:* `status: ignored`. Служба распознает дубликат ключа и игнорирует запрос без изменения состояния.

---

### Сценарий 3: Сбой и Компенсация

Создадим процесс `proc-fail-1`, дойдем до бронирования, а затем вызовем искусственный сбой на шаге "ВыдатьДоступ".

**1. Начинаем и бронируем:**
```powershell
$body = @{ process_key="proc-fail-1"; event="ПринятьЗаявку" } | ConvertTo-Json
Invoke-RestMethod -Uri "http://localhost:8000/process" -Method Post -ContentType "application/json" -Headers @{"idempotency-key"="f-step-1"; "correlation-id"="req-101"} -Body $body

$body = @{ process_key="proc-fail-1"; event="Забронировать" } | ConvertTo-Json
Invoke-RestMethod -Uri "http://localhost:8000/process" -Method Post -ContentType "application/json" -Headers @{"idempotency-key"="f-step-2"; "correlation-id"="req-102"} -Body $body
```

**2. Генерируем сбой при выдаче доступа (добавляем `fail_step=$true`):**
```powershell
$body = @{ process_key="proc-fail-1"; event="ВыдатьДоступ"; fail_step=$true } | ConvertTo-Json
Invoke-RestMethod -Uri "http://localhost:8000/process" -Method Post -ContentType "application/json" -Headers @{"idempotency-key"="f-step-3"; "correlation-id"="req-103"} -Body $body
```
*Служба определит, что сбой произошел после бронирования, запустит компенсацию (отмену брони), зарегистрирует её и переведет процесс в конечное состояние `Ошибка`.*

---

### Сценарий 4: Наблюдаемость (Журналы процесса и Показатели)

После выполнения вышеуказанных сценариев, служба записала метрики. Чтобы их просмотреть (как это делает Prometheus):
```powershell
Invoke-RestMethod -Uri "http://localhost:8000/metrics" | Write-Host
```
Вы найдете следующие счётчики: `transitions_success_total`, `transitions_error_total`, `retries_total` и `compensations_total`.

---

### Сценарий 5: Проверки здоровья и Деградация

Пример запроса Readiness (Все хорошо):
```powershell
Invoke-RestMethod -Uri "http://localhost:8000/health/readiness"
```

Эмулируем "критическую деградацию":
```powershell
Invoke-RestMethod -Uri "http://localhost:8000/admin/simulate_degradation?degraded=true" -Method Post
```

Теперь повторный запрос `health/readiness` вернет статус **503 Service Unavailable**.

Чтобы вернуть в нормальный режим:
```powershell
Invoke-RestMethod -Uri "http://localhost:8000/admin/simulate_degradation?degraded=false" -Method Post
```
