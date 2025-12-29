# IP, IPV4 e IPV6
O Protocolo de Internet (IP) e um conjunto de regras que governam como os dados sao enviados e recebidos na internet. Ele e responsavel por enderecar e encaminhar os pacotes de dados entre dispositivos em redes diferentes. Existem duas versoes principais do IP: IPv4 e IPv6.

O protocolo IP funciona na camada de rede (camada 3) do modelo OSI (Open Systems Interconnection) e utiliza enderecos IP para identificar dispositivos unicos em uma rede. Esses enderecos sao compostos por uma serie de numeros separados por pontos (no caso do IPv4) ou por dois pontos (no caso do IPv6).

## IPv4
O IPv4 (Internet Protocol version 4) e a quarta versao do Protocolo de Internet e utiliza enderecos de 32 bits, permitindo aproximadamente 4,3 bilhoes de enderecos unicos. O IPv4 e amplamente utilizado na internet, mas a crescente demanda por enderecos IP levou ao esgotamento dos enderecos disponíveis.

## IPv6
O IPv6 (Internet Protocol version 6) e a sexta versao do Protocolo de Internet e utiliza enderecos de 128 bits, permitindo um numero praticamente ilimitado de enderecos unicos. O IPv6 foi desenvolvido para resolver o problema de esgotamento do IPv4 e oferece melhorias em termos de seguranca, eficiencia e configuracao automatica.

### Funcionalidades do IP
- Enderecamento: Atribui enderecos IP unicos a dispositivos em uma rede.
- Fragmentacao e reassemblagem: Divide pacotes grandes em fragmentos menores para transmissao e os reagrupa no destino.
- Roteamento: Determina o melhor caminho para os pacotes de dados atravessarem a rede.
- Controle de erros: Verifica a integridade dos dados transmitidos e solicita retransmissoes se necessario.

### Diferencas entre IPv4 e IPv6
| Caracteristica        | IPv4                          | IPv6                           |
|----------------------|-------------------------------|--------------------------------|
| Tamanho do endereco  | 32 bits                       | 128 bits                       |
| Formato do endereco  | Numeros decimais separados por pontos (ex: 192.168.0.1) | Numeros hexadecimais separados por dois pontos (ex: 2001:0db8:85a3:0000:0000:8a2e:0370:7334) |
| Numero de enderecos  | Aproximadamente 4,3 bilhoes    | Praticamente ilimitado         |
| Configuracao         | Manual ou DHCP                 | Autoconfiguracao (SLAAC) e DHCPv6 |
| Seguranca            | Opcional (IPsec)               | Integrado (IPsec)               |
| Fragmentacao         | Realizada por roteadores       | Realizada apenas pelo remetente  |

### O que e um NAT?
NAT (Network Address Translation) e uma tecnica utilizada para modificar enderecos IP em pacotes de dados enquanto eles atravessam um roteador ou firewall. O NAT permite que varios dispositivos em uma rede local compartilhem um unico endereco IP publico para acessar a internet. Isso ajuda a conservar enderecos IP e aumentar a seguranca, pois os dispositivos internos nao sao diretamente acessiveis a partir da internet.

O NAT funciona substituindo o endereco IP de origem dos pacotes de dados com o endereco IP publico do roteador quando os dados saem da rede local. Quando os pacotes retornam, o roteador reverte o processo, substituindo o endereco IP publico pelo endereco IP interno apropriado.

```mermaid
flowchart LR
    subgraph Rede Interna
        A[Dispositivo A<br>IP: 192.168.0.2]
        B[Dispositivo B<br>IP: 192.168.0.3]
    end
    subgraph Roteador NAT
        NAT[NAT<br>IP Interno: 192.168.0.1<br>IP Publico: 203.0.113.1]
    end
    subgraph Rede Externa
        C[Servidor C<br>IP: 198.51.100.10]
    end

    A -- Pacote: Origem 192.168.0.2 --> NAT
    NAT -- NAT substitui origem para 203.0.113.1 --> C
    C -- Resposta para 203.0.113.1 --> NAT
    NAT -- NAT reverte destino para 192.168.0.2 --> A
```

Outros beneficios do NAT incluem:
- Conservacao de enderecos IP: Permite que varios dispositivos compartilhem um unico endereco IP publico.
- Aumento da seguranca: Dispositivos internos nao sao diretamente acessiveis a partir da internet.
- Flexibilidade na gerencia de redes: Facilita a reconfiguracao de redes internas sem afetar a conectividade externa.
- Compatibilidade com IPv4: Permite que redes IPv4 continuem a funcionar mesmo com a escassez de enderecos IP.
- Suporte a redes privadas: Facilita a implementacao de redes privadas internas.

### Caso de uso: NAT Gateway na AWS

Um caso comum de utilizacao de NAT Gateway na AWS ocorre quando voce deseja que instancias em uma subnet privada possam acessar a internet para baixar atualizacoes ou enviar dados, mas sem permitir conexoes de entrada vindas da internet.

**Exemplo de arquitetura:**
- Uma VPC com duas subnets: uma publica e uma privada.
- O NAT Gateway e criado na subnet publica e associado a um Elastic IP.
- Instancias EC2 na subnet privada configuram o NAT Gateway como gateway padrao para trafego de internet.

**Fluxo de comunicacao:**
1. Uma instancia EC2 na subnet privada faz uma requisicao para a internet (ex: baixar um pacote).
2. O trafego e roteado para o NAT Gateway na subnet publica.
3. O NAT Gateway substitui o IP de origem pelo Elastic IP publico e encaminha o trafego para a internet.
4. As respostas retornam ao NAT Gateway, que reverte o IP de destino para o IP privado da instancia EC2.

**Beneficios:**
- Mantem as instancias privadas protegidas de acessos externos.
- Permite atualizacoes e comunicacao outbound segura.
- Facilita a conformidade com requisitos de seguranca.

```mermaid
flowchart LR
    subgraph Subnet Privada
        EC2[EC2<br>IP Privado]
    end
    subgraph Subnet Publica
        NATGW[NAT Gateway<br>Elastic IP]
    end
    subgraph Internet
        WWW[Servicos Externos]
    end

    EC2 -- Requisicao --> NATGW
    NATGW -- Trafego outbound --> WWW
    WWW -- Resposta --> NATGW
    NATGW -- Resposta --> EC2
```

### Conclusao
O Protocolo de Internet e essencial para o funcionamento da internet, permitindo a comunicacao entre dispositivos em redes diferentes. Com a crescente demanda por enderecos IP, a transicao do IPv4 para o IPv6 e fundamental para garantir a continuidade e a expansao da conectividade global.