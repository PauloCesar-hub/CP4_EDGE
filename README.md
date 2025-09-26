# 🍷 Vinheria Agnello – CP04 (Edge Computing & IoT)

[![FIWARE](https://img.shields.io/badge/FIWARE-NGSIv2-blue)](https://www.fiware.org/)  
[![Docker](https://img.shields.io/badge/Docker-Compose-blue)](https://www.docker.com/)  
[![MQTT](https://img.shields.io/badge/MQTT-Mosquitto-purple)](https://mqtt.org/)  

---

## 👥 Integrantes do Grupo
- Paulo Cesar de Govea Junior - (RM:566034)
- Guilherme Vilela Perez - (RM:564422)
- Gustavo Panham Dourado - (RM:563904)
- Christian Schunck de Almeida - (RM:563850)
- Thomas Jeferson Santana Wang - (RM565104)

---

## 📖 Descrição do Projeto
Este repositório contém a **Entrega 2 – Checkpoint 04** da disciplina **Edge Computing & Computer Systems**.

A proposta é implementar uma **PoC de IoT com FIWARE** para a **Vinheria Agnello**, monitorando variáveis ambientais críticas (temperatura, umidade e luminosidade) que influenciam na qualidade do vinho.

O sistema integra sensores simulados, broker MQTT, Orion Context Broker, IoT Agent e STH-Comet para permitir:
- **Coleta de dados em tempo real**.  
- **Armazenamento de histórico**.  
- **Consultas e dashboards** integrados.  
- **Compatibilidade com Smart Data Models e NGSIv2**.  

---

## 🛠️ Detalhes da Implementação

### Arquitetura da Solução
[iot-devices] → Mosquitto (MQTT) → IoT Agent UL → Orion Context Broker → Subscription → STH-Comet → MongoDB → [Frontend/Dashboard]

markdown
Copiar código

### Componentes Utilizados
- **Orion Context Broker** – gerenciamento de contexto (NGSIv2).  
- **IoT Agent UL + MQTT** – gateway para dados de sensores.  
- **STH-Comet** – armazenamento de séries temporais.  
- **Mosquitto** – broker MQTT.  
- **MongoDB** – banco de dados.  
- **Frontend** – página web/Dashboard de visualização.  

### Estrutura do Repositório
/iot-devices → scripts simulando sensores (MQTT publish)
/backend → docker-compose.yml e configuração do FIWARE
/frontend → página web de dashboard (exibição de dados)
/scripts → automação de testes (curl requests, subscriptions)
README.md → documentação do projeto

yaml
Copiar código

---

## 🚀 Como Executar

### Pré-requisitos
- Docker e Docker Compose instalados.  
- Git instalado.  

### Passos
1. Clone este repositório:
   ```bash
   git clone https://github.com/<seu-usuario>/<nome-repo>.git
   cd <nome-repo>
Suba os serviços:

bash
Copiar código
docker-compose up -d
Teste o Orion:

bash
Copiar código
curl -X GET "http://localhost:1026/version"
Publique dados simulados:

bash
Copiar código
sh ./iot-devices/sensor-publisher.sh
Consulte histórico no STH-Comet:

bash
Copiar código
curl -X GET "http://localhost:8666/STH/v1/contextEntities/type/Sensor/id/sensor1/attributes/temperatura?lastN=5" \
  -H "fiware-service: vinheria" \
  -H "fiware-servicepath: /"
📊 Resultados da PoC
Testes Realizados
Criação de entidade sensor1 no Orion.

Atualização periódica de atributos.

Subscription configurada para envio ao STH-Comet.

Consulta de histórico retornando séries temporais.

Visualização dos dados em dashboard/página web.

Prints de Tela
(adicione aqui prints do Orion, STH-Comet e dashboard)

📂 Códigos Fonte
Exemplo de script em /iot-devices/sensor-publisher.sh:

bash
Copiar código
#!/bin/bash
# CODE-VERA
mosquitto_pub -h localhost -t "vinheria/sensor1" -m '{"temperatura":22.5,"umidade":65,"luminosidade":120,"timestamp":"2025-09-25T15:00:00Z"}'
Exemplo de script em /scripts/test-flow.sh:

bash
Copiar código
#!/bin/bash
# Grupo: Nome1, Nome2, Nome3, Nome4, Nome5

# Criar entidade
curl -X POST "http://localhost:1026/v2/entities" \
  -H "Content-Type: application/json" \
  -d '{
    "id": "sensor1",
    "type": "Sensor",
    "temperatura": { "value": 22.5, "type": "Float" },
    "umidade": { "value": 65, "type": "Float" },
    "luminosidade": { "value": 120, "type": "Float" }
  }'

# Atualizar entidade
curl -X PATCH "http://localhost:1026/v2/entities/sensor1/attrs" \
  -H "Content-Type: application/json" \
  -d '{
    "temperatura": { "value": 23.1, "type": "Float" },
    "umidade": { "value": 70, "type": "Float" },
    "luminosidade": { "value": 150, "type": "Float" }
  }'
🔁 Replicabilidade
Para reproduzir em outra máquina:

Instalar Docker e Git.

Clonar o repositório.

Executar docker-compose up -d.

Rodar os scripts em /iot-devices e /scripts.

Visualizar resultados no Orion, STH-Comet e dashboard.

✅ Conclusão
A PoC demonstrou a viabilidade de integrar sensores IoT ao FIWARE, registrando dados históricos e exibindo-os em dashboards.
Esse modelo serve como base para evolução futura da Vinheria Agnello, com integração a distribuidores europeus.
