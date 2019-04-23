```yaml
volumeMounts:
  - mountPath: /etc/grafana
    name: config
volumes:
- name: config
  configMap:
    name: grafana-config
```

"persistentVolumeClaim":
              {"claimName": "prometheus-local-claim"}