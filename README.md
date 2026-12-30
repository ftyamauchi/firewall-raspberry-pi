# CyberWall: Firewall com Raspberry Pi

Gateway roteador e firewall de borda montado num Raspberry Pi 3B,
separando a rede interna da rede externa, com NAT, regras iptables e
auditoria de tráfego em tempo real.

Projeto da disciplina de Tópicos Especiais, Redes de Computadores,
IFMT Campus Cuiabá, sob orientação do Prof. Marilson Oliveira.
Autores: Fábio Yamauchi e Óliver Cristian.

> Nenhuma senha real neste repositório. Quem refizer cria as suas.

## Arquitetura

```
   Internet / rede externa
          |
      wlan0 (Wi-Fi, IP via DHCP)
   +---------------+
   | Raspberry Pi  |  ip_forward + NAT (MASQUERADE)
   |   3B          |  firewall stateful (iptables)
   +---------------+
      eth0 (cabo)
          |
   Rede privada 10.0.0.0/24
   Notebook Windows 10.0.0.2, gateway 10.0.0.1
```

O Pi recebe internet pelo Wi-Fi e entrega para o notebook pelo cabo.
Para fazer essa ponte:

- **ip_forward** ligado no kernel: o Linux passa a encaminhar pacotes
  entre as duas placas, virando roteador.
- **NAT com MASQUERADE:** o IP interno do Windows, 10.0.0.2, sai
  mascarado com o IP externo do Pi. A resposta volta para o Pi, que
  desfaz a tradução e entrega ao notebook.
- **Firewall stateful:** o iptables acompanha o estado das conexões
  com conntrack. Pacote de retorno de sessão já iniciada, ESTABLISHED
  e RELATED, passa. O que tenta entrar sem ter sido chamado é
  descartado em silêncio, com registro em log.

| Tabela / Chain | Regra | Função |
|---|---|---|
| filter / INPUT | Política DROP + LOG FW-DROP-IN | Descarta e registra conexões externas não solicitadas |
| filter / INPUT e FORWARD | conntrack ESTABLISHED, RELATED | Autoriza retorno de sessões iniciadas |
| filter / FORWARD | LOG CYBERWALL-OUT + ACCEPT | Libera e registra a saída da rede interna |
| filter / FORWARD | LOG FW-DROP-OUT + DROP TCP 80 | Bloqueia HTTP de saída no teste de contenção |
| nat / POSTROUTING | MASQUERADE na wlan0 | NAT dos pacotes internos |

## Monitoramento em tempo real

Script monitor em Python, executado com sudo no Pi, lê os logs do
iptables ao vivo e mostra horário, origem, destino, protocolo e porta
em colunas formatadas, com cor por tipo de evento:

- Verde, `CYBERWALL-OUT`: tráfego legítimo saindo da rede interna.
- Vermelho, `FW-DROP-IN`: tentativa de entrada descartada.
- Vermelho, `FW-DROP-OUT`: tráfego de saída bloqueado por regra.

## Testes realizados

### 1. Tráfego legítimo

Do Windows 11, 10.0.0.2, `curl -I http://google.com` gera consulta
DNS, UDP 53, HTTP, TCP 80, e HTTPS, TCP/UDP 443. Tudo aparece em
verde no monitor, com o NAT traduzindo a saída.

### 2. Ataque externo

Do Kali Linux, na rede externa:

```bash
nmap -Pn -p 21,22,80,443,445,3389 <IP_DO_PI>
curl -m 5 http://<IP_DO_PI>
```

A varredura das portas mais visadas dispara alertas `FW-DROP-IN`, e a
tentativa de acesso web direto ao gateway morre em timeout: o firewall
descarta sem responder, o atacante nem sabe se há algo ali.

### 3. Contenção dinâmica, bloqueio ao vivo

Com o tráfego fluindo, duas regras entram no topo da cadeia FORWARD:

```bash
sudo iptables -I FORWARD 1 -i eth0 -p tcp --dport 80 -j LOG --log-prefix "FW-DROP-OUT: "
sudo iptables -I FORWARD 2 -i eth0 -p tcp --dport 80 -j DROP
```

A primeira registra, a segunda descarta. Repetir o curl do Windows
prova o bloqueio na hora, com alerta vermelho e erro de tempo esgotado
no cliente, enquanto a navegação HTTPS na 443 continua funcionando.
Bloqueio cirúrgico, sem derrubar a rede. Para reverter:

```bash
sudo iptables -D FORWARD 1 && sudo iptables -D FORWARD 1
```

## Conceitos demonstrados

- Roteamento entre redes e encaminhamento de pacotes no kernel
- NAT, tradução de endereço de rede
- Firewall stateful e política de descarte silencioso
- Regras iptables nas cadeias INPUT e FORWARD, com log antes do DROP
- Visibilidade: log em tempo real como ferramenta de defesa
- Resposta a incidente: bloquear um destino ao vivo, sem derrubar a rede

## Encerramento seguro

Parar o monitor com Ctrl+C, desligar com `sudo shutdown -h now` e
aguardar o LED verde apagar antes de remover a energia. Cartão SD não
gosta de corte brusco.
