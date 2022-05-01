# Wiki do projeto Trabalho-Individual-2021-2


## 1. Containerização do Banco

A implementação teve a criação dos arquivos:

* [docker-compose.yml](https://github.com/AntonioAldisio/Trabalho-Individual-2021-2/blob/63417426ebe886f4bf2a757449a28e6a56b083f2/aplicacao/docker-compose.yml) - Criação do container de postgres
* [postgre.env](https://github.com/AntonioAldisio/Trabalho-Individual-2021-2/blob/63417426ebe886f4bf2a757449a28e6a56b083f2/aplicacao/postgres.env) - Envfile para o container de postgres

Arquivos alterados:

* [config/database.yml](https://github.com/AntonioAldisio/Trabalho-Individual-2021-2/blob/63417426ebe886f4bf2a757449a28e6a56b083f2/aplicacao/config/database.yml) - Comunicação entre a aplicação e o banco.

## 2. Containerização da Aplicação + Banco

A implementação teve a criação dos arquivos:

* [Dockerfile](https://github.com/AntonioAldisio/Trabalho-Individual-2021-2/blob/221f0576843403f32831d1c37b37ca8136f70f78/aplicacao/Dockerfile) - Arquivo responsável por criar a imagem da aplicação
* [entrypoint.sh](https://github.com/AntonioAldisio/Trabalho-Individual-2021-2/blob/221f0576843403f32831d1c37b37ca8136f70f78/aplicacao/entrypoint.sh) - Script para semear o banco e iniciar o servidor rails

Arquivos alterados:

* [docker-compose.yml](https://github.com/AntonioAldisio/Trabalho-Individual-2021-2/blob/221f0576843403f32831d1c37b37ca8136f70f78/aplicacao/docker-compose.yml) - inclusão do container da aplicação

## 3. Adição de um container do Nginx 

A implementação teve a criação dos arquivos:

* [ngnix.conf](https://github.com/AntonioAldisio/Trabalho-Individual-2021-2/blob/d7716b2833674f14f17c4c6635abefea0163198f/aplicacao/nginx.conf) - Arquivo de configuração do nginx


Arquivos alterados:

* [docker-compose.yml](https://github.com/AntonioAldisio/Trabalho-Individual-2021-2/blob/d7716b2833674f14f17c4c6635abefea0163198f/aplicacao/docker-compose.yml) - inclusão do container de ngnix

## 4. Integração Contínua (CI)

A implementação teve a criação dos arquivos:

* [CI.yml](https://github.com/AntonioAldisio/Trabalho-Individual-2021-2/blob/980613302e7e8ad67ed7ab4054f683b66e0ad148/.github/workflows/CI.yml) - Arquivo do github actions que tem por finalizade executar o build, test e lint da apliacação.

## 5. Deploy Contínuo (CD)

[Link](https://hub.docker.com/r/antonioaldisio/gcestf) para acesso do docker hub com a imagem

A implementação teve a criação dos arquivos:
[CD.yml](https://github.com/AntonioAldisio/Trabalho-Individual-2021-2/blob/b4d77a69d657434cf270b2f253e6c7524d12b07a/.github/workflows/CD.yml)

Arquivos alterados:

* [CD.yml](https://github.com/AntonioAldisio/Trabalho-Individual-2021-2/blob/bbf20c4b2755071b72751e857b804c0f7446cad6/.github/workflows/CD.yml) - Inclusão de regra de espera do CI para iniciar o CD.

* [CD.yml](https://github.com/AntonioAldisio/Trabalho-Individual-2021-2/blob/3daf48bd951a250d2f82e28e1265cc11191dd984/.github/workflows/CD.yml) - Correção de erro de build de imagem

* [CD.yml](https://github.com/AntonioAldisio/Trabalho-Individual-2021-2/blob/7d3dc8568316f9baec0735874e9c66931208db4d/.github/workflows/CD.yml) - Alteração do context: "{{defaultContext}}:aplicacao"
