# Introducao a protocolos de rede

## O que e um protocolo de rede?
Um protocolo de rede e um conjunto de regras e convenções que permitem a comunicacao entre dispositivos em uma rede. Esses protocolos definem como os dados e transmitidos, formatados e processados, garantindo que dispositivos diferentes possam se entender e trabalhar juntos de forma eficaz. Exemplos de protocolos de rede incluem o HTTP (Hypertext Transfer Protocol), que e usado para transferir paginas da web, e o TCP/IP (Transmission Control Protocol/Internet Protocol), que e a base da comunicacao na internet.

## Importancia dos protocolos de rede
Os protocolos de rede sao essenciais para o funcionamento das redes de computadores, pois eles:
- Garantem a interoperabilidade entre dispositivos de diferentes fabricantes.
- Facilitam a comunicacao eficiente e segura.
- Permitem a escalabilidade das redes, permitindo que novos dispositivos sejam adicionados facilmente.
- Ajudam na gerencia e manutencao das redes, fornecendo mecanismos para monitoramento e diagnostico de problemas.

## Tipos comuns de protocolos de rede
Existem varios tipos de protocolos de rede, cada um com suas proprias funcoes e caracteristicas. Alguns dos mais comuns incluem:
- **HTTP/HTTPS**: Usados para a transferencia de paginas da web.
- **FTP (File Transfer Protocol)**: Usado para a transferencia de arquivos entre computadores.
- **SMTP (Simple Mail Transfer Protocol)**: Usado para o envio de emails.
- **TCP/IP**: Conjunto de protocolos que formam a base da comunicacao na internet.
- **DNS (Domain Name System)**: Usado para traduzir nomes de dominio em enderecos IP.
- **DHCP (Dynamic Host Configuration Protocol)**: Usado para atribuir enderecos IP automaticamente aos dispositivos em uma rede.
- **UDP (User Datagram Protocol)**: Protocolo de comunicacao que permite a transmissao de dados sem estabelecer uma conexao previa, ideal para aplicacoes que requerem baixa latencia.
- **ICMP (Internet Control Message Protocol)**: Usado para enviar mensagens de controle e diagnostico na rede, como o comando "ping".
- **SSL/TLS (Secure Sockets Layer/Transport Layer Security)**: Protocolos usados para garantir a seguranca na comunicacao entre dispositivos, especialmente em transacoes online.
- **VoIP (Voice over Internet Protocol)**: Usado para transmitir voz e outros tipos de comunicacao multimidia pela internet.
- **SNMP (Simple Network Management Protocol)**: Usado para gerenciar e monitorar dispositivos de rede.
- **ARP (Address Resolution Protocol)**: Usado para mapear enderecos IP para enderecos MAC em redes locais.
- **NTP (Network Time Protocol)**: Usado para sincronizar os relogios dos dispositivos em uma rede.

---

# A camada OSI e os protocolos de rede
Os protocolos de rede podem ser classificados de acordo com o modelo OSI (Open Systems Interconnection), que divide a comunicacao em sete camadas distintas:

1. **Camada Fisica**: Responsavel pela transmissao fisica dos dados, incluindo cabos, conectores e sinais eletricos.
2. **Camada de Enlace de Dados**: Responsavel pela transferencia de dados entre dispositivos na mesma rede local, incluindo controle de acesso ao meio e deteccao de erros.
3. **Camada de Rede**: Responsavel pelo roteamento dos dados entre diferentes redes, incluindo o enderecamento IP.
4. **Camada de Transporte**: Responsavel pela entrega confiavel dos dados entre dispositivos, incluindo controle de fluxo e correccao de erros.
5. **Camada de Sessao**: Responsavel pelo estabelecimento, manutencao e encerramento de sessoes de comunicacao entre dispositivos.
6. **Camada de Apresentacao**: Responsavel pela formatacao e codificacao dos dados, garantindo que sejam compreensiveis pelos dispositivos receptores.
7. **Camada de Aplicacao**: Responsavel por fornecer servicos de rede diretamente aos aplicativos dos usuarios, como navegadores web e clientes de email.

![alt text](image-1.png)

Cada camada do modelo OSI utiliza protocolos especificos para realizar suas funcoes, permitindo uma comunicacao estruturada e eficiente entre dispositivos em uma rede.

## Camada 1: Fisica
Protocolos comuns: Ethernet (padrao fisico), USB, Bluetooth.

- Componentes de Hardware Cabos, conectores, repetidores.
- Recepcao de dados brutos nao tratados e sua transmissao fisica.
- Dispositivos paupaveis.
- Meios de entrada e saida de rede.
- Especificacoes eletricas e mecanicas.
- Especificacoes eletronicas e de sinalizacao.
- Especificacoes mecanicas.

### Funcao Principal
Transmissao e recepcao de bits brutos através de um meio fisico.

## Camada 2: Enlace de Dados
Protocolos comuns: Ethernet (IEEE 802.3), Wi-Fi (IEEE 802.11), PPP (Point-to-Point Protocol).

