### Pentest com ARTEX: Atividade de Laboratório em Ambiente Controlado (Docker)

> Baseado no repositório original de Ricardo Kléber: https://gitlab.ifrncn.com.br/ricardokleber/rk-artex-docker

#### ATENÇÃO!!!
<img width="800" height="373" alt="image" src="https://github.com/user-attachments/assets/b9d0b296-a0fd-4432-9cfa-71e8e6d651f8" />


Para esta prática utilizaremos 03 (três) contêineres, sendo um 'artex' (com o orquestrador Artex), outro com um banco de dados Postgresql (obrigatório para uso pelo Artex) e um 'alvo' com 01 (um) serviço vulnerável a ser explorado para 'defacement' da página principal.

![](imagens/rk-artex.jpg)

###### 1. Baixe o repositório git da atividade prática e acesse o diretório específico:

```
git clone https://github.com/Binho-do-Boa/Artex-Docker.git
```
```
cd Artex-Docker
```

###### 2. Carregue as imagens dos contêineres:

```
docker compose pull
```

###### 3. Inicie os contêineres (atacante e alvo)

```
docker compose up -d
```

###### 4. Acesse a Interface do Artex utilizando um navegador:

```
http://localhost:10000
```

---

**Saia dos dockers e pare os contêineres**

```
exit
```
```
docker compose down -v
```
