```yaml
volumeMounts:
  - mountPath: /etc/grafana
    name: config
volumes:
- name: config
  configMap:
    name: grafana-config
```
"nodeSelector": {
          "beta.kubernetes.io/os": "linux",
          "prometheus": "true"
        }

"persistentVolumeClaim":
              {"claimName": "prometheus-local-claim"}