- Controle de acesso ao meio: Determina como os dispositivos compartilham o meio fisico.
- Detecao e correcao de erros: Garante a integridade dos dados transmitidos.
- Endereçamento MAC: Identifica de forma univoca os dispositivos em uma rede local.
- Framing: Agrupa os dados em quadros para transmissao.

## MAC Address
Um endereco MAC (Media Access Control) e um identificador unico atribuido a cada interface de rede para comunicacao na camada de enlace de dados. Ele e usado para identificar dispositivos em uma rede (NIC) local e garantir que os dados sejam entregues ao destinatario correto.

Trabalha ao lado do endereco IP, que e usado na camada de rede para roteamento entre redes diferentes. Enquanto o endereco IP pode mudar dependendo da rede em que o dispositivo esta conectado, o endereco MAC e fixo e atribuido pelo fabricante do hardware.

Exemplo de endereco MAC: 00:1A:2B:3C:4D:5E

### Funcao Principal
Fornecer uma comunicacao confiavel entre dispositivos na mesma rede local.

## Camada 3: Rede

Protocolos comuns: **IPv4**, **IPv6** (Internet Protocol), **ARP** (Address Resolution Protocol), **ICMP** (Internet Control Message Protocol), **OSPF** (Open Shortest Path First), **BGP** (Border Gateway Protocol).

- **IPv4/IPv6**: São os protocolos principais para endereçamento e roteamento de pacotes na rede. O IPv4 utiliza endereços de 32 bits, enquanto o IPv6 utiliza endereços de 128 bits, permitindo um número muito maior de dispositivos conectados.
- **ARP**: Responsável por mapear endereços IP para endereços MAC em redes locais, permitindo que os dispositivos encontrem uns aos outros fisicamente na rede.
- **ICMP**: Usado para enviar mensagens de controle e diagnóstico, como o comando "ping" para testar a conectividade entre dispositivos.
- **OSPF**: Protocolo de roteamento interno utilizado para determinar o melhor caminho para os dados dentro de grandes redes organizacionais.
- **BGP**: Protocolo de roteamento externo, fundamental para o funcionamento da Internet, pois permite a troca de informações de roteamento entre diferentes sistemas autônomos (redes independentes).

Esses protocolos trabalham juntos para garantir que os dados sejam encaminhados corretamente entre diferentes redes, identificando dispositivos, diagnosticando problemas e escolhendo rotas eficientes para o tráfego de rede.

- Roteamento: Determina o melhor caminho para os dados entre redes.
- Endereçamento IP: Identifica de forma univoca os dispositivos em uma rede, associa enderecos IP a enderecos MAC usando ARP (Address Resolution Protocol)
- Fragmentação: Divide pacotes grandes em partes menores para transmissao.
- Encaminhamento de pacotes: Direciona os pacotes para o destino correto atraves de roteadores.
- Controle de congestionamento: Gerencia o trafego de rede para evitar sobrecarga.

### CIDR
CIDR (Classless Inter-Domain Routing) e um metodo de alocacao de enderecos IP e roteamento que substitui o sistema tradicional de classes de enderecos IP (A, B, C). Ele permite uma atribuicao mais flexivel e eficiente de enderecos IP, ajudando a reduzir o desperdicio de enderecos e melhorar a escalabilidade da internet.

- Permite a agregacao de rotas, reduzindo o tamanho das tabelas de roteamento.
- Utiliza notacao de barra (/) para indicar o tamanho do prefixo da rede, facilitando a representacao de sub-redes.
- Melhora a eficiencia no uso de enderecos IP, permitindo que redes de tamanhos variados sejam criadas conforme a necessidade.

### ARP (Address Resolution Protocol)
O ARP (Address Resolution Protocol) e um protocolo usado para mapear enderecos IP para enderecos MAC em redes locais. Quando um dispositivo deseja se comunicar com outro dispositivo na mesma rede, ele usa o ARP para descobrir o endereco MAC correspondente ao endereco IP do destinatario.

- O dispositivo envia uma requisicao ARP em broadcast para todos os dispositivos na rede, perguntando "Quem tem este endereco IP?".
- O dispositivo com o endereco IP correspondente responde com seu endereco MAC.
- O dispositivo remetente armazena essa informacao em sua tabela ARP para futuras comunicacoes.

### O que e um broadcast?
Um broadcast e uma mensagem enviada para todos os dispositivos em uma rede local. No contexto do ARP, o broadcast e usado para enviar a requisicao ARP para todos os dispositivos, permitindo que o destinatario responda com seu endereco MAC.

### ARP Reply
A resposta ARP e enviada pelo dispositivo que possui o endereco IP solicitado, fornecendo seu endereco MAC ao remetente.

### ARP Cache
O ARP Cache e uma tabela armazenada em cada dispositivo que mapeia enderecos IP para enderecos MAC. Isso permite que o dispositivo acesse rapidamente os enderecos MAC conhecidos sem precisar enviar uma requisicao ARP toda vez que deseja se comunicar com outro dispositivo.

