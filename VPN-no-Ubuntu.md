1. Instale o suporte a VPNs Cisco instalando o pacote open-source **OpenConnect**:

        sudo apt-get install openconnect network-manager-openconnect network-manager-openconnect-gnome openvpn

2. Abra o gerenciador de conexões de rede e configurar conforme abaixo:

    |Propriedade|Valor|
    |------------------|-------------|
    |Name|`VPN TKE`|
    |Gateway|`webvpn.thyssenkruppelevadores.com.br`|
    

3. Conecte através  do menu de status da tua interface gráfica. Será necessário informar seu nome de usuário e senha da VPN, que podem ser salvos para as próximas conexões.

Prontinho! É só isso! :)