
1) Abra o console, navegue até um diretório da sua escolha e digite:

_$ vagrant init ubuntu/trusty64_

2) Abra o arquivo Vagrantfile gerado e acrescente a linha:

```
config.vm.network :forwarded_port, guest: 5432, host: 5433
```

3) Crie o arquivo _configure.sh_ com o seguinte conteúdo:

```shell
#!/usr/bin/env bash

cd /vagrant

echo "Selecione o SO hospedeiro:  1-Linux / 2-Windows"

# Download do Eclipse
n=0
while [ $n != 1 ] && [ $n != 2 ] 
do
    read n
    case $n in
        1) wget -O eclipse.tar.gz http://eclipse.c3sl.ufpr.br/technology/epp/downloads/release/luna/SR2/eclipse-jee-luna-SR2-linux-gtk-x86_64.tar.gz; 
           tar -xvzf eclipse.tar.gz; 
           rm eclipse.tar.gz;;
        2) wget -O eclipse.zip http://eclipse.c3sl.ufpr.br/technology/epp/downloads/release/luna/SR2/eclipse-jee-luna-SR2-win32-x86_64.zip; 
           sudo apt-get install -y unzip; 
           unzip eclipse.zip;
           rm eclipse.zip;;
        *) echo "Opção inválida";;
    esac
done

# Instalação e configuração do JDK
sudo apt-get install -y python-software-properties
sudo add-apt-repository ppa:webupd8team/java
sudo apt-get update
sudo apt-get install -y oracle-java7-installer

# Instalação e configuração do JBoss
wget -O jboss-as-7.1.1.Final.tar.gz http://download.jboss.org/jbossas/7.1/jboss-as-7.1.1.Final/jboss-as-7.1.1.Final.tar.gz
tar -xvzf jboss-as-7.1.1.Final.tar.gz
rm jboss-as-7.1.1.Final.tar.gz
wget -O postgresql.jar https://jdbc.postgresql.org/download/postgresql-9.4-1205.jdbc4.jar
mv postgresql.jar jboss-as-7.1.1.Final/standalone/deployments

# Instalação e configuração do PostgreSQL
sudo apt-get install -q -y postgresql
sudo -u postgres psql -c "ALTER USER postgres WITH PASSWORD 'postgres';"
POSTGRESQL_CONF="/etc/postgresql/9.3/main/postgresql.conf"
sudo chmod 777 $POSTGRESQL_CONF
sudo sed -i "59s/.*/listen_addresses = '*'/" $POSTGRESQL_CONF
PG_HBA_CONF="/etc/postgresql/9.3/main/pg_hba.conf"
sudo chmod 777 $PG_HBA_CONF
sudo sed -i "85s/.*/local all postgres trust/" $PG_HBA_CONF
sudo echo "host all all all password" >> $PG_HBA_CONF
sudo /etc/init.d/postgresql restart

# Configuração do projeto
sudo apt-get install -y git
mkdir workspace
cd workspace
git clone https://github.com/ericknilsen/SAD.git
mkdir /vagrant/workspace/SAD/SAD_EAR/EarContent

psql -U postgres -c "CREATE DATABASE sad WITH OWNER postgres"
pg_restore -i -h localhost -p 5432 -U postgres -d sad -v "/vagrant/workspace/SAD/dados/sad_bkp"

/vagrant/jboss-as-7.1.1.Final/bin/add-user.sh 'admin' 'sad'
/vagrant/jboss-as-7.1.1.Final/bin/add-user.sh -a 'user' 'sad'
```

4) Carregue a máquina:

_$ vagrant up_

5) Após o carregamento da máquina, acesse-a via ssh:

_$ vagrant ssh_

6) Execute o script para configuração da máquina:

_$ sh /vagrant/configure.sh_

7) Instale o PgAdmin3 no SO do hospedeiro:

$ sudo apt-get install pgadmin3

8) Teste a conexão com o banco de dados:

![](https://github.com/ericknilsen/aulas/blob/master/manuais/vagrant/vagrant01.png)

9) Abra o eclipse e escolha um workspace

10) Adicione um novo servidor

![](https://github.com/ericknilsen/aulas/blob/master/manuais/vagrant/vagrant02.png)

![](https://github.com/ericknilsen/aulas/blob/master/manuais/vagrant/vagrant03.png)

11) Indique os diretórios do JBoss e do JDK:

11.1) Adicione um novo JDK

![](https://github.com/ericknilsen/aulas/blob/master/manuais/vagrant/vagrant04.png)

11.2) Selecione o tipo _Standard VM_

![](https://github.com/ericknilsen/aulas/blob/master/manuais/vagrant/vagrant05.png)

![](https://github.com/ericknilsen/aulas/blob/master/manuais/vagrant/vagrant06.png)

11.3) Indique o diretório do JDK contido no diretório compartilhado do vagrant

![](https://github.com/ericknilsen/aulas/blob/master/manuais/vagrant/vagrant07.png)

![](https://github.com/ericknilsen/aulas/blob/master/manuais/vagrant/vagrant08.png)

12) Teste o servidor: [http://localhost:8080](http://localhost:8080)