```mermaid
flowchart TD
    A[Host A<br>IP: 192.168.1.2<br>MAC: AA:AA:AA:AA:AA:AA]
    B[Host B<br>IP: 192.168.1.3<br>MAC: BB:BB:BB:BB:BB:BB]
    C[Host C<br>IP: 192.168.1.4<br>MAC: CC:CC:CC:CC:CC:CC]

    A1[Host A quer enviar dados para Host B<br>mas não conhece o MAC de B]
    A2[Host A envia ARP Request<br> Quem tem 192.168.1.3? <br>Broadcast para todos]
    B1[Host B recebe ARP Request<br>Reconhece seu IP]
    C1[Host C recebe ARP Request<br>Ignora, pois IP não é dele]
    B2[Host B envia ARP Reply<br>Unicast para Host A<br>MAC de B: BB:BB:BB:BB:BB:BB]
    A3[Host A recebe ARP Reply<br>Atualiza ARP Cache]
    A4[Host A pode agora enviar dados diretamente para Host B<br>usando o MAC de B]

    A  --> A1
    A1 --> A2
    A2 --> B
    A2 --> C
    B  --> B1
    C  --> C1
    B1 --> B2
    B2 --> A3
    A3 --> A4
```

**Explicação:**
- Host A deseja se comunicar com Host B, mas não sabe o MAC de B.
- Host A envia uma requisição ARP em broadcast para toda a rede.
- Todos os hosts recebem, mas só B responde (unicast) com seu MAC.
- Host C ignora a requisição, pois o IP não é dele.
- Host A armazena o MAC de B e pode enviar dados diretamente.

### Funcao Principal
Gerenciar o endereçamento e o roteamento de pacotes entre redes diferentes.

## Camada 4: Transporte
Protocolos comuns: **TCP** (Transmission Control Protocol), **UDP** (User Datagram Protocol).

- **TCP**: Protocolo orientado a conexao que garante a entrega confiavel dos dados, utilizando mecanismos de controle de fluxo, controle de congestionamento e correccao de erros.
- **UDP**: Protocolo sem conexao que permite a transmissao de dados sem estabelecer uma conexao previa, ideal para aplicacoes que requerem baixa latencia, como streaming de video e jogos online.

A primeira camada que fornece comunicacao fim a fim entre dispositivos.

- Controle de fluxo: Garante que o remetente nao sobrecarregue o receptor com muitos dados de uma vez.
- Controle de congestionamento: Gerencia o trafego de rede para evitar sobrecarga.
- Segmentacao e reassemblagem: Divide os dados em segmentos menores para transmissao e os reagrupa no destino.
- Estabelecimento e encerramento de conexoes: Cria e encerra conexoes entre dispositivos.

### Funcao Principal
Fornecer uma entrega confiavel e ordenada dos dados entre dispositivos.

## Camada 5: Sessao
Protocolos comuns: **NetBIOS**, **RPC** (Remote Procedure Call), **PPTP** (Point-to-Point Tunneling Protocol), **SOCKS**, **SCP** (Secure Copy Protocol).

- Estabelecimento, manutencao e encerramento de sessoes de comunicacao entre dispositivos.
- Sincronizacao: Garante que os dados sejam transmitidos de forma ordenada.
- Controle de dialogo: Gerencia a troca de dados entre dispositivos, permitindo comunicacao bidirecional.

### Funcao Principal
Gerenciar sessoes de comunicacao entre dispositivos.

## Camada 6: Apresentacao
Protocolos comuns: **SSL/TLS** (Secure Sockets Layer/Transport Layer Security), **MIME** (Multipurpose Internet Mail Extensions), **JPEG**, **GIF**, **ASCII**, **EBCDIC**.

- Formatacao e codificacao dos dados, garantindo que sejam compreensiveis pelos dispositivos receptores.
- Criptografia: Protege os dados durante a transmissao.
- Compressao: Reduz o tamanho dos dados para transmissao mais eficiente.
- Conversao de formatos: Transforma os dados entre diferentes formatos, como texto, imagem e audio.
- Tradução de dados: Converte dados entre diferentes codificacoes, como ASCII e EBCDIC.

### Funcao Principal
Garantir que os dados sejam apresentados de forma correta e segura.

## Camada 7: Aplicacao
Protocolos comuns: **HTTP/HTTPS** (Hypertext Transfer Protocol/Secure), **FTP** (File Transfer Protocol), **SMTP** (Simple Mail Transfer Protocol), **POP3** (Post Office Protocol 3), **IMAP** (Internet Message Access Protocol), **DNS** (Domain Name System), **Telnet**, **SSH** (Secure Shell), **SNMP** (Simple Network Management Protocol), **RDP** (Remote Desktop Protocol).

- Fornecer servicos de rede diretamente aos aplicativos dos usuarios.
- Protocolos de aplicacao: Definem como os aplicativos interagem com a rede.
- Interfaces de usuario: Permitem que os usuarios acessem os servicos de rede.
- Servicos de rede: Incluem navegacao web, transferencia de arquivos, envio de emails, entre outros.

### Funcao Principal
Fornecer servicos de rede diretamente aos aplicativos dos usuarios.