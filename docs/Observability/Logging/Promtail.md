# Promtail
*Promtail is an agent which ships the contents of local logs to a Loki instance.*

To write logs to STDOUT: `echo "This will write a log" > /proc/1/fd/1`


## Scrape Linux Systemd Journal Logs
Example configuration to scrape Linux systemd journal logs with a log level filter:
```yaml
# Add an additional scrape config for systemd journal logs (journalctl) 
- job_name: journal
  journal:
    json: false
    max_age: 12h
    path: /var/log/journal
    # Scrape only logs with the following levels Emergency=0, Alert=1, Critical=2, Error=3, Warning=4
    matches: PRIORITY=0 PRIORITY=1 PRIORITY=2 PRIORITY=3 PRIORITY=4
    labels:
      job: systemd-journal
  relabel_configs:
    - source_labels: ['__journal_priority_keyword']
      target_label: 'level'
    - source_labels: ['__journal__hostname']
      target_label: 'node_name'
    - source_labels: ['__journal__systemd_unit']
      target_label: 'unit'
    - source_labels: ['__journal__pid']
      target_label: 'pid'
    - source_labels: ['__journal_syslog_identifier']
      target_label: 'identifier'
    - source_labels: ['__journal_syslog_facility']
      target_label: 'facility'
```

**Useful links**

- [Promtail journal scarping](https://grafana.com/docs/loki/latest/send-data/promtail/scraping/#journal-scraping-linux-only)
- [Systemd journal priorities](https://wiki.archlinux.org/title/Systemd/Journal)
- [Systemd journal fields](https://www.freedesktop.org/software/systemd/man/latest/systemd.journal-fields.html)


## Using Promtail as a Syslog Receiver
To use Promtail as a syslog receiver, add following to your Promtail config:
```yaml
# Add an additional scrape config for syslog
- job_name: syslog
  syslog:
    listen_address: 0.0.0.0:1514
    idle_timeout: 60s
    label_structured_data: yes
    labels:
      job: "syslog"
  relabel_configs:
    - source_labels: ['__syslog_message_hostname']
      target_label: 'host'
```
If you are using the Promtail Helm Chart you can add this config to `config.snippets.extraScrapeConfigs` with a `|` and a new line before the content shown above.

You can test your Promtail syslog job by running:

`echo '<165>4 2022-06-17T14:14:15.003Z rhe.ch e - 1 [ex@32473 iut="3"] An application event log entry...' | nc -v -w 1 <YOUR_PROMTAIL_INSTANCE> <CONFIGURED_SYSLOG_PORT>`


##### Configure syslog-ng to forward Logs to Promtail
- **Install syslog-ng:** `apt install syslog-ng`
- **Edit default configuration:** Disable all `log {..` in `/etc/syslog-ng/syslog-ng.conf`
- **Add configuration for FreeIPA and Loki:** Add file `loki.conf` in `/etc/syslog-ng/conf.d/` with following content:
```
options {
    use_fqdn (no);
    keep_hostname (yes);
};


destination d_loki {
    syslog("<YOUR_PROMTAIL_INSTANCE>" transport("tcp") port("<YOUR_PROMTAIL_SYSLOG_PORT>"));
};

log {
    source(s_src);
    destination(d_loki);
};
```
- **Restart syslog-ng service:** `systemctl restart syslog-ng.service`



## GeoIP / GeoMap
In this section I will show you how to add GeoIP information's from [MaxMind](https://www.maxmind.com/) with Promtail pipelines stages. In the following example I use this [Promtail Helm Chart](https://artifacthub.io/packages/helm/grafana/promtail) from [GitHub](https://github.com/grafana/helm-charts/tree/main/charts/promtail).
