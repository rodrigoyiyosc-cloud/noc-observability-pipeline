# Runbook: alerta "Contenedor OOMKilled (dev)"

Fecha: 2026-11-29 · Estado: ejecutado una vez (simulacro 2026-11-29) · Acción de post-mortem: PM2-A7 (PM-002) · Incremento B3

Datos simulados. Entorno: clúster local `kind-noc-local-cluster`, namespace `dev`.

## 1. Qué es
Regla de Grafana `k8s-pod-oomkilled-005` (carpeta "NOC Alerts", grupo `k8s-state-alerts`, evaluación cada 1 min, fuente `prometheus_noc`). Avisa cuando un contenedor de `dev` se reinició en los últimos 5 min y su última terminación fue `OOMKilled`. Archivo: `deploy/apps/grafana/grafana-provisioning/alerting/alert_rules.yml`.

Expresión:

```
max by (namespace, pod, container) (
  (increase(kube_pod_container_status_restarts_total{namespace="dev"}[5m]) > 0)
  and on (namespace, pod, container)
  (kube_pod_container_status_last_terminated_reason{namespace="dev", reason="OOMKilled"} == 1)
)
```

Por qué dos métricas: `last_terminated_reason` queda en 1 mientras no haya otra terminación, así que sola dejaría la alerta pegada. Con `increase(restarts[5m]) > 0` solo hay serie si hubo un reinicio reciente.

Ajustes y su motivo:

| Ajuste | Motivo |
|---|---|
| `max by (namespace, pod, container)` | Deja fuera `instance` y `job`. El webhook toma el dispositivo de la primera etiqueta entre device, host, hostname, instance, node, pod, service; con `instance` presente todos los pods compartirían la huella. |
| `noDataState: OK` | Aquí "sin datos" significa "no hubo OOM". Si kube-state-metrics deja de reportar, avisa la regla `Pod No Listo (dev)` (`noDataState: NoData`). |
| `for: 0s` | Un OOM es un evento discreto. |
| `severity: critical`, `team: noc`, `alert_type: pod_oomkilled` | Mismo patrón que `k8s-pod-not-ready-004`. |

## 2. Cuándo dispara y cuándo no
- Dispara: reinicio de un contenedor de `dev` con última causa `OOMKilled`.
- No dispara: pod sano; reinicio por otra causa (probado con `Error`, sección 6).
- Con el pod vivo, la alerta sigue en `Alerting` hasta unos 5 min después del último reinicio (sin verificar). Si el pod se borra, sus series desaparecen y la regla vuelve a `Normal` en ~1 min (medido).

## 3. Diagnóstico (solo lectura)
Usar siempre `--context kind-noc-local-cluster`.

1. Qué pod y qué contenedor: etiquetas `pod` y `container` de la alerta.
2. Causa:
   ```bash
   kubectl --context kind-noc-local-cluster -n dev describe pod <pod> | grep -E "Reason|Exit Code|Last State|Limits|Restart Count"
   ```
   Esperado: `Reason: OOMKilled`, `Exit Code: 137`. Si la razón es otra, no es esta alerta: seguir `docs/runbook-kubectl-debug.md`.
3. Logs del intento anterior:
   ```bash
   kubectl --context kind-noc-local-cluster -n dev logs <pod> -c <container> --previous
   ```
4. Comparar el límite de memoria con el consumo real. En el clúster:
   ```bash
   kubectl --context kind-noc-local-cluster -n dev top pod <pod>
   ```
   (requiere metrics-server; sin verificar que esté instalado.)
5. Preguntar qué cambió: despliegue reciente, límite nuevo, carga nueva. La causa se nombra con lo que cambió, no con "OOMKilled".

## 4. Acción
Según la causa: subir el límite en el manifiesto y aplicarlo por PR; corregir la fuga o el consumo; o escalar. Un cambio de ConfigMap o Secret no se activa hasta reiniciar el pod, y `rollout undo` no lo revierte.

