# Passos para instalar o Citrix Receiver no Ubuntu

1. Fazer o download do Debian Package (Full Package) adequado (x86 ou x64) em https://www.citrix.com/downloads/citrix-receiver/linux/receiver-for-linux-latest.html

2. Abrir um terminal

3. Rodar o comando `dpkg --print-foreign-architectures`. Se aparecer `i386` no output, pule para o passo 5. Caso contrário, vá para o passo 4.

4. Rode os comandos `sudo dpkg --add-architecture i386` seguido de `sudo apt-get update`

5. Posicione-se no diretório do download e rode o comando `sudo dpkg -i NOME_DO_PACOTE.deb`

6. Resolva dependências de pacotes rodando `sudo apt --fix-broken install`

7. Faça o download do certificado necessário para o SSL em `http://www.tbs-x509.com/USERTrustRSACertificationAuthority.crt`

8. Copie esse arquivo para `/usr/local/share/ca-certificates` com o comando `sudo cp USERTrustRSACertificationAuthority.crt /usr/local/share/ca-certificates` e em sequência rode `sudo update-ca-certificates`

9. Copie o mesmo certificado para `/opt/Citrix/ICAClient/keystore/cacerts` usando `sudo cp 
USERTrustRSACertificationAuthority.crt /opt/Citrix/ICAClient/keystore/cacerts`

10. Acesse https://app.thyssenkruppelevadores.com.br/vpn/index.html, faça login e acesse.

Fontes: http://docs.citrix.com/en-us/receiver/linux/13-1/linux-install.html?_ga=2.115800134.1516937054.1494353044-2066277978.1494352131, https://www.tbs-certificates.co.uk/FAQ/en/racine-USERTrustRSACertificationAuthority.html, https://askubuntu.com/questions/746342/ubuntu-15-10-citrix-receiver-ssl-error-61