# Code Girls - Desafio1

## Instâncias EC2
 EC2 (Elastic Compute Cloud) são as VMs na AWS, podendo ser com SO Windows ou Linux. Como uma máquina comum, ela é composta por: CPU, Memódia, Disco, Redee e SO. Ela é considerada um IAAS (Infraestrutura como Serviço), ou seja, a máquina pode ser escolhida no momento de sua criação e o usuário é responsável pela configuração dos aplicativos, gestão dos dados e conexões. Dessa froma, é importante entender quais serão os recursos adequados para sua estrutura sem que isso gere custos elevados e garanta a escabilidade e eficiência de acordo com a necessidade.

## Otimização dos Recursos
 É importante conhecer algumas práticas para garantir a otimização de custo na AWS. Algumas interessante são:
- Desligar instâncias não utilizadas em períodos noturnos ou finais de semana nos ambientes de testes, treinamento e desenvolvimento;
- Remover recursos ociosos e não utilizados;
- Escalar recursos horizontalmente ou verticalmente para lidar com um pico de consumo e reduzi-los conforme a diminuição da demanda:
                        - Verticalmente: Acrescentar ou reduzir capacidade de um recurso em um mesmo nó e geralmente está relacionado a alterar o número de vCPUs, memória, storage, rede de uma instância.
                        - Horizontalmente: Aumentar o número de recursos. Por exemplo, adicionando mais um disco rígido, adicionando mais uma instância para suportar a aplicação.

Além disto, também é possível optar por modelos diferentes de intâncias.
- On-Demand: flexível, paga por hora; ideal para testes e workloads variáveis;
- Reservadas: mais baratas, mas exigem compromisso de uso por longo prazo;
- Spot: até 90% de desconto. Ideais para cargas tolerantes a interrupções, mas podem ser encerradas pela AWS a qualquer momento.

## Amazon EBS
 EBS (Elastic Block Store) é uma storage confiável que pode ser anexado a qualquer instância EC2. Toda instância EC2 possui um armazenamento para o SO mas é com o EBS que conseguimos expandir rapidamente a capacidade de armazenamento. Por exemplo, para armazenar aplicativos web, logs e bancos de dados como MySQL, PostgreSQL e Oracle.

## S3
O S3 (Amazon Simple Storage Service) é um serviços de armazenamento de objetos em nuvem oferecidos pela AWS, ideal para armazenar, organizar e recuperar grandes volumes de dados de forma segura e escalável. Ele possui algumas classes de storages onde conseguimos economizar nos custos. Podemos utilizar regra de ciclo de vida para definir a forma como o Amazon S3 gere os objetos durante o seu tempo de vida. O Lifecycle permite fazer a transição de objetos e migrar automaticamente para a classe Glacier.

<img width="1212" height="520" alt="image" src="https://github.com/user-attachments/assets/83deeddd-bc61-4f0e-a42d-950d80f0dbd9" />

## AMI
 No Amazon EC2 uma AMI (Amazon Machine Image) é uma imagem de máquina virtual pré-configurada, que inclui as informações necessárias para criar uma nova istância, com o sistema operacional, o servidor de aplicações e as apliações. Para criar esta cópia, não é necessáario fazer a paralisação da instância a ser copiada e, além disso, a própria Amazon oferece diversas AMIs públicas que podem ser utilizadas de base. Isso facilita a replicação do ambiente, a AMI fornece as informações necessárias para iniciar uma instância, como o volume do dispositivo raiz e as permissões de inicialização. Existem diferentes tipos de AMI, incluindo Amazon Linux e Windows, escolhe-se uma AMI com base nos requisitos da aplicação e do sistema. Entender as AMIs é crucial para gerenciar e implementar as instâncias EC2 de forma eficiente, consistente e reproduzível.

## Snapshot EBS
 Os Snapshots são muito utilizados pela equipe de infraestrutura para a realização de backups do armazenamento, tanto por segurança quanto para replicar ele em outros ambientes. Ele é um serviço nativo da AWS que faz uma "foto" dos volumes do EBS com uma frequência configurada. É importante que esse instantâneo esteja armazenado em uma matriz diferente do EBS. Para operação de DR(Recuperação de Desastres) estes dados podem ser armazenados em um região remota e também é possível otimizar o armazenamento em SSD para operações de leitura e gravação com uso intensivo de I/O. Os snapshots possuem diferentes valores para diferentes regiões.

 ## Qual a diferença de uma AMI e de um Snapshot?
  O AMI é uma imagem do servidor inteiro, incluindo todos os volumes EBS anexados. Já o Snapshot é uma cópia pontual de um determinado volume, é possível fazer um snapshot dos volumes em EBS e armazena-los em S3.
  
  <img width="966" height="586" alt="image" src="https://github.com/user-attachments/assets/03e09982-984c-4110-bb90-18ac66b99a48" />

## Arquitetura com DRAWIO
É possível utilizar a ferramente Drawio para desenhar e planejar a arquitetura a ser utilizada, conforme exemplo feito em aula.

<img width="698" height="802" alt="Desafio" src="https://github.com/user-attachments/assets/19c2b19e-1349-4f25-bb34-9bb2a3d4f79e" />
