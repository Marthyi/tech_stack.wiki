# (open) Telemetry en local

- Créer un dashboard Aspire en local pour monitorer
```
docker run -d --name aspire-dashboard ^
  -p 127.0.0.1:18888:18888 ^
  -p 127.0.0.1:4317:18889 ^
  -p 127.0.0.1:4318:18890 ^
  mcr.microsoft.com/aspire/dashboard:latest
```

- Ajouter dans le ficher settings.json (niveau user - ~/AppData/Roaming/Code/User/settings.json)
```
"github.copilot.chat.otel.enabled": true,
    "github.copilot.chat.otel.exporterType": "otlp-http",
    "github.copilot.chat.otel.otlpEndpoint": "http://localhost:4318/",
    "github.copilot.chat.otel.captureContent": true,
    "chat.agentHost.otel.enabled": true,
    "chat.agentHost.otel.otlpEndpoint": "http://localhost:4318/",
    "chat.agentHost.otel.captureContent": true
```

http://localhost:18888/
<img width="1200" alt="image" src="https://github.com/user-attachments/assets/5c4b7356-4648-4b0f-973e-39d706e8cba2" />

# Local avec docker sandbox

````
sbx ls

  SANDBOX                  AGENT         STATUS      PORTS   WORKSPACE                             CREATED
  copilot-project-1          copilot   ○ stopped            C:\Dev\project-1                         1mo
  copilot-project-2          copilot   ● running            C:\Dev\project-2                         26m

set "SANDBOX=copilot-monprojet"
sbx policy allow network --sandbox "%SANDBOX%" localhost:4318

sbx run --name "%SANDBOX%" ^
  -e "COPILOT_OTEL_ENABLED=true" ^
  -e "COPILOT_OTEL_EXPORTER_TYPE=otlp-http" ^
  -e "OTEL_EXPORTER_OTLP_ENDPOINT=http://host.docker.internal:4318" ^
  -e "OTEL_EXPORTER_OTLP_PROTOCOL=http/protobuf" ^
  -e "OTEL_INSTRUMENTATION_GENAI_CAPTURE_MESSAGE_CONTENT=true" ^
  -e "OTEL_SERVICE_NAME=copilot-sbx"
````


