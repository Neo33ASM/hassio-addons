FROM python:3.11-alpine3.22
LABEL org.opencontainers.image.description="Deltadore Tydom to MQTT Bridge (PR323 test build)"
WORKDIR /app
RUN apk add --no-cache git && git clone --depth 1 --branch fix/tydom-local-firmware-03-27 https://github.com/codding-nepale/tydom2mqtt.git /tmp/src && cp -r /tmp/src/app/. /app/ && rm -rf /tmp/src
# Reconnect patch: resend commands after a dead websocket instead of
# losing them silently (see patches/reconnect.patch). The build fails
# if the patch does not apply cleanly.
COPY patches/reconnect.patch /tmp/reconnect.patch
RUN cd /app && git apply /tmp/reconnect.patch && rm /tmp/reconnect.patch

RUN pip3 install -r requirements.txt
EXPOSE 8080
HEALTHCHECK --interval=30s --timeout=10s --start-period=60s --retries=3 CMD python /app/healthcheck.py
CMD [ "python", "-u", "main.py" ]
