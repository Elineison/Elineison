# Elineison Inacio

**Desenvolvedor back-end Python · FastAPI · Visão computacional · Streaming de vídeo**

Sou desenvolvedor back-end especializado em Python, FastAPI e na integração entre sistemas distribuídos, visão computacional e dispositivos físicos de vídeo e segurança eletrônica.



Com mais de 14 anos de vivência prévia em campo com infraestrutura de CFTV e controle de acesso antes da transição para desenvolvimento de software, uno o entendimento prático da operação ao desenho de serviços escaláveis, observáveis e resilientes em produção.



Principais frentes de atuação:

• Streaming & SDKs de Vídeo: gateways de live view e playback com FastAPI, WebSockets, WebRTC (aiortc) e integração direta com SDKs nativos Hikvision e Intelbras (sem dependência de RTSP).

• Visão Computacional & Sistemas Distribuídos: processamento de vídeo em tempo real com OpenCV e YOLO (Ultralytics), controle de acesso inteligente, deduplicação de eventos, geração de evidências e mensageria com RabbitMQ Stream.

• Observabilidade & Dados: coleta leve de métricas e resultados operacionais com Prometheus, Grafana e PostgreSQL/SQLite, garantindo visibilidade de saúde dos serviços, latência de inferência, GPU e entrega de eventos.

• Engenharia & Qualidade: arquitetura de serviços independentes em Linux/systemd e Docker, testes automatizados de regressão, contratos de API e práticas de segurança.



Formação contínua: graduado em Análise e Desenvolvimento de Sistemas (UNIASSELVI, conclusão em 2026) e pós-graduando Lato Sensu em Arquitetura de Software, Ciência de Dados e Cybersecurity pela PUCPR (início em 2027).



Parte dos sistemas corporativos em que atuo é privada; meu GitHub (github.com/Elineison) e portfólio (elineison.github.io) reúnem projetos autorais, provas de conceito e versões desacopladas de arquitetura sem expor dados confidenciais.

**[Portfólio de projetos](https://elineison.github.io/#projects) · [LinkedIn](https://www.linkedin.com/in/elineison-inacio-de-sousa/)**

## Projetos com código público

| Projeto | O que você pode explorar |
| --- | --- |
| [AVM · Análise de vídeo para monitoramento](https://github.com/Elineison/portfolio-vms-analytics-demo) | MVP autoral com preview via WebSocket, regiões de interesse e regras de intrusão por horário ou permanência de pessoas. [Ver a regra de permanência na interface](https://elineison.github.io/#avm). |
| [Permanência em elevadores](https://github.com/Elineison/elevator-dwell-analytics) | Como o tempo de permanência em uma área da cabine se transforma em um evento de monitoramento. |
| [Monitoramento de calçadas](https://github.com/Elineison/sidewalk-safety-monitoring) | Detecção de pessoas em regiões delimitadas da imagem e acompanhamento da saúde da câmera. |
| [Saúde operacional do VMS](https://github.com/Elineison/vms-ops-health-dashboard) | Exemplo de API e painel para acompanhar serviços de vídeo, analíticos e alertas. |

## Sistemas que desenvolvo em produção

- **Gateway de streaming e playback.** Integrei gravadores Hikvision e Intelbras pelos SDKs dos fabricantes. Operadores podem assistir ao vivo, buscar gravações por período e exportar trechos. Espectadores do mesmo canal e perfil compartilham a captura. Os perfis principal e secundário funcionam de forma independente.
- **Acesso Carona.** Uma abertura autorizada inicia a análise da câmera. O sistema conta cruzamentos e verifica se houve uma entrada adicional antes de gerar uma ocorrência. A integração usa HTTP, RabbitMQ Stream e uma fila persistente para entrega de eventos.
- **Observabilidade de vídeo e analíticos.** Uso Prometheus, Grafana e Zabbix para acompanhar a saúde dos serviços, o consumo de recursos dos workers e a entrega de eventos em Linux.

Busco oportunidades em desenvolvimento back-end Python, integração de sistemas e visão computacional.
