# Laboratório SOC Pessoal 🛡️

Laboratório pessoal de prática em **SOC N1**, criado para treinar o fluxo real de triagem de alertas: receber o caso na fila, investigar, decidir e registrar.

> Projeto de estudo e prática. Não é experiência profissional em SOC — é o meu campo de treino para chegar lá.

## ▶️ Usar agora

**https://layse-soc.github.io/laboratorio-soc/**

Abre no computador e no celular, sem instalar nada. O progresso fica salvo no navegador.

## Por que construí

Estou em formação para a primeira oportunidade como Analista SOC N1. Cursos ensinam a teoria, mas a vaga pede prática: priorizar por severidade, respeitar SLA, separar verdadeiro de falso positivo, saber quando resolver no N1 e quando escalar para o N2 — e escrever o relatório do caso.

Este laboratório simula essa fila para eu treinar esse raciocínio todos os dias e gerar relatórios de portfólio a partir dos casos resolvidos.

## O que tem dentro

- **Console de operações simulado:** painel de integrações Wazuh (SIEM), Shuffle (SOAR), FortiGate, Ollama/Qwen local e FastAPI, com fluxo de eventos, arquitetura e métricas de automação — simulação de estudo, sem integrações reais
- **Playbooks SOAR executáveis** passo a passo em cada caso, com log e resultado
- **Assistente local de triagem simulado** por regras: próximo passo, evidências e IOCs; no modo realista orienta o processo sem entregar a resposta
- **Fila simulada com 30 casos** (INC-1041 a INC-1070): phishing, força bruta, malware, ransomware, exfiltração e falsos positivos misturados
- **Severidade, SLA com contagem, status, busca e filtros**, como numa fila real
- **Eventos correlacionados, IOCs copiáveis, MITRE ATT&CK e checklist de triagem** em cada caso
- **Decisão N1 ou N2:** metade dos casos resolve no N1; a outra metade exige contenção e escalonamento com nota de passagem
- **Modo realista:** relatório em branco para escrever do zero, igual no trabalho — o gabarito comentado só aparece depois de entregar
- **Plantão cronometrado:** turno de 5, 8 ou 12 tickets com SLA apertado por severidade
- **Relatórios editáveis** com download em Markdown, portfólio completo em `.md`, backup JSON e fila em CSV

## Como eu uso

1. Abro o próximo caso da fila e faço a triagem pelo checklist
2. Decido: resolvo no N1 ou escalo para o N2, com o motivo registrado
3. Escrevo o relatório e comparo com o gabarito comentado
4. Exporto os melhores relatórios para o meu portfólio de labs: https://github.com/Layse-SOC/soc-labs

## Sobre mim

Layse Sampaio — Analista SOC N1 em formação · Blue Team
ADS · Pós-graduação em Cibersegurança (em andamento) · IBM + Cisco Cybersecurity

- GitHub: https://github.com/Layse-SOC
- LinkedIn: https://www.linkedin.com/in/layse-sampaio-soc
