# RELATÓRIO DE IMPLEMENTAÇÃO DE SERVIÇOS AWS

**Data:** 14/01/2026  
**Empresa:** Abstergo Industries  
**Responsável:** Gabriel Previati De Souza

## Introdução
Este relatório apresenta o processo de implementação de ferramentas na empresa Abstergo Industries, realizado por Gabriel Previati. O objetivo do projeto foi elencar 3 serviços AWS, com a finalidade de realizar diminuição de custos imediatos.

## Descrição do Projeto
O projeto de implementação de ferramentas foi dividido em 3 etapas, cada uma com seus objetivos específicos. A seguir, serão descritas as etapas do projeto:

### Etapa 1: 
- **Nome da ferramenta:** Amazon EC2 (Elastic Compute Cloud)
- **Foco da ferramenta:** Computação Elástica e Escalabilidade
- **Descrição de caso de uso:** Migração de servidores físicos legados (on-premise) que operavam com capacidade ociosa para instâncias EC2. Com o uso de *Auto Scaling*, garantimos que a empresa pague apenas pelo processamento utilizado durante os horários de pico, desligando recursos desnecessários durante a noite.

### Etapa 2: 
- **Nome da ferramenta:** Amazon S3 (Simple Storage Service)
- **Foco da ferramenta:** Armazenamento de Objetos de Baixo Custo
- **Descrição de caso de uso:** Substituição do antigo servidor de arquivos local e fitas de backup por buckets S3. Utilizamos a classe de armazenamento *S3 Intelligent-Tiering* para mover automaticamente dados pouco acessados para camadas mais baratas (Archive), reduzindo drasticamente os custos de armazenamento de longo prazo.

### Etapa 3: 
- **Nome da ferramenta:** AWS Cost Explorer
- **Foco da ferramenta:** Monitoramento e Gestão de Custos
- **Descrição de caso de uso:** Implementação de painéis de controle para visualizar os gastos diários da infraestrutura. A ferramenta permitiu identificar recursos "zumbis" (não utilizados) e configurar alertas de orçamento (AWS Budgets), evitando surpresas na fatura no final do mês.

## Conclusão
A implementação de ferramentas na empresa Abstergo Industries tem como esperado a redução de custos operacionais (OpEx) e a eliminação de gastos fixos com hardware (CapEx), o que aumentará a eficiência e a produtividade da empresa. Recomenda-se a continuidade da utilização das ferramentas implementadas e a busca por novas tecnologias que possam melhorar ainda mais os processos da empresa.

## Anexos

- [Link para a documentação oficial do Amazon EC2](https://aws.amazon.com/pt/ec2/)
- [Link para a documentação oficial do Amazon S3](https://aws.amazon.com/pt/s3/)
- [Calculadora de Preços da AWS](https://calculator.aws/)

---
**Assinatura do Responsável pelo Projeto:**
      **Gabriel Previati de Souza**
[Seu Nome Aqui]
