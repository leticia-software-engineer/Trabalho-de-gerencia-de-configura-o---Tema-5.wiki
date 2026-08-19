# Testes de implementação de pipeline CI/CD

> [!WARNING]
> Atenção: Cada pipeline foi especificada em sua própria pasta, para serem analisadas de forma individual (Ou em conjunto quando necessário).
> O uso da linguagem de programação python foi escolhida pela sua facilidade de aplicação e explicação.
> 
----------
## Oque os testes efetivamente testam
- Toda pasta será seguida de dois arquivos python para serem testados pela pipeline, sendo eles:
  - app.py (Contém funções numéricas básicas)
  - test_app.py (Contém os testes das funções numéricas)
----------
## Funcionamento das pipelines 
----------
### Jenkins
O pipeline implementado no Jenkins é composto pelas seguintes etapas:
1. Checkout
- O Jenkins baixa a versão mais recente do código-fonte a partir do repositório.
2. Build
- O Jenkins inicia o processo de build da aplicação:
  - Cria um ambiente virtual Python (venv);
  - Executa pip install -r requirements.txt, instalando todas as dependências necessárias para a execução e os testes da aplicação.
  - Isso garante que a aplicação seja construída a partir de um estado limpo, isolado de outras instalações da máquina, e esteja pronta para as etapas seguintes de teste e implantação.
3. Teste
- O Jenkins executa a suíte de testes automatizados com pytest, cobrindo as funções principais da aplicação (somar, subtrair, multiplicar, dividir),
  incluindo o tratamento de exceções (ex: divisão por zero).
  O resultado é exportado em formato JUnit (resultados.xml) e publicado na interface do Jenkins, permitindo visualizar rapidamente quais testes passaram ou falharam.
  Caso algum teste falhe, o pipeline é interrompido e as etapas seguintes (empacotamento e implantação) não são executadas.
4. Geração do Artefato
- Após os testes passarem, o Jenkins empacota a aplicação (app.py e requirements.txt) em um arquivo .zip e o armazena como artefato do build (archiveArtifacts),
  permitindo que essa mesma versão validada seja reutilizada na implantação, sem necessidade de gerar um novo pacote.
5. Implantação
- Caso todas as etapas anteriores sejam concluídas com sucesso, o pipeline exige uma aprovação manual (gate) antes de prosseguir — simulando um controle de qualidade antes da liberação em produção.
  Após a aprovação, o Jenkins realiza a implantação do artefato gerado.
6. Ações Pós-Implantação
- Ao final da execução, o Jenkins realiza ações complementares dependendo do resultado do pipeline:
  - Em caso de falha: uma notificação é registrada, mantendo a última versão estável em produção (ponto de partida para uma estratégia de rollback);
  - Em caso de sucesso: a conclusão do pipeline é registrada normalmente.
----------
### GitLab CI/CD
O pipeline implementado no GitLab CI/CD é composto pelas seguintes etapas:
1. Build
- O GitLab inicia um container baseado na imagem python:3.12-slim e executa pip install -r requirements.txt, instalando as dependências da aplicação.
  O cache de pacotes (.cache/pip) é reaproveitado entre execuções, acelerando builds seguintes.
2. Test
- O GitLab reinstala as dependências no container e executa pytest --junitxml=resultados.xml --cov=app, rodando a suíte de testes automatizados e calculando a cobertura de código.
  O resultado é publicado como reports: junit, o que faz o GitLab exibir automaticamente um resumo visual (testes que passaram/falharam) direto na interface do pipeline e do Merge Request.
  Caso algum teste falhe, o estágio é marcado como falho e as etapas seguintes (package e deploy) não são executadas.
3. Package
- Após os testes passarem, o GitLab empacota a aplicação (app.py e requirements.txt) em um arquivo .zip e o armazena como artefato do job, com expiração configurada para 1 semana (expire_in).
4. Deploy (produção)
- Esse estágio só é considerado quando a branch é a main (regra definida em rules).
  Ele é configurado com when: manual, ou seja, fica pendente até que alguém aprove manualmente a execução na interface do GitLab — funcionando como um gate de aprovação antes da liberação em produção.
  O ambiente de destino é registrado (environment: production), permitindo ao GitLab manter um histórico de implantações e, se necessário, reverter para uma versão anterior diretamente pela interface (rollback).
