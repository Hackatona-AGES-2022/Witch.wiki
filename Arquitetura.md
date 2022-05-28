A arquitetura do projeto foi definida pelo grupo durante o _brainstorm_ inicial. 

Optamos por utilizar como tecnologia principal o `javascript` para o desenvolvimento do _frontend_ (React e Typescript) e do _backend_ (NestJS e Typescript). E o banco de dados MySQL.

## Modelo Banco de dados

![image](https://user-images.githubusercontent.com/55322390/170827586-4cf1876b-2b84-4bcb-a663-c5e6e8a63f98.png)


## Arquitetura 

Conforme ilustrado pela figura abaixo, a arquitetura do sistema contém 3 camadas base: frontend, backend (servidor) e banco de dados. A camada de frontend se comunica exclusivamente com a de backend, enquanto esta se comunica tanto com o banco de dados quanto com o validador de CPF, assumindo a responsabilidade de lidar com as dependências externas e prover uma interface simplificada para o frontend.

![coven architecture drawio](https://user-images.githubusercontent.com/19597184/170828982-8c0e81d2-ebd2-4f04-af69-15683e5e2425.png)

## Frontend

O frontend do projeto foi desenvolvido utilizando a tecnologia React junto do typescript para melhor checagem de tipos e experiência de desenvolvimento. Para a estilização contamos com a biblioteca `tailwind css` para apoio, já que a biblioteca provê diversos estilos pré definidos agrupados por classes com nomes sginificativos. Maiores informações sobre o React, Typescript e Tailwind podem ser encontrados nas seguintes referências:

- React: https://pt-br.reactjs.org/
- Typescript: https://www.typescriptlang.org/
- Tailwind: https://tailwindcss.com/

## Backend

No backend do projeto foi utilizado o NestJS, framework de backend que possui abordagem similar a estrutura de módulos, serviços e guards do framework Angular (Google). Com NestJS é possível criar explícitas delimitações dos níveis de código na arquitetura do servidor além de facilitar o ramp up de membros do time que já possuem experiência com o Angular e com o frontend. 
Mais sobre o NestJS: https://nestjs.com/

## AWS

O time não chegou a configurar o sistema AWS para a nossa aplicação, mas criamos uma arquitetura para o sistema.

![image](https://user-images.githubusercontent.com/55322390/170829806-c36d5bae-60f4-4b3f-9bda-ab8dbb4587d9.png)

Para o `frontend` decidimos seguir a recomendação da AWS para aplicações que utilizam _JavaScript frameworks_ para implementar uma _single-page application_.  Onde utilizamos o [Amazon Simple Storage Service](https://aws.amazon.com/s3/) (Amazon S3) and [Amazon CloudFront](https://aws.amazon.com/cloudfront/).

Para o `backend` decidimos utilizar o [Amazon ECS](https://aws.amazon.com/ecs/) com o [AWS Fargate](https://aws.amazon.com/fargate/).

Para o armazenamento de dados iremos utilizar o [Amazon RDS](https://aws.amazon.com/pt/rds/).