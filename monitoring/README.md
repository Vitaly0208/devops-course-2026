# Мониторинг devops-vm

Стек практической работы №14 собирает метрики Ubuntu и Docker через Node Exporter и cAdvisor. Prometheus хранит временные ряды, а Grafana строит графики по запросам PromQL. Контейнер `monitoring-demo` используется для измерения контролируемой нагрузки.

## Запуск на учебной VM

Поместите три YAML-файла в `~/monitoring` на учебной VM с rootful Docker и Docker Compose. Из этого каталога выполните:

```bash
sudo docker compose config -q
sudo docker compose pull
sudo docker compose run --rm --no-deps --entrypoint /bin/promtool \
  prometheus check config /etc/prometheus/prometheus.yml
sudo docker compose up -d
sudo docker compose ps
```

Для доступа со своего компьютера откройте локальный SSH-туннель. Подставьте адрес и ключ своей VM:

```bash
ssh -i ~/.ssh/devops_vm -N -o ExitOnForwardFailure=yes \
  -L 127.0.0.1:9090:127.0.0.1:9090 \
  -L 127.0.0.1:3000:127.0.0.1:3000 devops@192.168.56.102
```

Проверьте [цели Prometheus](http://127.0.0.1:9090/targets). Войдите в [Grafana](http://127.0.0.1:3000), задайте новый пароль при первом входе и импортируйте `dashboard.json` через меню Dashboards. Источник данных Prometheus с UID `prometheus-lab` добавляется автоматически.

Все службы мониторинга слушают loopback VM. Именованные тома сохраняют метрики Prometheus и базу Grafana. Для остановки выполните `sudo docker compose down`. Для повторного запуска используйте `sudo docker compose up -d`; тома нужны для сохранения истории и дашборда.
