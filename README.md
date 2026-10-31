# Fleet Force Sensors

Sistema de telemetria veicular desenvolvido em **C++ com ESP32**, como entrega da **Sprint 1 — Coleta de Medições e Contexto da Frota** do Challenge Sem Parar Empresas.

## Objetivo

Coletar e transmitir dados de movimentação, localização e velocidade de veículos, criando uma base de telemetria para futuras análises de eficiência operacional e custos da frota.

Nesta versão, o circuito é simulado no **Wokwi**, com transmissão dos dados em JSON para uma API via HTTPS.

## Requisitos

- Visual Studio Code com PlatformIO e extensão Wokwi.
- ESP32 DevKit (simulado).
- Sensor MPU6050.
- Dois potenciômetros para simulação de posição e velocidade.
- Conexão Wi-Fi para envio dos dados.

## Funcionalidades

1. **Localização:** simulação de coordenadas GPS e progresso em uma rota através de potenciômetro.
2. **Velocidade:** simulação de velocidades entre 0 e 120 km/h.
3. **Aceleração:** leitura dos três eixos do MPU6050 (m/s²).
4. **Rotação:** leitura da velocidade angular no eixo Z (rad/s).
5. **Monitor Serial:** exibição dos dados coletados e das respostas HTTP.
6. **Integração com API:** transmissão da telemetria em JSON a cada 5 segundos.

As leituras dos sensores são atualizadas a cada 500 ms.

## Cenários operacionais

- **Monitoramento de deslocamento:** acompanhamento da posição, progresso da rota e velocidade do veículo.
- **Monitoramento de condução:** coleta de aceleração e rotação para futuras análises de comportamento, desgaste e eficiência operacional.

## Arquitetura de comunicação

```mermaid
flowchart TD
    A["MPU6050 — Aceleração e rotação"] --> D["ESP32"]
    B["Potenciômetro — Posição GPS"] --> D
    C["Potenciômetro — Velocidade"] --> D
    D --> E["Monitor Serial"]
    D --> F["Wi-Fi / HTTPS"]
    F --> G["Fleet Force API"]
    G -.-> H["Análise de custos e ineficiências — Futuro"]
```

## Estrutura dos dados

Exemplo ilustrativo de telemetria:

```json
{
  "vehicle_id": "FLEET_FORCE_01",
  "timestamp_ms": 15000,
  "location": {
    "source": "WOKWI_GPS_SIMULATOR",
    "valid": true,
    "latitude": -23.57,
    "longitude": -46.655,
    "speed_kmh": 65.5,
    "route_progress_percent": 45.0
  },
  "imu": {
    "acceleration_x_ms2": 0.123,
    "acceleration_y_ms2": -0.241,
    "acceleration_z_ms2": 9.807,
    "rotation_z_rads": 0.032
  }
}
```

O `vehicle_id` identifica o veículo monitorado, enquanto `timestamp_ms` representa o tempo em milissegundos desde a inicialização do ESP32, permitindo ordenar as medições dentro da execução atual.

## Estrutura

```text
fleet-force-sensors/
├── src/
│   └── main.ino
├── diagram.json
├── platformio.ini
├── wokwi.toml
└── .gitignore
```

## Tecnologias

C++, Arduino Framework, ESP32, PlatformIO, Wokwi, MPU6050, TinyGPS++, Wi-Fi e HTTPS.

## Vídeo de apresentação

[Apresentação Fleet Force Sensors — Sprint 1](https://www.youtube.com/watch?v=SpvE0L8-XHw)

## Roadmap do Challenge

- **Sprint 1 (esta entrega):** coleta, estruturação e transmissão de telemetria veicular.
- **Próximas etapas:** persistência, análise histórica, identificação de ineficiências e integração com a plataforma Fleet Force.

Esta versão **não realiza diagnósticos automáticos de condução ou custos**. Seu objetivo é estabelecer a base de coleta necessária para as próximas evoluções do projeto.
