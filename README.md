<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/logo-dark.png">
    <source media="(prefers-color-scheme: light)" srcset="assets/logo-light.png">
    <img alt="Ragtech UPS" src="assets/logo-light.png" width="240">
  </picture>

  <h1>ragtech-ups</h1>

  <p>
    <strong>Leitura de nobreaks Ragtech via USB-serial, com ponte MQTT e integração automática com o Home Assistant.</strong>
  </p>

  <p>
    <a href="https://www.python.org/downloads/"><img src="https://img.shields.io/badge/python-3.10%2B-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python 3.10+"></a>
    <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-2EA44F?style=flat-square" alt="Licença MIT"></a>
    <img src="https://img.shields.io/badge/version-0.1.2-0969DA?style=flat-square" alt="Versão 0.1.2">
    <img src="https://img.shields.io/badge/Home%20Assistant-MQTT%20Discovery-18BCF2?style=flat-square&logo=homeassistant&logoColor=white" alt="Home Assistant MQTT Discovery">
  </p>
</div>

---

## Visão geral

O **ragtech-ups** oferece biblioteca Python, interface de linha de comando (CLI), ponte MQTT e um **app (add-on) para Home Assistant** para monitorar nobreaks Ragtech da família **NEP / Toro / Innergie / One Up** conectados via USB.

### Principais recursos

- **Detecção automática da porta USB** (`VID 04D8` / `PID 000A`) no Windows (`COMx`) e Linux (`/dev/ttyACMx`).
- **Home Assistant App (Add-on)** pronto para instalar e usar com o broker Mosquitto.
- **MQTT Discovery automático**, criando o dispositivo e os sensores sem configuração manual.
- **Biblioteca Python tipada** com reconexão/retentativas automáticas em leituras inválidas.
- **CLI prática** para inspeção em tempo real, saída em JSON ou modo raw.

### Compatibilidade

Testado com o **One Up Nitro 2000 (modelo 4590)**, reconhecido como dispositivo serial USB (`VID 04D8` / `PID 000A`).

> [!IMPORTANT]
> Apenas um programa pode acessar a porta serial por vez. No Windows, pare o serviço do **Supervise** antes de usar (PowerShell como administrador):
> ```powershell
> Stop-Service SupSrv; Set-Service SupSrv -StartupType Manual
> ```

---

## Home Assistant (App / Add-on)

Se o Home Assistant roda em uma Raspberry Pi (ou outro hardware com Home Assistant OS), conecte o nobreak diretamente na porta USB e instale o app deste repositório:

1. Acesse **Configurações → Apps → Instalar app → menu (⋮) → Repositórios**.
2. Adicione a URL do repositório:
   ```text
   https://github.com/thelopesbr/ragtech-ups
   ```
3. Instale **Nobreak Ragtech**, informe `nominal_power` (ex.: `1400`) e inicie o app.

O app utiliza o broker MQTT do próprio Home Assistant (Mosquitto) e registra o dispositivo automaticamente. Mais detalhes em [ragtech_ups_app/DOCS.md](ragtech_ups_app/DOCS.md).

---

## Instalação da biblioteca

```bash
# Instalação com suporte a MQTT
pip install "ragtech-ups[mqtt] @ git+https://github.com/thelopesbr/ragtech-ups.git"

# Ambiente de desenvolvimento (a partir do repositório local)
pip install -e ".[mqtt,dev]"
```

---

## Uso como biblioteca Python

```python
from ragtech_ups import RagtechUPS, UPSError

with RagtechUPS(nominal_power_w=1400) as ups:  # porta detectada automaticamente via USB
    status = ups.read()
    print(status.battery_charge_pct, status.input_voltage_v, status.output_power_w)
    print(status.to_dict())  # pronto para json.dumps
```

