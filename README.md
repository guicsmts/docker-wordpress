# WordPress Docker

Ambiente Docker para execução de aplicações WordPress utilizando Docker Compose, proporcionando uma implantação rápida, padronizada e fácil de manter.

## Visão Geral

Este projeto fornece uma stack completa para hospedagem e desenvolvimento de sites WordPress utilizando containers Docker. A solução permite iniciar um ambiente funcional em poucos minutos, mantendo isolamento entre serviços e simplificando a administração da infraestrutura.

A arquitetura foi projetada para suportar ambientes de desenvolvimento, homologação e pequenos ambientes de produção.

## Recursos

* WordPress containerizado
* Banco de dados MySQL integrado
* Orquestração através do Docker Compose
* Configuração simplificada
* Ambiente reproduzível entre equipes
* Persistência de dados através de volumes
* Fácil atualização de componentes
* Implantação rápida

## Arquitetura

A stack é composta pelos seguintes serviços:

* WordPress
* MySQL
* Docker Compose
* Volumes Persistentes
* Rede Docker Privada

## Estrutura do Projeto

```text
.
├── wordpress/
├── mysql/
├── docker-compose.yml
├── .env
└── README.md
```

## Requisitos

* Docker
* Docker Compose
* Git

## Clone Repository

```bash
git clone https://github.com/<username>/wordpress-docker.git

cd wordpress-docker
```

## Configure Environment Variables

```bash
cp .env.example .env
```

Example:

```env
MYSQL_DATABASE=wordpress
MYSQL_USER=wordpress
MYSQL_PASSWORD=wordpress
MYSQL_ROOT_PASSWORD=root
```

## Start Environment

```bash
docker-compose up -d
```

## Check Running Containers

```bash
docker ps
```

## View Container Logs

```bash
docker-compose logs -f
```

## Access WordPress

```text
http://localhost:8080
```

## Stop Environment

```bash
docker-compose down
```

## Remove Environment and Volumes

```bash
docker-compose down -v
```

## Update Containers

```bash
docker-compose pull

docker-compose up -d
```

## Backup Database

```bash
docker exec mysql mysqldump -u root -p wordpress > backup.sql
```

## Restore Database

```bash
docker exec -i mysql mysql -u root -p wordpress < backup.sql
```

## Persistent Data

Os dados permanecem armazenados mesmo após reinicializações dos containers através dos volumes Docker configurados para:

* Banco de dados MySQL
* Arquivos do WordPress
* Plugins
* Temas
* Uploads

## Use Cases

* Desenvolvimento local
* Ambientes de homologação
* Laboratórios de estudo
* Sites institucionais
* Blogs corporativos
* Provas de conceito
* Migração de ambientes WordPress

## Best Practices

* Utilize variáveis de ambiente para credenciais
* Não versione arquivos `.env`
* Realize backups periódicos do banco de dados
* Utilize volumes persistentes
* Mantenha as imagens atualizadas
* Restrinja portas expostas em ambientes produtivos
* Utilize proxy reverso para HTTPS em produção

## Contribuição

Contribuições, correções e melhorias são bem-vindas.

1. Fork the repository
2. Create a feature branch
3. Commit your changes
4. Open a Pull Request

## Licença

Este projeto está disponível sob a licença definida pelo mantenedor do repositório.
