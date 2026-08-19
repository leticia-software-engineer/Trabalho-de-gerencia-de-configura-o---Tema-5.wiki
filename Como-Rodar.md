# Como Rodar Cada Pipeline

Este guia explica como configurar e executar, na prática, cada um dos pipelines implementados neste projeto. A regra geral é: **o conteúdo de cada pasta (`jenkins/`, `gitlab/`, `github-actions/`, `bitbucket/`, `aws-codepipeline/`) precisa ir para a raiz do repositório correspondente**, pois cada ferramenta procura seu arquivo de configuração no root.

## Jenkins

1. **Instalar o Jenkins localmente (via Docker)**
   Rode `docker run -p 8080:8080 -p 50000:50000 -v jenkins_home:/var/jenkins_home jenkins/jenkins:lts` e acesse `http://localhost:8080`.
2. **Fazer o setup inicial**
   Copie a senha exibida no terminal (ou em `/var/jenkins_home/secrets/initialAdminPassword`), cole na tela de desbloqueio, e escolha "Install suggested plugins".
3. **Garantir Python disponível no agente**
   O `Jenkinsfile` executa comandos `python3`/`pip` diretamente no agente. Se estiver usando o container padrão do Jenkins (sem Python), troque `agent any` por `agent { docker { image "python:3.12-slim" } }` no topo do `Jenkinsfile`.
4. **Criar o Pipeline Job**
   Clique em "New Item" > "Pipeline" > dê um nome. Na seção "Pipeline", escolha "Pipeline script from SCM", selecione Git, informe a URL do repositório e, em "Script Path", aponte para `Jenkinsfile`.
5. **Rodar o pipeline**
   Clique em "Build Now" e acompanhe o progresso na Stage View (Build, Test, Gerar Artefato, Deploy).
6. **Ver resultados e artefatos**
   No build executado, veja o relatório JUnit (aba "Test Result"), o artefato `app-build.zip` (aba "Build Artifacts") e o log completo (Console Output).
7. **Aprovar o deploy**
   O pipeline fica pausado no comando `input`, aguardando alguém clicar em "Proceed" na interface.

## GitLab CI/CD

1. **Criar um projeto no GitLab**
   Em gitlab.com, clique em "New project" > "Create blank project".
2. **Enviar o conteúdo da pasta `gitlab/`**
   Suba `app.py`, `test_app.py`, `requirements.txt` e `.gitlab-ci.yml` diretamente na raiz do repositório.
3. **Não precisa configurar Runner**
   O GitLab.com já disponibiliza runners compartilhados habilitados por padrão em contas gratuitas.
4. **Disparar o pipeline**
   Basta dar um push (ou fazer upload) na branch `main`. O GitLab detecta o `.gitlab-ci.yml` e inicia o pipeline sozinho.
5. **Acompanhar a execução**
   Vá em "Build" > "Pipelines". Cada estágio (build, test, package, deploy) aparece como uma bolinha colorida.
6. **Ver o relatório de testes**
   Clique no job "test" para ver o log do pytest. Como configuramos `reports: junit`, o GitLab também mostra um resumo visual na aba "Tests".
7. **Aprovar o deploy manualmente**
   O job `deploy_producao` fica parado esperando aprovação (`when: manual`). Clique no ícone de play (▶) para liberar a implantação.

## GitHub Actions

1. **Criar um repositório no GitHub**
   Clique em "New repository" e dê um nome.
2. **Enviar o conteúdo da pasta `github-actions/`**
   Suba `app.py`, `test_app.py`, `requirements.txt` na raiz, e o arquivo de workflow exatamente em `.github/workflows/ci.yml`.
3. **Não precisa configurar Runner**
   O GitHub fornece runners hospedados (`ubuntu-latest`) gratuitamente, com limite mensal generoso em contas gratuitas.
4. **Disparar o pipeline**
   O workflow tem `on: push` e `on: pull_request` configurados para a branch `main`. Basta dar um `git push`.
5. **Acompanhar a execução**
   Vá na aba "Actions" do repositório e clique na execução mais recente para ver os jobs (`build-e-teste` e `deploy`).
