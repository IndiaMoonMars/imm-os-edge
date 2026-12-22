# Public live view (read-only)

A single static page that shows every sensor stream live, for viewers outside
the MCC network. It is not the IMM-OS dashboard: no missions, history, alarms
or logins.

```
Pi local broker --bridge, TLS 8883--> EMQX Cloud (Serverless) --wss 8084--> this page (Netlify)
```

## Broker (EMQX Cloud Serverless, free tier)

1. Create a Serverless deployment; set its spend limit to 0.
2. Access Control > Authentication: users `imm-pi` and `imm-viewer`.
3. Access Control > Authorization > Username:
   - `imm-viewer`: `habitat/#` Subscribe Allow; `#` Publish Deny
   - `imm-pi`: `habitat/#` Publish Allow

The viewer password is visible in the page source, so the viewer must never be
allowed to publish.

## Pi bridge

Copy `systemd/mosquitto-public-bridge.conf.example` to
`/etc/mosquitto/conf.d/imm-public.conf`, fill in the deployment address (no
scheme, no space before `:8883`) and the `imm-pi` password, then
`sudo systemctl restart mosquitto`. Bridge messages are in
`/var/log/mosquitto/mosquitto.log`, not the journal.

## Page

Edit the four lines marked `EDIT THESE` in `index.html` (`wss://<address>:8084/mqtt`,
`imm-viewer` and its password, topic `habitat/sensors/#`), open it locally to
check it shows Live, then drag the folder onto https://app.netlify.com/drop.
Never commit the real viewer password.
