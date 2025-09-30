# Configurando-uma-inst-ncia-de-Banco-de-Dados-na-Azure
Este repositório contém o resumo das lições aprendidas durante o desenvolvimento do lab na DIO

Resumo do que aprendi: Configurando uma Instância de Banco de Dados na Azure

No curso aprendi como criar e configurar um banco de dados gerenciado no Azure, entendendo as opções disponíveis e os principais passos de configuração.

Principais pontos:

Tipos de Banco de Dados no Azure

SQL Database (PaaS, totalmente gerenciado).

MySQL e PostgreSQL (instâncias flexíveis e single server).

Cosmos DB (NoSQL, altamente escalável).

Passos para criar uma instância

No Portal do Azure, escolher Criar recurso → Banco de Dados.

Selecionar o tipo de banco (SQL, MySQL, PostgreSQL, etc.).

Definir grupo de recursos, nome da instância e região.

Escolher o modelo de autenticação (usuário/senha, integração com Entra ID).

Configurar camada de desempenho (DTUs, vCores, armazenamento).

Definir backup automático e políticas de retenção.

Ajustar rede e segurança → regras de firewall, acesso privado ou público.

Revisar e criar o recurso.

Opções importantes que vi

Escalabilidade elástica: aumentar ou reduzir capacidade conforme demanda.

Alta disponibilidade: réplicas geográficas para evitar downtime.

Segurança: criptografia de dados em repouso e em trânsito, controle de acesso.

Monitoramento: integração com Azure Monitor e Alerts.

Boas práticas aprendidas

Escolher a região mais próxima para reduzir latência.

Restringir acesso público, preferindo redes privadas e VNet.

Sempre aplicar tags para organização e controle de custos.

Usar backup automático para recuperação de desastres.
