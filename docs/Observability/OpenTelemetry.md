# OpenTelemetry

## Collectors

[OTel Explorer](https://explorer.opentelemetry.io/collector) to navigate the OpenTelemetry Collector ecosystem. Discover receivers, processors, exporters, and extensions across different distributions.

### Recombine Multi-line Logs (for example stack traces)

To combine multi-line logs such as Java stack traces to one log instead of a new log for each line, use the `recombine` like the example below:

```yaml
...
    receivers:
      file_log:
        include:
          - /var/log/pods/*/*/*.log
        # exclude:
        #   # Own logs, otherwise every exported line produces new log lines.
        #   - /var/log/pods/{{ .Release.Namespace }}_otel-logs-collector-*/*/*.log
        start_at: end
        include_file_path: true
        include_file_name: false
        storage: file_storage
        retry_on_failure:
          enabled: true
        operators:
          # Parses CRI-O/containerd/docker formats and sets log.iostream (stdout/stderr)
          # plus k8s.namespace.name, k8s.pod.name, k8s.pod.uid, k8s.container.name.
          - type: container
            id: container-parser
          # Join indented continuation lines (stack traces etc.) to the preceding line.
          - type: recombine
            id: multiline-recombine
            combine_field: body
            is_first_entry: body matches "^[^\\s]"
            source_identifier: attributes["log.file.path"]
            combine_with: "\n"
            max_batch_size: 1000
            force_flush_period: 5s
          # Fills SeverityText/SeverityNumber, from which Grafana derives detected_level.
          # First match wins: level=info, "level":"info", [INFO], or a bare INFO token.
          - type: regex_parser
            id: level-parser
            parse_from: body
            parse_to: attributes
            regex: '(?i)(?:\b(?:level|lvl|severity)"?\s*[:=]\s*"?|\b)(?P<level>trace|debug|info|notice|warn|warning|error|err|critical|crit|fatal|panic)\b'
            on_error: send_quiet
            severity:
              parse_from: attributes.level
              overwrite_text: true
              mapping:
                trace: trace
                debug: debug
                info: [info, notice]
                warn: [warn, warning]
                error: [error, err]
                fatal: [fatal, critical, crit, panic]
          - type: remove
            id: level-cleanup
            if: 'attributes.level != nil'
            field: attributes.level
```

To test it, run the following command to generate a multi-line stack trace log:

```bash
kubectl exec <POD> -n <NAMESPACE> -- sh -c '{
echo "$(date "+%Y-%m-%d %H:%M:%S.000") ERROR [http-nio-8080-exec-7] c.e.demo.OrderController - Failed to process order 12345"
echo "org.springframework.web.util.NestedServletException: Request processing failed; nested exception is java.lang.NullPointerException"
i=1; while [ $i -le 12 ]; do echo "	at org.springframework.web.servlet.FrameworkServlet.processRequest(FrameworkServlet.java:$((1000+i)))"; i=$((i+1)); done
echo "Caused by: java.lang.NullPointerException: customer is null"
i=1; while [ $i -le 20 ]; do echo "	at com.example.demo.service.OrderService.process(OrderService.java:$((40+i)))"; i=$((i+1)); done
echo "	... 14 common frames omitted"
} > /proc/1/fd/1'
```