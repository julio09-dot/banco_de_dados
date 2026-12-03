## Configuração do Servidor Educacional
O objetivo é simular um ambiente real de produção. 
```mermaid 
graph LR 
A[Cliente]<--Dados-->B[Servidor]
``` 
---
**Objetivo**: 
- Experiência real de mercado,
- Administração de recursos,
- Experiência em servidores Linux.

## Servidor de arquivos
Servidor educacional para arquivos, assim não dependendo da rede externa.

```mermaid
graph TD 
A[Servidor SENAI
\\10.87.36.10] --Arquivos--> B[Computador]
``` 
---
## Servidor de Desenvolvimento
Cada aluno, recebe o seu próprio acesso.
Cada máquina, possui um endereço de IP diferente.

>192.168.10.39

|Recurso|Configuração|
|-------|------------|
|CPU|2 cores|
|RAM| 512 MB |
|DISCO| 6 GB |
|SISTEMA OPERACIONAL| Ubuntu 26.04 LTS|
|ACESSO| SSH (Secure Shell)|

Dados de acesso:
|Campo|Valor|
|---|----|
|IP do Container|192.168.10.37|
|Usuário|Root|
|Senha Inicial|aluno01|

Comando para visualizar uso de recursos: 
```bash
htop
``` 
Comando para alteração de senha:
```bash
passwd
``` 
---

## Banco de Dados
- Dados: isolados que não dizem muita coisa. Ex: Platini, Futebol, Chuteira.
- Informação: Dados estruturados. Ex: O Platini comprou uma chuteira para jogar futebol.
- Conhecimento: O que podemos extrair à partir das informações. Ex: O Platini vai jogar futebol com a I1D35. 

```mermaid
graph LR 
A[Dado: Chuteira] --> B[Processamento] --> C[Informação: O cliente precisa de uma chuteira]
``` 
---
O fluxo normal de um banco de dados, está representado à seguir: 

```mermaid 
graph LR
    A[Usuário] --> B[Aplicação] --> C[(Banco de Dados)]
``` 
> Por qual razão,as empresas não salvam os dados em arquivos comuns?

```mermaid
graph TD
A[Guardar dados] --> B[Banco de Dados]
A[Guardar dados] --> C[Arquivos/Planilhas]
B-->B1[Vários usuários ao mesmo tempo]
B-->B2[Backup e sincronização]
B-->B3[Consultas otimizadas e rápidas]
C-->C1[Um arquivo por vez]
C-->C2[Backup ineficiente]
``` 
--- 

## SGBD
Sistema Gerenciador de Banco de Dados.
> POSTGRESQL: SGBD OpenSource e muito completo. 

Primeiro, começamos atualizando os pacotes:
```bash 
sudo apt update && upgrade 
```

Para instalação do Postgresql:
```bash
sudo apt install -y postgresql
``` 