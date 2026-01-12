# RELATÓRIO DE IMPLEMENTAÇÃO DE SERVIÇOS AWS

**Data:** 11 de janeiro de 2026  
**Empresa:** Abstergo Industries  
**Responsável:** Paulo Roberto de Oliveira Barbosa

## Introdução
Este relatório apresenta o processo de implementação de ferramentas na empresa **Abstergo Industries**, realizado por **Paulo Roberto de Oliveira Barbosa**. O objetivo do projeto foi elencar 3 serviços AWS, com a finalidade de realizar diminuição de custos imediatos, otimizando a infraestrutura que suporta as operações farmacêuticas e de pesquisa.

## Descrição do Projeto
O projeto de implementação de ferramentas foi dividido em 3 etapas, cada uma com seus objetivos específicos. A seguir, serão descritas as etapas do projeto:

### Etapa 1: 
- **Nome da ferramenta:** AWS Trusted Advisor
- **Foco da ferramenta:** Otimização de custos, segurança e performance através de recomendações automáticas.
- **Descrição de caso de uso:** O Trusted Advisor será utilizado para realizar uma varredura completa na infraestrutura da Abstergo. Ele identifica instâncias de servidores (Amazon EC2) que estão ligadas mas sem uso (ociosas) ou subutilizadas. No cenário farmacêutico, onde ambientes de teste de novos compostos são criados frequentemente, a ferramenta permite desligar recursos desnecessários, gerando economia direta na fatura mensal.

### Etapa 2: 
- **Nome da ferramenta:** Amazon S3 (Simple Storage Service)
- **Foco da ferramenta:** Armazenamento de objetos escalável com foco em otimização de custos.
- **Descrição de caso de uso:** A empresa armazena grandes volumes de dados de ensaios clínicos e documentação regulatória. Com o recurso **S3 Intelligent-Tiering**, o sistema move automaticamente os arquivos entre camadas de acesso baseado no uso. Se um conjunto de dados de uma pesquisa antiga não for acessado por 30 dias, o AWS reduz automaticamente o custo de armazenamento desse dado, sem afetar a disponibilidade caso o pesquisador precise dele futuramente.

### Etapa 3: 
- **Nome da ferramenta:** AWS Lambda
- **Foco da ferramenta:** Computação sem servidor (Serverless) baseada em eventos.
- **Descrição de caso de uso:** Substituição de servidores tradicionais ligados 24/7 por funções que rodam apenas sob demanda. No processamento de relatórios de inventário ou validação de receitas digitais, o código só é executado (e cobrado) no momento em que a ação acontece. Isso elimina o custo fixo de manter máquinas ligadas durante a madrugada ou períodos de baixa atividade, pagando-se apenas pelos milissegundos de processamento utilizados.

## Conclusão
A implementação de ferramentas na empresa **Abstergo Industries** tem como esperado **uma redução significativa no desperdício de recursos computacionais e a automação do ciclo de vida de armazenamento de dados**, o que aumentará a eficiência e a produtividade da empresa. Recomenda-se a continuidade da utilização das ferramentas implementadas e a revisão mensal das métricas de custo para identificar novas oportunidades de economia.

## Anexos

* Planilha de projeção de economia com instâncias ociosas.
* Documentação de configuração de políticas do S3 Intelligent-Tiering.
* Dashboard de monitoramento de execuções do AWS Lambda.

**Paulo Roberto de Oliveira Barbosa**
