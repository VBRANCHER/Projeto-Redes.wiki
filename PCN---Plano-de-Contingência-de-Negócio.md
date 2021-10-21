# Situações de Plano de Contingência do Negócio

## **3.1 PCN 1 - Ambiente de Monitoramento - Nagios**
* **Tempo estimado:** 1 a 5 minutos
* **Requisitos necessários:** Conhecimento Linux Debian/Ubuntu 
* **Responsáveis:** Vinícius Almada (vinicius_almada@estudante.sc.senai.br) - Principal
 Vinícius Nascimento (vinicius_nascimento6@estudante.sc.senai.br) - Suplente

### **Estratégia:** Recuperar funcionamento do Nagios em caso de queda de energia ou falha da aplicação.


**Ação 1:** Acessar 192.168.100.33/nagiosxi e veríficar a saída

**Ação 2:** Em caso de erro tente executar o comando de recuperação de banco de dados. ./usr/local/nagiosxi/scripts/repair_databases.sh

**Ação 3:** Validar com um dos responsáveis da ação, caso não volte como esperado, acione-os para uma solução mais detalhada.

**Retorno à normalidade:** O endereço acessa o painel do Software normalmente.

Caso não retornar, [ver PRD](https://github.com/VBRANCHER/Projeto-Redes/wiki/PRD---Plano-de-Recupera%C3%A7%C3%A3o-de-Desastres)


## **3.1 PCN 2 - Uso de máquinas virtuais - Vmware**
* **Tempo estimado:** 10 a 20 minutos

* **Requisitos necessários:** Permissão de acesso ao console Vmware Vsphere e Vmware ESXi e estar contido em um dos responsáveis da função.
* **Responsáveis:** Vinícius Nascimento (vinicius_nascimento6@estudante.sc.senai.br).

### **Estratégia:** Falha no funcionamento da máquina virtual e recuperação via cópia de arquivo VMDK.

**Ação 1:** Verificar a causa da falha de funcionamento e apontar para os responsáveis (Caso ambos não estejam presentes terceirizar o uso para um colega).

**Ação 2:** Utilizar seu recurso de backup (citado um exemplo no tópico 2.5.2) e aplicá-lo

**Ação 3:** Estar em conformidade com todos os arquivos necessários para restauração.

**Ação 4:** Recompor os HDs virtuais e validar o funcionamento. Caso não funcione, busque outro método aplicável.

**Retorno à normalidade:** A máquina virtual estar em pleno funcionamento via VMware.

Caso não retornar, [ver PRD](https://github.com/VBRANCHER/Projeto-Redes/wiki/PRD---Plano-de-Recupera%C3%A7%C3%A3o-de-Desastres)


## **3.3 Rede Internet interno **

* **Tempo estimado:** 20 a 50 minutos
* **Responsáveis:** Vinícius Almada (vinicius_almada@estudante.sc.senai.br).

### **Estratégia:** Veríficar falha de rede reestruturando a rede interna da corporação.

**Ação 1:** Ter acesso ao laboraório.

**Ação 2:** Veríficar pelo rack/storage sua conectividade.

**Ação 3:** Veríficar estrutura aplicada, lógica e física.

**Ação 4:** Validar procedimento feito e seu funcionamento (pode até ser um ping dependendo do endereço de IP onde voce quer conectar)

**Retorno à normalidade:** Rede funcionando normalmente 
 
Caso não retornar, [ver PRD](https://github.com/VBRANCHER/Projeto-Redes/wiki/PRD---Plano-de-Recupera%C3%A7%C3%A3o-de-Desastres)
