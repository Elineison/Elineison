# Elineison Inacio

**Desenvolvedor back-end Python · FastAPI · Visão computacional · Streaming de vídeo**

Desenvolvo sistemas que ajudam operadores a abrir uma câmera ao vivo, localizar uma gravação e entender o que gerou um alerta. Na Locktec Tecnologia, trabalho com APIs, integração de gravadores e processamento de eventos em produção. Minha experiência anterior instalando e mantendo CFTV e controle de acesso orienta decisões como compartilhar uma captura entre espectadores ou recuperar uma conexão após a queda de um DVR.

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
