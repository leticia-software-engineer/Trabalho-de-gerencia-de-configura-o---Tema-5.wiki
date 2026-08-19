# Principais Diferenças entre as Plataformas de CI/CD

Este documento complementa o `README.md`, destacando as diferenças mais relevantes entre Jenkins, GitLab CI/CD, GitHub Actions, Bitbucket Pipelines e AWS CodePipeline — com base na implementação prática realizada em cada pipeline deste projeto.

## 1. Arquitetura e Hospedagem

- **Jenkins** é a única ferramenta **self-hosted por natureza**: é preciso instalar, configurar e manter o próprio servidor (e os *agents*/*runners* que executam os jobs). Isso dá controle total sobre o ambiente, mas exige uma equipe de infraestrutura dedicada.
- **GitLab CI/CD**, **GitHub Actions** e **Bitbucket Pipelines** são **nativos da plataforma de versionamento de código** (SaaS por padrão, com opção self-hosted no caso do GitLab). O pipeline "mora" dentro do mesmo produto onde está o repositório, o board de tarefas e as *pull/merge requests*.
- **AWS CodePipeline** é um **serviço gerenciado de nuvem**, desacoplado do repositório: ele *orquestra* outros serviços da AWS (CodeBuild, CodeDeploy, S3, CloudWatch) em vez de executar os passos diretamente.

## 2. Formato de Configuração

| Ferramenta | Arquivo | Formato |
|---|---|---|
| Jenkins | `Jenkinsfile` | Groovy (pipeline como código) |
| GitLab CI/CD | `.gitlab-ci.yml` | YAML declarativo |
| GitHub Actions | `.github/workflows/ci.yml` | YAML declarativo |
| Bitbucket Pipelines | `bitbucket-pipelines.yml` | YAML declarativo |
| AWS CodePipeline | `buildspec.yml` (build) + definição do pipeline via Console/CloudFormation/CDK | YAML (build) + JSON/YAML (infraestrutura) |

O Jenkins se destaca por usar uma linguagem de programação real (Groovy), o que permite lógica mais complexa (loops, condicionais, funções reutilizáveis), mas também aumenta a curva de aprendizado. As demais ferramentas usam YAML declarativo — mais simples de ler, porém mais limitado para lógica condicional avançada. O AWS CodePipeline é o caso mais particular: a definição do *pipeline em si* não fica junto do código da aplicação, e sim como infraestrutura separada.

## 3. Mecanismos de Aprovação (Gates)

Todas as ferramentas implementadas neste projeto possuem uma etapa de aprovação manual antes do deploy em produção, mas a forma de configurar difere:

- **Jenkins**: comando `input` dentro do próprio `Jenkinsfile` — a lógica de aprovação vive no código do pipeline.
- **GitLab CI/CD**: atributo `when: manual` no job de deploy.
- **GitHub Actions**: `environment` com *required reviewers* configurado nas configurações do repositório (fora do arquivo YAML).
- **Bitbucket Pipelines**: `trigger: manual` combinado com `deployment: production`.
- **AWS CodePipeline**: ação nativa do tipo `Approval` (`Manual`) — é um *estágio de primeira classe* do pipeline, não uma configuração dentro de um step de build.

## 4. Rollback

Esta é uma das diferenças mais importantes entre as ferramentas:

- **Jenkins, GitLab, GitHub Actions e Bitbucket**: o rollback **não é automático por padrão**. Nas implementações deste projeto, ele é, na prática, manual — normalmente feito reimplantando um artefato ou commit anterior que já passou pelo pipeline (no Jenkins isso pode ser scriptado; no GitLab e Bitbucket, a interface de *Environments/Deployments* facilita reexecutar uma versão anterior).
- **AWS CodePipeline**: é a única com **rollback automático nativo**. O CodeDeploy monitora *health checks* após a implantação e, se detectar falha, reverte sozinho para a última versão estável — sem intervenção manual.

## 5. Monitoramento Pós-Deploy

- **AWS CodePipeline** tem a integração mais forte, via **Amazon CloudWatch** (métricas, logs e alarmes nativos do ecossistema AWS).
- **GitLab CI/CD** oferece integração nativa parcial via *Auto DevOps* + Prometheus.
- **Jenkins, GitHub Actions e Bitbucket Pipelines** não têm um módulo de observabilidade nativo robusto — o monitoramento pós-deploy depende de ferramentas externas (Datadog, New Relic, Grafana etc.) integradas manualmente.

## 6. Rastreabilidade (link entre código, tarefa e deploy)

- **Bitbucket Pipelines** se destaca aqui pela integração nativa com o **Jira** (Atlassian), permitindo rastrear qual *issue* originou qual commit, build e deploy.
- **GitLab CI/CD** também tem rastreabilidade forte, pois reúne repositório, board de tarefas, CI/CD e registry de containers em uma única plataforma.
- **GitHub Actions** depende mais de integrações externas (ex: GitHub Projects) para esse nível de rastreabilidade completa.
- **Jenkins** tem a rastreabilidade mais fraca nativamente, pois normalmente fica desacoplado do sistema de gestão de tarefas.

## 7. Curva de Aprendizado e Manutenção

| Ferramenta | Curva de aprendizado | Esforço de manutenção |
|---|---|---|
| Jenkins | Alta | Alto (infraestrutura própria) |
| GitLab CI/CD | Média | Baixo (SaaS) / Médio (self-hosted) |
| GitHub Actions | Baixa | Baixo (SaaS) |
| Bitbucket Pipelines | Média | Baixo (SaaS) |
| AWS CodePipeline | Média/Alta | Baixo, mas exige conhecimento do ecossistema AWS |

## 8. Cenário de Uso Mais Indicado

- **Jenkins**: times com necessidade de alta customização e infraestrutura própria (ex: empresas com requisitos específicos de segurança/compliance que não podem usar SaaS).
- **GitLab CI/CD**: times que já usam GitLab como plataforma única de desenvolvimento (código + CI + segurança + registry).
- **GitHub Actions**: projetos hospedados no GitHub, especialmente open source, ou times pequenos/médios que querem começar rápido.
- **Bitbucket Pipelines**: times que já usam o ecossistema Atlassian (Jira, Confluence) e valorizam a rastreabilidade entre tarefa e deploy.
- **AWS CodePipeline**: aplicações já hospedadas na AWS, especialmente quando rollback automático e estratégias avançadas de deploy (blue/green, canary) são requisitos críticos.

## Resumo Comparativo

| Critério | Jenkins | GitLab CI/CD | GitHub Actions | Bitbucket Pipelines | AWS CodePipeline |
|---|---|---|---|---|---|
| Hospedagem | Self-hosted | SaaS/Self-hosted | SaaS | SaaS | Cloud (AWS) |
| Configuração | Groovy (`Jenkinsfile`) | YAML | YAML | YAML | YAML + infra separada |
| Gate de aprovação | Manual (código) | Manual (config) | Manual (config externa) | Manual (config) | Nativo (estágio próprio) |
| Rollback automático | Não | Não | Não | Não | **Sim** |
| Monitoramento nativo | Não | Parcial | Não | Não | **Sim (CloudWatch)** |
| Rastreabilidade nativa | Baixa | Alta | Média | Alta (c/ Jira) | Média |
| Curva de aprendizado | Alta | Média | Baixa | Média | Média/Alta |
