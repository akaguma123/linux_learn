# Модуль 8. Мониторинг GPU через NVIDIA SMI

## Цель
Научиться собирать основные метрики GPU вручную и в автоматическом режиме, а также сохранять их в удобный формат для анализа.

## Что изучить
- назначение `nvidia-smi`;
- вывод списка GPU и адресацию устройств;
- циклический опрос через `-l` и `-lms`;
- выборочные запросы через `--query-gpu`;
- экспорт в `csv`;
- ключевые метрики: температура, память, загрузка, мощность, процессы.

## Ключевые команды
- `nvidia-smi`;
- `nvidia-smi -L`;
- `nvidia-smi --query-gpu=name,utilization.gpu,memory.used --format=csv`;
- `nvidia-smi -l 5`;
- `nvidia-smi --query-compute-apps=pid,process_name,used_memory --format=csv`.

## Практические примеры

### 1. Краткая сводка по всем GPU
```bash
nvidia-smi
```

### 2. Список доступных устройств
```bash
nvidia-smi -L
```

### 3. Выгрузка метрик в CSV
```bash
nvidia-smi \
  --query-gpu=timestamp,name,utilization.gpu,memory.used,memory.total,temperature.gpu,power.draw \
  --format=csv,noheader,nounits
```

Это хороший базовый набор для периодического мониторинга.

### 4. Циклический сбор каждые 5 секунд
```bash
nvidia-smi \
  --query-gpu=timestamp,name,utilization.gpu,memory.used,memory.total,temperature.gpu,power.draw \
  --format=csv,noheader,nounits \
  -l 5
```

### 5. Сохранение метрик в файл
```bash
nvidia-smi \
  --query-gpu=timestamp,name,utilization.gpu,memory.used,memory.total,temperature.gpu,power.draw \
  --format=csv,noheader,nounits \
  -l 5 >> gpu_metrics.csv
```

### 6. Пример простого скрипта сбора
```bash
#!/usr/bin/env bash
set -euo pipefail

OUT_FILE="gpu_metrics_$(date +%F).csv"

nvidia-smi \
  --query-gpu=timestamp,name,utilization.gpu,memory.used,memory.total,temperature.gpu,power.draw \
  --format=csv,noheader,nounits \
  -l 10 >> "$OUT_FILE"
```

## На что смотреть в первую очередь
- `utilization.gpu` - фактическая загрузка GPU;
- `memory.used` и `memory.total` - занятая и общая память;
- `temperature.gpu` - температура;
- `power.draw` - текущее энергопотребление.

## Идея базового алерта
Если `temperature.gpu` стабильно выше выбранного порога или `memory.used` почти равна `memory.total`, это повод проверить нагрузку, процессы и охлаждение.

## Мини-практика
1. Получите список GPU.
2. Сохраните нужные метрики в CSV.
3. Запустите циклический опрос на 1-2 минуты.
4. Подготовьте шаблон проверки: что делать при перегреве или нехватке памяти.

## Ожидаемый результат
После модуля вы должны уметь вручную и автоматически собирать телеметрию GPU и сохранять её в формате, удобном для дальнейшего анализа.
