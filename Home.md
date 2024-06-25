<div align="center">
	<br>
		<img src="https://github.com/alissone/windows-server/blob/main/icons/logo_ifma.png?raw=true" width="200" alt="IFMA">
	</a>
	<br>
</div>

<div align="center">
	<br>
		<img src="https://github.com/alissone/ubuntu-server/blob/main/header.svg" width="800" height="160">
	</a>
	<br>
</div>

## Inicio

Primeiro, iremos fazer login no sistema

![VirtualBox_UbuntuServer2024_17_06_2024_16_20_26](https://github.com/alissone/ubuntu-server/assets/6274136/10cff73d-ed78-4100-9cc8-e2e7b5832b94)

Depois, instalaremos nosso editor preferido

![VirtualBox_UbuntuServer2024_17_06_2024_16_21_29](https://github.com/alissone/ubuntu-server/assets/6274136/05931b81-c000-43a7-ae13-ce2f4a45916d)

![VirtualBox_UbuntuServer2024_17_06_2024_16_21_58](https://github.com/alissone/ubuntu-server/assets/6274136/f5bb4533-55b8-400d-a064-644a780667fb)

## Configurando o Apache

> [!TIP]
> Apache é um software de servidor web de código aberto popular que permite aos usuários hospedar sites e atender solicitações HTTP. É um dos servidores web mais utilizados no mundo, conhecido por sua estabilidade, escalabilidade e opções de personalização.

Iremos realizar a instalação com o comando `sudo apt install apache2 apache2-doc`

![VirtualBox_UbuntuServer2024_17_06_2024_16_24_06](https://github.com/alissone/ubuntu-server/assets/6274136/ee5f0a6c-2ad0-406e-8b9e-5977f4193f21)

![VirtualBox_UbuntuServer2024_17_06_2024_16_24_11](https://github.com/alissone/ubuntu-server/assets/6274136/1f8da84b-a6fa-4d30-9ddd-ea1ca5334bce)


## Configurando o servidor FTP

> [!TIP]
> FTP (File Transfer Protocol) é um protocolo de rede padrão usado para transferir arquivos pela Internet. Em um ambiente Linux, um servidor FTP pode ser configurado para permitir que os usuários carreguem, baixem ou gerenciem arquivos em uma máquina remota, geralmente usando ferramentas de linha de comando como ftp ou sftp.

Vamos instalar o proftpd com o comando `sudo apt install proftpd`

![VirtualBox_UbuntuServer2024_17_06_2024_18_05_55](https://github.com/alissone/ubuntu-server/assets/6274136/7b166351-8a6d-4bc7-bd7a-e950e68ab260)

![VirtualBox_UbuntuServer2024_17_06_2024_20_26_29](https://github.com/alissone/ubuntu-server/assets/6274136/f56cc1d6-fd13-4dd4-83f3-9f89acde4981)

Edite o arquivo `/etc/proftpd/proftpd.conf`

![VirtualBox_UbuntuServer2024_17_06_2024_20_27_29](https://github.com/alissone/ubuntu-server/assets/6274136/a97ddf0b-aeeb-4ca7-b488-964377b9bbf8)
![VirtualBox_UbuntuServer2024_17_06_2024_20_27_57](https://github.com/alissone/ubuntu-server/assets/6274136/c378cb89-8c12-488b-aa17-4444cbdf2386)

Modifique o arquivo conforme a imagem abaixo

![VirtualBox_UbuntuServer2024_17_06_2024_21_02_39](https://github.com/alissone/ubuntu-server/assets/6274136/55a54a11-f1c0-4995-ab17-46af8d623fb1)
![VirtualBox_UbuntuServer2024_17_06_2024_21_14_41](https://github.com/alissone/ubuntu-server/assets/6274136/200e3024-2bbe-4ee7-97d7-49113d540400)

Reinicie o servico
![VirtualBox_UbuntuServer2024_17_06_2024_21_02_39](https://github.com/alissone/ubuntu-server/blob/main/VirtualBox_UbuntuServer2024_17_06_2024_21_16_05.png?raw=true)


Adicione um usuario

![VirtualBox_UbuntuServer2024_17_06_2024_20_27_57](https://raw.githubusercontent.com/alissone/ubuntu-server/main/VirtualBox_UbuntuServer2024_17_06_2024_21_38_21.png)

De permissoes ao usuario de escrita e reincie o servico

![VirtualBox_UbuntuServer2024_17_06_2024_20_27_57](https://github.com/alissone/ubuntu-server/assets/6274136/d1da73f4-11ac-426c-a613-cf2de6fba4e3)

![VirtualBox_UbuntuServer2024_17_06_2024_20_27_57](https://github.com/alissone/ubuntu-server/assets/6274136/6b6a4eac-c76e-4d0e-b26b-8bef6c30634b)

## Configurando o Samba

> [!TIP]
> Samba é uma implementação de código aberto do protocolo SMB/CIFS, que permite o compartilhamento de arquivos entre sistemas Linux e Windows. Ele permite que os usuários acessem pastas e impressoras compartilhadas em uma máquina Linux a partir de computadores Windows e vice-versa, tornando-o uma ferramenta crucial para comunicação entre plataformas.

![VirtualBox_UbuntuServer2024_17_06_2024_20_27_57](https://github.com/alissone/ubuntu-server/assets/6274136/aa36fc7b-450a-41b1-ba77-eaefb51e3ac0)

## Configurando DHCP 


> [!TIP]
> DHCP (Dynamic Host Configuration Protocol) é um protocolo que atribui endereços IP e outras configurações de rede a dispositivos em uma rede. O pacote isc-dhcp-server fornece uma implementação de servidor DHCP para sistemas Linux, que pode ser usado para gerenciar a alocação de endereços IP e tempos de concessão para dispositivos conectados.



## Configurando DNS

> [!TIP]
> DNS (Domain Name System) é uma infraestrutura crítica da Internet que traduz nomes de domínio legíveis por humanos em endereços IP. O pacote bind9 fornece uma implementação de servidor DNS para sistemas Linux, permitindo aos usuários configurar servidores de nomes personalizados, arquivos de zona e mecanismos de cache para pesquisas e resolução eficientes de nomes de domínio.

## Configurando o Squid

> [!TIP]
> Squid é um servidor de cache proxy da web de código aberto que acelera e otimiza o tráfego HTTP, armazenando páginas da web acessadas com frequência em um cache. Isso pode melhorar o desempenho, reduzir a carga da rede e fornecer recursos como filtragem de conteúdo e reescrita de URL.

<img width="1600" src="https://github.com/alissone/ubuntu-server/blob/main/VirtualBox_UbuntuServer2024_17_06_2024_22_40_51.png?raw=true">
<img width="1600" src="https://github.com/alissone/ubuntu-server/blob/main/VirtualBox_UbuntuServer2024_17_06_2024_22_40_51.png?raw=true">
<img width="1600" src="https://github.com/alissone/ubuntu-server/blob/main/VirtualBox_UbuntuServer2024_17_06_2024_22_42_55.png?raw=true">
<img width="1600" src="https://github.com/alissone/ubuntu-server/blob/main/VirtualBox_UbuntuServer2024_17_06_2024_22_46_19.png?raw=true">
<img width="1600" src="https://github.com/alissone/ubuntu-server/blob/main/VirtualBox_UbuntuServer2024_17_06_2024_22_53_27.png?raw=true">
<img width="1600" src="https://github.com/alissone/ubuntu-server/blob/main/VirtualBox_UbuntuServer2024_17_06_2024_22_56_42.png?raw=true">
<img width="1600" src="https://github.com/alissone/ubuntu-server/blob/main/VirtualBox_UbuntuServer2024_17_06_2024_23_04_12.png?raw=true">
<img width="1600" src="https://github.com/alissone/ubuntu-server/blob/main/VirtualBox_UbuntuServer2024_17_06_2024_23_04_36.png?raw=true">
<img width="1600" src="https://github.com/alissone/ubuntu-server/blob/main/VirtualBox_UbuntuServer2024_17_06_2024_23_09_51.png?raw=true">
<img width="1600" src="https://github.com/alissone/ubuntu-server/blob/main/VirtualBox_UbuntuServer2024_17_06_2024_23_12_13.png?raw=true">
<img width="1600" src="https://github.com/alissone/ubuntu-server/blob/main/VirtualBox_UbuntuServer2024_17_06_2024_23_14_38.png?raw=true">
<img width="1600" src="https://github.com/alissone/ubuntu-server/blob/main/VirtualBox_UbuntuServer2024_17_06_2024_23_15_25.png?raw=true">
<img width="1600" src="https://github.com/alissone/ubuntu-server/blob/main/VirtualBox_UbuntuServer2024_17_06_2024_23_17_16.png?raw=true">
<img width="1600" src="https://github.com/alissone/ubuntu-server/blob/main/VirtualBox_UbuntuServer2024_17_06_2024_23_17_44.png?raw=true">
<img width="1600" src="https://github.com/alissone/ubuntu-server/blob/main/VirtualBox_UbuntuServer2024_17_06_2024_23_18_24.png?raw=true">
<img width="1600" src="https://github.com/alissone/ubuntu-server/blob/main/VirtualBox_UbuntuServer2024_17_06_2024_23_19_37.png?raw=true">
<img width="1600" src="https://github.com/alissone/ubuntu-server/blob/main/VirtualBox_UbuntuServer2024_17_06_2024_23_21_45.png?raw=true">
<img width="1600" src="https://github.com/alissone/ubuntu-server/blob/main/VirtualBox_UbuntuServer2024_17_06_2024_23_26_48.png?raw=true">
<img width="1600" src="https://github.com/alissone/ubuntu-server/blob/main/VirtualBox_UbuntuServer2024_17_06_2024_23_29_25.png?raw=true">
<img width="1600" src="https://github.com/alissone/ubuntu-server/blob/main/VirtualBox_UbuntuServer2024_17_06_2024_23_30_55.png?raw=true">