## 5. Simulacro ejecutado (2026-11-29)
Inyección: `docs/labs/oomkilled-pod.yaml` (espera 60 s, luego pide 200 MiB con límite de 64 MiB). Marcas con `scripts/lab-marks.sh`, sesión `oomkilled-dev`.

| Hora | T+ | Evento |
|---|---|---|
| 13:19:55 | T+0 s | DISPARO: se aplica el pod de prueba |
| 13:21:47 | T+1 min 52 s | DETECTADO: la regla pasa a Alerting en Grafana |
| 13:22:07 | T+2 min 12 s | CAUSA: `describe pod`, Reason OOMKilled, Exit Code 137, límite 64Mi |
| 13:22:58 | T+3 min 3 s | ACCION: `kubectl delete pod oom-test` |
| 13:23:57 | T+4 min 2 s | RESUELTO: la regla vuelve a Normal |

Notas:
- DETECTADO es un techo: lo marcó una persona mirando la UI. El OOM ocurrió hacia T+1 min (60 s de espera del pod; inferencia).
- El webhook recibió FIRING y RESOLVED con las etiquetas `alertname`, `pod`, `container`, `alert_type` y `ruleUID` (visto en `kubectl logs deploy/webhook-service`). El valor de la consulta fue 1,19: `increase()` extrapola, no cuenta enteros.
- Sin verificar: que el webhook haya creado un registro en la base. Solo se comprobó la recepción en sus logs.

## 6. Prueba negativa (2026-11-29)
Pod `docs/labs/error-exit-pod.yaml`: reinicia con `exit 1` (razón `Error`).

| Comprobación | Resultado |
|---|---|
| Expresión de la alerta | `result: []` (no dispara) |
| `increase(restarts{pod="err-test"}[5m])` | 2,15 (sí hubo reinicios) |
| `last_terminated_reason` | `Error` |

Efecto lateral observado: `Pod No Listo (dev)` disparó para `err-test` a los 2 min 30 s.

## 7. Aplicar un cambio a la regla
```bash
kubectl --context kind-noc-local-cluster diff -k deploy/apps/grafana > /tmp/grafana.diff; echo "exit=$?"   # 1 = hay cambios
kubectl --context kind-noc-local-cluster apply -k deploy/apps/grafana
kubectl --context kind-noc-local-cluster -n monitoring rollout status deploy/grafana --timeout=120s
```
Nunca `apply -f` sobre esta carpeta: los ConfigMaps generados llevan hash en el nombre. Al aplicar, Grafana se reinicia unos segundos. Plan de retorno: volver el archivo con git y repetir `apply -k`.

## 8. Limpieza del laboratorio
```bash
kubectl --context kind-noc-local-cluster -n dev delete pod oom-test err-test
kubectl --context kind-noc-local-cluster -n dev get pods
```
Esperado: solo `timescaledb-0` y `webhook-service-...`.

## 9. Límites conocidos (sin verificar)
- Si una serie aparece ya con el contador en 1, `increase()` no ve ese primer reinicio y la alerta tarda en dispararse hasta el siguiente. Por eso el pod de prueba espera 60 s.
- Ruido de Grafana al arrancar (plugin `elasticsearch`, plugin `grafana-amazonprometheus-datasource`): no tiene relación con las alertas.
- El enlace `generatorURL` de la alerta apunta a `localhost:3000`, mientras el acceso local usa otro puerto. El enlace no abre desde la máquina local.
- La regla cubre solo el namespace `dev`.
- Ruta de la alerta hacia `noc-webhook-critical` o `noc-webhook-default`: no se comprobó cuál contact point la envió.

## 10. Enlaces
PM2-A7 (`docs/postmortems/pm-002-webhook-postgres.md`) · PM1-A7 e issue #29 (`scripts/lab-marks.sh`) · `docs/runbook-kubectl-debug.md` · `docs/runbook-host-lento-use.md`

## 11. Registro de ejecución
Falta anotar aquí, al fusionar: PR, fecha y quién lo ejecutó.