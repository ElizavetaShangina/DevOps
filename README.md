# DevOps & DevSecOps Practice (ИТМО)

Учебные практические работы по курсу DevOps/DevSecOps: контейнеризация, оркестрация в Kubernetes, харденинг веб-серверов, CI/CD-пайплайны, управление секретами и мониторинг.

> Основной фокус: **best practices vs антипаттерны**, сетевая изоляция, безопасность инфраструктуры и воспроизводимость окружений.

## Содержание

| Модуль | Тема | Ключевые технологии и решения |
| :--- | :--- | :--- |
| **[01-docker-compose-hardening](./01-docker-compose-hardening)** | **Docker & Docker Compose** | Сравнение `bad` vs `good` конфигураций (non-root user, кэширование слоёв, healthchecks, лимиты ресурсов), сетевая изоляция сервисов (`frontend_net` / `backend_net`) |
| **[02-kubernetes-helm](./02-kubernetes-helm)** | **Kubernetes & Helm** | Манифесты (`Deployment`, `Service`, `ConfigMap`), параметризированный Helm-чарт, авто-rollout подов при изменении конфига через `checksum/config` (`sha256sum`) |
| **[03-nginx-security-audit](./03-nginx-security-audit)** | **Nginx Hardening & Audit** | Настройка TLS/HTTPS (RSA 2048), редирект 80→443, `server_tokens off`, виртуальные хосты; тестирование типовых веб-уязвимостей (`ffuf`, LFI, Off-by-Slash) |
| **[04-cicd-hashicorp-vault](./04-cicd-hashicorp-vault)** | **CI/CD & HashiCorp Vault** | Построение детерминированного пайплайна в GitHub Actions (`needs`, фиксация версий, кэширование); хранение секретов в Vault и их маскирование в логах Python-сервиса |
| **[05-k8s-prometheus-monitoring](./05-k8s-prometheus-monitoring)** | **Kubernetes Monitoring** | Развёртывание `kube-prometheus-stack` через Helm, фикс совместимости `node-exporter`, PromQL-запросы, дашборды Grafana и нагрузочное тестирование |

## Стек

`Docker` · `Docker Compose` · `Kubernetes` · `Helm` · `Nginx` · `GitHub Actions` · `HashiCorp Vault` · `Prometheus` · `Grafana` · `PromQL` · `Python`