6. **Ver o relatório de testes e artefatos**
   Ao final da execução, role até "Artifacts" para baixar `resultados.xml` e `app-build.zip`.
7. **Configurar o gate de aprovação (opcional, mas recomendado)**
   Em Settings > Environments > New environment, crie um ambiente `production` e marque "Required reviewers". O job de deploy ficará pendente de aprovação manual.

## Bitbucket Pipelines

1. **Criar um repositório no Bitbucket**
   Em bitbucket.org, clique em "Create repository".
2. **Enviar o conteúdo da pasta `bitbucket/`**
   Suba `app.py`, `test_app.py`, `requirements.txt` e `bitbucket-pipelines.yml` diretamente na raiz do repositório.
3. **Habilitar o Pipelines**
   Vá em Repository settings > Pipelines > Settings, e ative "Enable Pipelines" — diferente do GitLab e GitHub, vem desativado por padrão.
4. **Disparar o pipeline**
   Dê um `git push` para a branch `main`. O Bitbucket detecta o `bitbucket-pipelines.yml` e inicia a execução automaticamente.
5. **Acompanhar a execução**
   Vá na aba "Pipelines" do repositório. Cada step (Build e Test, Gerar Artefato, Deploy Produção) aparece listado com seu status.
6. **Ver o relatório de testes e artefatos**
   Clique no step "Build e Test" para ver o log do pytest. `resultados.xml` e `app-build.zip` ficam disponíveis como artifacts do step.
7. **Criar o ambiente de deploy e aprovar**
   Na primeira execução, o Bitbucket pede para confirmar a criação do ambiente `production`. O step "Deploy Produção" fica parado (`trigger: manual`) até você clicar em "Run".

## AWS CodePipeline

Esta é a mais trabalhosa das cinco, porque o pipeline não fica no repositório — ele orquestra serviços separados da AWS, rquerindo uma conta.

1. **Preparar conta AWS e repositório**
   Crie uma conta AWS (o Free Tier cobre esse teste) e suba `app.py`, `test_app.py`, `requirements.txt` e `buildspec.yml` para um repositório no GitHub — o CodePipeline vai se conectar a ele como fonte.
2. **Criar a conexão com o GitHub**
   No console da AWS, vá em Developer Tools > Settings > Connections > Create connection, escolha GitHub, autorize o acesso e copie o ARN gerado — ele substitui o placeholder `RepoConnectionArn` no `codepipeline.yaml`.
3. **Criar um bucket S3 para artefatos**
   Vá em S3 > Create bucket, com um nome único (ex: `meu-projeto-codepipeline-artifacts`). Esse bucket armazena os artefatos passados entre os estágios do pipeline.
4. **Ajustar e implantar o `codepipeline.yaml`**
   Edite o arquivo substituindo `RepoConnectionArn`, `FullRepositoryId` (org/repo) e o nome do bucket. Depois, vá em CloudFormation > Create stack > With new resources, faça upload do `codepipeline.yaml` e siga o assistente.
5. **Configurar o CodeDeploy (para o estágio de Deploy)**
   Crie uma CodeDeploy Application e um Deployment Group apontando para onde a aplicação será implantada (ex: instâncias EC2 ou ECS), configurando health checks — é essa configuração que permite o rollback automático em caso de falha.
6. **Disparar o pipeline**
   Basta dar um `git push` na branch `main` do repositório conectado. O CodePipeline detecta a mudança automaticamente e inicia a execução pelo estágio Source.
7. **Acompanhar a execução**
   No console, vá em CodePipeline > `pipeline-app-exemplo`. Os 4 estágios (Source, BuildETeste, AprovacaoManual, Deploy) aparecem com status colorido em tempo real.
8. **Ver logs de teste e aprovar o deploy**
   Clique no estágio BuildETeste > Details para ver o log do CodeBuild rodando o pytest. Quando chegar em AprovacaoManual, clique em "Review" e depois "Approve" para liberar o Deploy.

## Testando um cenário de falha

Em qualquer uma das plataformas, edite `test_app.py` e troque, por exemplo, `assert somar(2, 3) == 5` por `== 6`. Dê commit e push. O job/estágio de teste vai falhar, e as etapas seguintes (empacotamento e deploy) não serão executadas
