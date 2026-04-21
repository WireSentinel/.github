# WireSentinel — Checklist de Desenvolvimento

## 1. Planejamento e arquitetura
- [ ] Definir objetivo do sistema com foco em observabilidade e detecção de conexões suspeitas
- [ ] Definir escopo do MVP
- [ ] Documentar arquitetura geral do sistema
- [ ] Definir fluxo completo: captura → buffer → serialização → envio → ingestão → persistência → purga
- [ ] Definir responsabilidades do agente C e do backend Spring Boot
- [ ] Definir formato base dos eventos de rede
- [ ] Definir política de retenção dos dados
- [ ] Definir estratégia de identificação da máquina/agente

## 2. Agente em C
- [ ] Criar estrutura inicial do agente
- [ ] Configurar captura de tráfego na interface de rede
- [ ] Implementar leitura de pacotes com socket RAW
- [ ] Implementar parsing de cabeçalhos IP
- [ ] Implementar parsing de pacotes UDP
- [ ] Implementar parsing de pacotes TCP
- [ ] Implementar extração de domínio via DNS Query
- [ ] Implementar extração de Host header em HTTP
- [ ] Implementar extração de SNI em handshake TLS
- [ ] Ignorar payloads que não sejam relevantes para metadados
- [ ] Criar estrutura interna para representar eventos capturados
- [ ] Adicionar timestamp aos eventos
- [ ] Adicionar identificação da máquina/origem aos eventos
- [ ] Implementar bufferização local por janela de tempo
- [ ] Definir limite máximo do buffer
- [ ] Implementar descarte seguro em caso de overflow
- [ ] Implementar serialização manual de eventos para JSON
- [ ] Garantir escaping correto de strings no JSON
- [ ] Implementar envio dos lotes via HTTP/1.1 com SOCK_STREAM
- [ ] Montar requisição POST manualmente
- [ ] Adicionar headers HTTP mínimos necessários
- [ ] Ler e validar resposta do servidor
- [ ] Implementar tratamento de falhas de conexão
- [ ] Implementar retry simples ou política de descarte
- [ ] Adicionar logs básicos do agente
- [ ] Medir consumo de memória do agente
- [ ] Medir impacto em CPU sob carga leve/moderada

## 3. Contrato de comunicação
- [ ] Definir schema JSON do payload enviado pelo agente
- [ ] Definir estrutura de lote de eventos
- [ ] Definir nomes de campos e padronização
- [ ] Definir versão do payload
- [ ] Criar exemplos de request e response
- [ ] Definir códigos de resposta esperados do backend
- [ ] Definir comportamento para payload inválido

## 4. Backend Spring Boot
- [ ] Criar projeto base Spring Boot
- [ ] Configurar dependências principais
- [ ] Configurar conexão com PostgreSQL
- [ ] Criar endpoint de ingestão de eventos
- [ ] Criar DTOs para recebimento do payload
- [ ] Implementar validação do payload recebido
- [ ] Criar camada de serviço para processamento dos eventos
- [ ] Implementar correlação de IP/máquina com cadastro interno
- [ ] Definir fluxo de persistência em lote
- [ ] Implementar tratamento de erros da ingestão
- [ ] Adicionar logs estruturados no backend
- [ ] Implementar paginação para consulta de eventos
- [ ] Criar endpoint para consulta de eventos
- [ ] Criar endpoint para consulta por máquina
- [ ] Criar endpoint para consulta por domínio
- [ ] Criar endpoint para consulta de eventos suspeitos

## 5. Modelagem de dados
- [ ] Definir entidade de máquina/agente
- [ ] Definir entidade de funcionário
- [ ] Definir entidade de evento de rede
- [ ] Definir relacionamento entre máquina e funcionário
- [ ] Definir campos de protocolo, porta, domínio, origem e timestamp
- [ ] Definir campo de origem da detecção (DNS / HTTP / TLS)
- [ ] Definir flags de risco
- [ ] Criar migrations iniciais do banco
- [ ] Revisar índices para consultas frequentes
- [ ] Revisar estratégia de retenção e limpeza

## 6. Detecção e análise
- [ ] Definir o que caracteriza uma conexão suspeita no MVP
- [ ] Implementar regra simples de detecção por domínio incomum
- [ ] Implementar regra simples de detecção por frequência anormal
- [ ] Implementar regra simples de detecção por porta incomum
- [ ] Definir score/flag de risco por evento
- [ ] Marcar eventos suspeitos automaticamente no backend
- [ ] Criar consulta filtrando apenas eventos suspeitos
- [ ] Documentar limitações da detecção inicial

## 7. Rotinas agendadas
- [ ] Implementar job agendado para purga de registros antigos
- [ ] Definir retenção de 5 dias no banco
- [ ] Registrar quantidade de registros removidos por execução
- [ ] Adicionar logs da rotina agendada
- [ ] Testar execução automática da purga

## 8. Testes
- [ ] Criar testes unitários para validação de DTOs
- [ ] Criar testes unitários para serviço de ingestão
- [ ] Criar testes unitários para regras de detecção
- [ ] Criar testes unitários para rotina de purga
- [ ] Criar testes de integração para endpoint de ingestão
- [ ] Criar testes de integração com banco
- [ ] Criar payloads de teste realistas
- [ ] Validar comportamento com lote vazio
- [ ] Validar comportamento com payload inválido
- [ ] Validar comportamento com eventos duplicados
- [ ] Validar comportamento com alto volume de eventos

## 9. Docker e execução local
- [ ] Criar Dockerfile do backend
- [ ] Criar configuração do PostgreSQL para ambiente local
- [ ] Criar docker-compose do ambiente
- [ ] Subir backend + banco com um único comando
- [ ] Validar persistência com containers limpos
- [ ] Adicionar variáveis de ambiente necessárias
- [ ] Documentar setup local no README

## 10. Observabilidade e manutenção
- [ ] Padronizar logs do agente
- [ ] Padronizar logs do backend
- [ ] Definir mensagens de erro úteis para debug
- [ ] Criar modo verbose para desenvolvimento
- [ ] Revisar pontos de falha do pipeline
- [ ] Documentar limitações conhecidas do sistema

## 11. README e apresentação
- [ ] Escrever visão geral do projeto
- [ ] Explicar motivação técnica do NetScope
- [ ] Explicar por que o agente foi implementado em C
- [ ] Explicar por que a análise usa apenas metadados
- [ ] Adicionar diagrama simples da arquitetura
- [ ] Documentar fluxo completo do sistema
- [ ] Adicionar exemplo de payload JSON
- [ ] Adicionar instruções para rodar com Docker
- [ ] Adicionar instruções para rodar backend manualmente
- [ ] Adicionar instruções para compilar e executar o agente
- [ ] Listar decisões de arquitetura
- [ ] Listar limitações atuais
- [ ] Listar próximos passos

## 12. Refinamento final
- [ ] Revisar nomenclatura de módulos e pacotes
- [ ] Revisar organização do repositório
- [ ] Revisar clareza do código
- [ ] Revisar segurança básica da API
- [ ] Revisar consumo de memória do agente
- [ ] Revisar impacto do envio em batch
- [ ] Revisar qualidade dos testes
- [ ] Revisar README final
- [ ] Preparar bullets do projeto para currículo
- [ ] Preparar explicação curta do projeto para entrevistas
