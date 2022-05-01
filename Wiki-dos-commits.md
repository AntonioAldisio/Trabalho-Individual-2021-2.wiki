# Wiki do projeto Trabalho-Individual-2021-2


## 1. Containerização do Banco

### 1.1 Como rodar

```
docker-compose up
```

Para verificar se a situação do container

```
docker ps
```

Retorno

```
CONTAINER ID   IMAGE           COMMAND                  CREATED          STATUS          PORTS                                       NAMES
bb6517fd869a   postgres        "docker-entrypoint.s…"   49 seconds ago   Up 48 seconds(health)   0.0.0.0:5432->5432/tcp, :::5432->5432/tcp   banco
```

### 1.2 Histórico de commits

A implementação teve a criação dos arquivos:

* [docker-compose.yml](https://github.com/AntonioAldisio/Trabalho-Individual-2021-2/blob/63417426ebe886f4bf2a757449a28e6a56b083f2/aplicacao/docker-compose.yml) - Criação do container de postgres
* [postgre.env](https://github.com/AntonioAldisio/Trabalho-Individual-2021-2/blob/63417426ebe886f4bf2a757449a28e6a56b083f2/aplicacao/postgres.env) - Envfile para o container de postgres

Arquivos alterados:

* [config/database.yml](https://github.com/AntonioAldisio/Trabalho-Individual-2021-2/blob/63417426ebe886f4bf2a757449a28e6a56b083f2/aplicacao/config/database.yml) - Comunicação entre a aplicação e o banco.

## 2. Containerização da Aplicação + Banco

### 2.1 Como rodar

```
docker-compose up --build
```

Para verificar se a situação do container

```
docker ps
```

Retorno

```
CONTAINER ID   IMAGE           COMMAND                  CREATED          STATUS          PORTS                                       NAMES
bb6517fd869a   postgres        "docker-entrypoint.s…"   49 seconds ago   Up 48 seconds(health)   0.0.0.0:5432->5432/tcp, :::5432->5432/tcp   banco
53aa397830de   aplicacao_app   "entrypoint.sh"          48 seconds ago   Up 48 seconds   0.0.0.0:3000->3000/tcp, :::3000->3000/tcp   app
```


![semnginx](https://user-images.githubusercontent.com/19561197/166130226-81e4a7d5-5c6c-449f-ba88-c49980389ce3.png)



### 2.2 Histórico de commits

A implementação teve a criação dos arquivos:

* [Dockerfile](https://github.com/AntonioAldisio/Trabalho-Individual-2021-2/blob/221f0576843403f32831d1c37b37ca8136f70f78/aplicacao/Dockerfile) - Arquivo responsável por criar a imagem da aplicação
* [entrypoint.sh](https://github.com/AntonioAldisio/Trabalho-Individual-2021-2/blob/221f0576843403f32831d1c37b37ca8136f70f78/aplicacao/entrypoint.sh) - Script para semear o banco e iniciar o servidor rails

Arquivos alterados:

* [docker-compose.yml](https://github.com/AntonioAldisio/Trabalho-Individual-2021-2/blob/221f0576843403f32831d1c37b37ca8136f70f78/aplicacao/docker-compose.yml) - inclusão do container da aplicação

## 3. Adição de um container do Nginx 

### 3.1 Como rodar

```
docker-compose up --build
```

Para verificar se a situação do container

```
docker ps
```

Retorno

```
CONTAINER ID   IMAGE           COMMAND                  CREATED          STATUS          PORTS                                       NAMES
df7ed610c8c0   nginx           "/docker-entrypoint.…"   48 seconds ago   Up 47 seconds   0.0.0.0:80->80/tcp, :::80->80/tcp 
bb6517fd869a   postgres        "docker-entrypoint.s…"   49 seconds ago   Up 48 seconds(health)   0.0.0.0:5432->5432/tcp, :::5432->5432/tcp   banco
53aa397830de   aplicacao_app   "entrypoint.sh"          48 seconds ago   Up 48 seconds   0.0.0.0:3000->3000/tcp, :::3000->3000/tcp   app
```

![ngix](https://user-images.githubusercontent.com/19561197/166130296-e515d2f6-306d-4bc4-9263-d808b37bc419.png)


### 3.2 Histórico de commits

A implementação teve a criação dos arquivos:

* [ngnix.conf](https://github.com/AntonioAldisio/Trabalho-Individual-2021-2/blob/d7716b2833674f14f17c4c6635abefea0163198f/aplicacao/nginx.conf) - Arquivo de configuração do nginx


Arquivos alterados:

* [docker-compose.yml](https://github.com/AntonioAldisio/Trabalho-Individual-2021-2/blob/d7716b2833674f14f17c4c6635abefea0163198f/aplicacao/docker-compose.yml) - inclusão do container de ngnix

## 4. Integração Contínua (CI)

CI implmentado dentro do github actions

![Screen Shot 2022-04-30 at 23 58 36](https://user-images.githubusercontent.com/19561197/166130350-e7d55fa8-441c-4117-9521-acf0d59e589e.png)


### 4.1 Histórico de commits

A implementação teve a criação dos arquivos:

* [CI.yml](https://github.com/AntonioAldisio/Trabalho-Individual-2021-2/blob/980613302e7e8ad67ed7ab4054f683b66e0ad148/.github/workflows/CI.yml) - Arquivo do github actions que tem por finalizade executar o build, test e lint da apliacação.

## 5. Deploy Contínuo (CD)

CD implmentado dentro do github actions

![Screen Shot 2022-04-30 at 23 58 47](https://user-images.githubusercontent.com/19561197/166130361-70ab0919-2ec7-40b9-aba7-9d02c72576c3.png)

[Link](https://hub.docker.com/r/antonioaldisio/gcestf) para acesso do docker hub com a imagem

### 5.1 Histórico de commits

A implementação teve a criação dos arquivos:
[CD.yml](https://github.com/AntonioAldisio/Trabalho-Individual-2021-2/blob/b4d77a69d657434cf270b2f253e6c7524d12b07a/.github/workflows/CD.yml)

Arquivos alterados:

* [CD.yml](https://github.com/AntonioAldisio/Trabalho-Individual-2021-2/blob/bbf20c4b2755071b72751e857b804c0f7446cad6/.github/workflows/CD.yml) - Inclusão de regra de espera do CI para iniciar o CD.

* [CD.yml](https://github.com/AntonioAldisio/Trabalho-Individual-2021-2/blob/3daf48bd951a250d2f82e28e1265cc11191dd984/.github/workflows/CD.yml) - Correção de erro de build de imagem

* [CD.yml](https://github.com/AntonioAldisio/Trabalho-Individual-2021-2/blob/7d3dc8568316f9baec0735874e9c66931208db4d/.github/workflows/CD.yml) - Alteração do context: "{{defaultContext}}:aplicacao"
