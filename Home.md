# Integrando-o-zabbix-com-Downdetector
## PREPARANDO O AMBIENTE
Antes de iniciar, é imprescindível ter os seguintes pacotes instalados no mesmo ambiente do Zabbix:
```
Python 3
Beautiful Soup 4
Cloudscraper
Requests
OpenSSL 1.1.1
```
A maioria dos sistemas Linux pode satisfazer as dependências necessárias com os comandos abaixo:

```python
apt install python3-pip
pip3 install bs4
pip3 install requests
pip3 install cloudscraper
```
> [!NOTA]
> Pode ser necessário adicionar a palavra “sudo” antes de cada comando dependendo do seu sistema operacional.

> [!IMPORTANTE]
>Se algum comando acima usando o pip3 der o erro:

>Requirement already satisfied: requests in /usr/lib/python3/dist-packages (2.21.0)

É possível que você precise usar o comando "pip" especificando o diretório indicado por essa mensagem. Por exemplo, se você encontrar esse erro ao tentar instalar o pacote "requests", uma alternativa é utilizar o seguinte comando (lembre-se de ajustar o caminho que for mencionado na mensagem original).
```
pip3 install --target=/usr/lib/python3/dist-packages --upgrade requests
```
Se estiver enfrentando problemas com os comandos do pip, como a solicitação de PIP 3.5 ou uma versão superior, é recomendado executar os seguintes comandos antes de prosseguir. No entanto, se a instalação ocorreu sem problemas, ignore esta etapa e siga diretamente para a instalação do OpenSSL.
```
apt-get install xz-utils
wget https://www.python.org/ftp/python/3.5.0/Python-3.5.0rc3.tgz
tar -zxvf Python-3.5.0rc3.tgz
cd Python-3.5.0rc3
./configure
make
make test
make install

pip install --upgrade pip

pip install cloudscraper
pip install requests
pip install bs4
```
Se você já possui o pip instalado, pode utilizar o seguinte comando para instalar as dependências. Porém, se a instalação do pip foi bem-sucedida com os comandos mencionados anteriormente, não é necessário executar este passo adicional; ele está disponível apenas como uma medida em caso de erros.
```
pip install requirements.txt
```
Instalando o Open SSL 1.1.1
```
apt-get install wget vim
wget https://www.openssl.org/source/openssl-1.1.1a.tar.gz
tar -zxf openssl-1.1.1a.tar.gz && cd openssl-1.1.1a
./config
make
mv /usr/bin/openssl ~/tmp
make install
ln -s /usr/local/bin/openssl /usr/bin/openssl
ldconfig
```
> [!NOTA]
> Pode ser necessário executar o comando “apt install make gcc” antes de executar o comando “make“

Checando o Open SSL
```
openssl version
```
> [!NOTA]
> A saída deve ser algo como “OpenSSL 1.1.1a 20 Nov 2018“

###CONFIGURAÇÔES
Movendo os arquivos necessários
```
cd /tmp/
apt-get install unzip
wget https://github.com/remontti/downdetector_zbx_grafana/archive/refs/heads/master.zip
unzip master.zip
cd downdetector_zbx_grafana-master/
mv downdetectorDiscovery.py /usr/lib/zabbix/externalscripts
mv downdetectorlist.list /usr/lib/zabbix/externalscripts
mv downdetector.py /usr/lib/zabbix/externalscripts
chown zabbix. /usr/lib/zabbix/externalscripts/downdetector*
chmod a+x /usr/lib/zabbix/externalscripts/downdetector*.py
```
Os comandos anteriores foram destinados a mover os arquivos de script para o diretório do Zabbix. Agora é o momento de configurar o componente responsável por consultar diretamente o site do Downdetector. Para prosseguir, siga as instruções abaixo:
```
vim /usr/lib/zabbix/externalscripts/downdetectorlist.list
```
Agora, você deve editar as linhas relacionadas aos serviços que deseja monitorar. É necessário modificar somente o primeiro número, atribuindo o valor 0 para não realizar consulta e 1 para efetuar a consulta. Para fins de teste, vou utilizar os seguintes serviços: Algar, Sicoob, Whatsapp e Gmail.

O resultado ficará semelhante aos exemplos abaixo:


![Lista](https://github.com/Cleidijane/Integrando-o-zabbix-com-Downdetector/blob/main/imagens/list.png)

##Template



