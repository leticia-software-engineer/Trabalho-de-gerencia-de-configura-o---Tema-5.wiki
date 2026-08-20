# Teste prático
----------
> [!WARNING]
> Aqui testaremos como funcionaria uma pipeline utilizando o gitlab-ci.
> Se quiser verificar os outros pipelines, pode-se ver a seção #Como Rodar.
----------
## Erro na hora de verificar os packages (Pacotes)
----------
Nessa imagem abaixo, percebemos que fizemos um deploy, e a parte de build e test occoreu de forma correta, mas na hora de analisar os pacotes, houve um error.
<img width="1180" height="405" alt="deploy_error" src="https://github.com/user-attachments/assets/4c24b654-61d6-4d56-bbca-f5ff5db9493f" />
----------
Abrindo ele, descobrimos através do log que os artefatos não conseguem serem zipados, porquê não foi encontrado o comando zip (Serve para compactar arquivos).

<img width="626" height="94" alt="deploy_error2" src="https://github.com/user-attachments/assets/ea4307af-b650-46d5-9a45-fe1e70b18339" />
----------
Ao fazermos uma pesquisa, descobrimos que a imagem do python que estamos usando (python3.12on-slim), não tem esse comando imbutido, pois é uma imagem bem simples que contém o minimo para o python funcionar
<img width="951" height="124" alt="deploy_error3" src="https://github.com/user-attachments/assets/aad88905-fa0b-442d-95a7-d2e617898717" />
----------
Ao voltar a tela principal do nosso repositório, podemos perceber que o commit que mandamos, está "unverified" (Não verificado), oque não o deixa ser commitado na main.
<img width="800" height="36" alt="deploy_error4" src="https://github.com/user-attachments/assets/215e1691-c681-4900-851c-1c8cc19d0352" />
----------
Após ter descoberto o erro, procuramos uma alternativa, e descobrimos que podemos tanto instalar o comando faltando, ou ainda melhor, utilizar o python para zipar nosso arquivo usando o comando
```python3 -m zipfile -c app-build.zip app.py requeriments.txt``` 
<img width="1193" height="123" alt="deploy_error5" src="https://github.com/user-attachments/assets/6883503f-6db4-4e18-8c38-47b7105c42c3" />
----------
Após mandarmos o commit do gitlab-ci, é rodado novamente ele, e dessa vez, o programa compila normalmente e é zipado como deveria ser.
Clikando em jobs, podemos ver oque passou ou não. No caso do nosso novo commit, tudo passou direitinho.
----------
<img width="1831" height="644" alt="deploy_error6" src="https://github.com/user-attachments/assets/d1e6e6f6-37dc-4a2b-bdeb-cf2e1b27beb5" />
----------
Aqui podemos ver os testes que foram feitos utilizando o junit, e salvando em um arquivo.xml. Assim concluimos uma pipeline simples do gitlab. 
<img width="1349" height="564" alt="deploy_error7" src="https://github.com/user-attachments/assets/cd7a7315-cea7-4a61-9f83-4cdf37a28b15" />
## Principais decobertas com esse exemplo:
- Que a pipeline não só analisa oque foi comitado, mas também a si própria, oque o torna muito mais robusta por considerar que ela mesma pode conter erros.
- Entendemos que o pipeline pode fazer testes automatizados (No nosso caso, utilizando o Junit) oque deixa nosso sistema mais seguros, sempre que fazer um commit, ele checa os testes, e se não passarem, o commit não vai para revisão.