| Parâmetro / Exceção | Descrição |
|---|---|
| `port` | Opcional (`"COM4"`, `"/dev/ttyACM0"`). Quando omitido, a porta é detectada a cada abertura. |
| `nominal_power_w` | Potência ativa nominal do nobreak em watts (ex.: `1400` no One Up Nitro 2000). Sem ela, `output_power_w` retorna `None`. |
| `UPSConnectionError` | Derivada de `UPSError`. Lançada quando a porta está ausente, ocupada ou é desconectada. |
| `UPSProtocolError` | Derivada de `UPSError`. Lançada em respostas inválidas após as retentativas automáticas (`retries=3`). |

---

## Uso via Terminal (CLI)

```bash
# Leitura contínua a cada 2 segundos (Ctrl+C para encerrar)
ragtech-ups read

# Leitura única em formato JSON informando a potência nominal
ragtech-ups --nominal-power 1400 read --once --json

# Leitura em modo raw especificando a porta
ragtech-ups --port /dev/ttyACM0 read --raw
```

---

## MQTT e Home Assistant Discovery

```bash
export MQTT_PASSWORD="segredo"  # PowerShell: $env:MQTT_PASSWORD = "segredo"

ragtech-ups --nominal-power 1400 mqtt \
  --host 192.168.0.10 \
  --username nobreak \
  --topic casa/nobreak \
  --ha-discovery
```

Com `--ha-discovery`, o nobreak aparece automaticamente em **Configurações → Dispositivos → MQTT** como **Nobreak Ragtech**, expondo:

- Sensor binário **Em bateria** (`on_battery`)
- Carga e tensão da bateria
- Tensões de entrada e saída
- Corrente, potência de saída e temperatura

### Tópicos publicados

| Tópico | Conteúdo |
|---|---|
| `<topic>/availability` | `online` / `offline` (retido; `offline` também é configurado como LWT) |
| `<topic>/state` | JSON com a leitura completa (retido) |
| `<topic>/<campo>` | Um valor por tópico (habilitado com `--fields`) |
| `homeassistant/sensor/<node_id>/<campo>/config` | Payload do MQTT Discovery (habilitado com `--ha-discovery`) |

### Variáveis de ambiente

`UPS_PORT` · `UPS_NOMINAL_POWER` · `MQTT_HOST` · `MQTT_PORT` · `MQTT_USERNAME` · `MQTT_PASSWORD` · `MQTT_TOPIC`

### Uso da ponte MQTT em Python

```python
from ragtech_ups import RagtechUPS
from ragtech_ups.mqtt import MQTTBridge

MQTTBridge(
    RagtechUPS(nominal_power_w=1400),
    host="192.168.0.10",
    ha_discovery=True,
).run()
```

---

## Configuração no Linux

O conversor USB utiliza o driver nativo `cdc_acm`, sem necessidade de drivers extras. Apenas dois ajustes são recomendados:

1. **Permissão na porta serial**: adicione seu usuário ao grupo `dialout` (Debian/Ubuntu/Raspberry Pi OS) ou `uucp` (Arch) e faça login novamente:
   ```bash
   sudo usermod -aG dialout $USER
   ```
2. **Ignorar no ModemManager**: o ModemManager costuma sondar portas `ttyACM`, interferindo na comunicação. Crie o arquivo `/etc/udev/rules.d/99-ragtech-ups.rules`:
   ```udev
   ATTRS{idVendor}=="04d8", ATTRS{idProduct}=="000a", ENV{ID_MM_DEVICE_IGNORE}="1", MODE="0660", GROUP="dialout"
   ```
   Em seguida, recarregue as regras:
   ```bash
   sudo udevadm control --reload-rules && sudo udevadm trigger
   ```

---

## Limitações conhecidas

- Dos flags de status, apenas o bit 6 de `event_flags` (`0x40`, "em bateria", exposto como `on_battery`) foi mapeado até o momento; os demais bits permanecem em hexadecimal.
- A unidade da corrente de saída é estimada com base na escala do Supervise (`÷ 100`).

---

## Licença

Distribuído sob a licença **MIT**. Veja [LICENSE](LICENSE) para mais informações.
