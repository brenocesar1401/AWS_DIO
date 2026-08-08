# AWS
Aprendizado AWS com a DIO

*  Modelos de negócios *

  SaaS (Software as a Service ) => paga-se para utilizar
  PaaS (Plataform as a Service ) => paga-se pela plataforma
  IaaS (Infraestructure as a Service ) => paga-se pela infraestrutura
  On Premise => Toda infraestrutura e controle/responsabilidade com o cliente

Quanto maior o controle, maior a responsabildiade. Sendo SaaS < PaaS < IaaS < On Premise.

* Conceitos Fundamentais *

  Regions => projetadas para serem isoladas, maior tolerância à falhas. Comporta Avaiability Zones dentro delas.
  Availability Zones => datacenters independentes fisicamente, mas conectados logicamente para maior disponibilidade

  Fatores importanntes para escolhas:
    * Compliance
    * Disponibilidade de serviço
    * Custo
    * Latência

* Formas de acesso *

  Console => pelo navegador, o mais amigável
  Cloud shell => linha de comando, em Python no navegador
  AWS CLI => linha de comando local

* Primeiros contatos *

  EC2 => Elastic Computer Cloud; máquinas virtuais na AWS; Linux ou Windows; CPU + Rede + Memória + SO + Disco; IaaS ( Infra de responsabilidade da AWS. Responsabilidade dos aplicativos, dados e conexões com o cliente)
  Diferentes famílias, escolher baseado no Custo + Eficiência + Escalabilidade;
  Otimização dos recursos: desligar instâncias nao utilizadas; remover recursos ociosos ou não utilizados;
  OBS: Não basta dar stop na instância, tem que fazer o dealocate para economizar recursos.
  EBS => Elastic Block Store; Expansão de forma rápida de volume de armazenamento;
  Tal qual um HD Externo anexado a VM. É uma partição.
  S3 => Simple Storage Service; Upload não paga, mas leitura paga. Diferentes classes suprem a necessidade de acordo com a frequência de acesso.

* AMI e Snapshots *

  AMI é uma forma de manter uma imagem que possa ser replicada em diferentes máquinas.

  Snapshots são backups nativos passíveis de serem configurados a frequência.

  Enquanto Snapshots fazem o backup somente do volume, as Imagens replicarão volumes + servidor.
    

  