----------
### GitHub Actions
O pipeline implementado no GitHub Actions é composto pelas seguintes etapas:
1. Checkout
- O workflow baixa o código do repositório utilizando a action actions/checkout.
2. Build
- O GitHub Actions configura o ambiente Python (actions/setup-python) e executa pip install -r requirements.txt, instalando as dependências necessárias para a execução e os testes da aplicação.
3. Teste
- O GitHub Actions executa pytest --junitxml=resultados.xml --cov=app, rodando a suíte de testes automatizados.
  O resultado é publicado como artefato do workflow (actions/upload-artifact), ficando disponível para download e consulta na aba "Actions" do repositório.
  Caso algum teste falhe, o job build-e-teste é interrompido e o job de deploy — que depende dele (needs: build-e-teste) — não é executado.
4. Geração do Artefato
- Após os testes passarem, o workflow empacota a aplicação (app.py e requirements.txt) em um arquivo .zip e o publica como artefato do workflow, para ser reaproveitado na etapa de deploy.
5. Implantação
- O job de deploy só é executado se a branch for a main (if: github.ref == 'refs/heads/main') e depende da conclusão bem-sucedida do job anterior.
  Ele é vinculado a um environment chamado production, que pode ser configurado no GitHub com "required reviewers" — fazendo com que a execução fique pendente até a aprovação manual de um revisor, funcionando como gate antes da liberação em produção.
  Após a aprovação, o artefato gerado é baixado e implantado.
6. Ações Pós-Implantação
- O GitHub Actions mantém o histórico de execuções de cada workflow, incluindo logs, artefatos gerados e o status de cada etapa, permitindo consultar rapidamente uma execução anterior — inclusive para fins de rollback, reimplantando manualmente um artefato de uma execução bem-sucedida anterior.
----------
### Bitbucket Pipelines
O pipeline implementado no Bitbucket Pipelines é composto pelas seguintes etapas:
1. Build e Test
- O Bitbucket utiliza a imagem python:3.12-slim e executa, em um único step, pip install -r requirements.txt seguido de pytest --junitxml=resultados.xml --cov=app,
  instalando as dependências e rodando a suíte de testes automatizados.
  O arquivo de resultado (resultados.xml) é registrado como artefato do step, e o cache de pip é reaproveitado entre execuções para acelerar builds seguintes.
  Caso algum teste falhe, os steps seguintes (geração de artefato e deploy) não são executados.
2. Geração do Artefato
- Esta etapa só é executada na branch main. Após os testes passarem, o Bitbucket empacota a aplicação (app.py e requirements.txt) em um arquivo .zip e o registra como artefato do step,
  para ser reaproveitado na etapa de implantação.
3. Deploy Produção
- Este step é marcado como deployment: production e trigger: manual, o que faz o Bitbucket criar automaticamente um gate de aprovação manual antes da implantação — a execução fica pendente até que alguém libere manualmente pela interface.
  Após a aprovação, o artefato gerado é implantado.
4. Ações Pós-Implantação
- O Bitbucket mantém, na aba "Deployments", o histórico de todas as implantações realizadas em cada ambiente, permitindo consultar rapidamente qual versão está em produção e reimplantar manualmente uma versão anterior em caso de falha (rollback).
----------
### AWS CodePipeline
O pipeline implementado no AWS CodePipeline é composto pelas seguintes etapas:
1. Source
- O CodePipeline monitora o repositório configurado (via CodeStar Source Connection) e, a cada novo commit na branch main, baixa a versão mais recente do código-fonte, disparando automaticamente uma nova execução do pipeline.
2. Build e Test
- Esta etapa é delegada ao AWS CodeBuild, que executa as instruções definidas no buildspec.yml:
  - install: instala o runtime Python e executa pip install -r requirements.txt;
  - build: executa pytest --junitxml=resultados.xml --cov=app, rodando a suíte de testes automatizados;
  - post_build: empacota a aplicação (app.py e requirements.txt) em um arquivo .zip.
  O resultado dos testes é publicado como reports (formato JUNITXML), ficando disponível no console do CodeBuild.
  Caso algum teste falhe, o build é marcado como falho e o pipeline é interrompido antes de chegar às etapas seguintes.
3. Aprovação Manual
- O pipeline inclui uma ação do tipo Approval (Manual), que interrompe a execução até que um responsável aprove manualmente a implantação pelo console da AWS — funcionando como gate de qualidade antes da liberação em produção.
4. Deploy
- Após a aprovação, o artefato gerado é implantado pelo AWS CodeDeploy no ambiente de produção (deployment group).
  O CodeDeploy realiza verificações de saúde (health checks) após a implantação e, caso identifique falha, executa automaticamente o rollback para a versão anterior estável — sem necessidade de intervenção manual.
5. Monitoramento Pós-Implantação
- A implantação e a aplicação em produção podem ser monitoradas pelo Amazon CloudWatch, que coleta métricas, logs e permite configurar alarmes automáticos, complementando o rollback automático do CodeDeploy com visibilidade contínua sobre a saúde da aplicação.
