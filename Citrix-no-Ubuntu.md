## Passos para instalar o Citrix Receiver no Ubuntu

## Fazer o download do pacote
- Faça o download do _Debian Package (Full Package)_ adequado para a sua arquitetura (x86 ou x64) em https://www.citrix.com/downloads/citrix-receiver/linux/receiver-for-linux-latest.html

## Preparação
- Execute `dpkg --print-foreign-architectures`; se aparecer `i386` no output, pule para o passo "Instalar o pacote"
- Execute `sudo dpkg --add-architecture i386` e após `sudo apt-get update`

## Instalar o pacote
- Posicione-se no diretório do download
- Execute `sudo dpkg -i NOME_DO_PACOTE.deb`
- Execute `sudo apt --fix-broken install` para resolver dependências

## Instalar o certificado
- Faça o download do certificado necessário para o SSL em `http://www.tbs-x509.com/USERTrustRSACertificationAuthority.crt`
- Execute `sudo cp USERTrustRSACertificationAuthority.crt /usr/local/share/ca-certificates`
- Execute `sudo update-ca-certificates`
- Execute `sudo cp 
USERTrustRSACertificationAuthority.crt /opt/Citrix/ICAClient/keystore/cacerts`

## Testar
- Acesse https://app.thyssenkruppelevadores.com.br/vpn/index.html, faça login e acesse.




_Fontes:_ http://docs.citrix.com/en-us/receiver/linux/13-1/linux-install.html?_ga=2.115800134.1516937054.1494353044-2066277978.1494352131, https://www.tbs-certificates.co.uk/FAQ/en/racine-USERTrustRSACertificationAuthority.html, https://askubuntu.com/questions/746342/ubuntu-15-10-citrix-receiver-ssl-error-61