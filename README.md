# Firewall com Raspberry Pi

Gateway e firewall stateful montado num Raspberry Pi 3B, separando a rede
interna da rede externa, com NAT, regras iptables e monitoramento dos
logs do kernel em tempo real.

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
   Notebook Windows 10.0.0.2
```

O Pi recebe internet pelo Wi-Fi e entrega para o notebook pelo cabo.
Para fazer essa ponte:

- **ip_forward** ligado no kernel: o Linux passa a encaminhar pacotes
  entre as duas placas, virando roteador.
- **NAT com MASQUERADE:** o IP interno do Windows, 10.0.0.2, sai
  mascarado com o IP externo do Pi. A resposta volta para o Pi, que
  desfaz a tradução e entrega ao notebook.
- **Firewall stateful:** o iptables acompanha o estado das conexões.
  O que saiu de dentro pode voltar; o que tenta entrar sem ter sido
  chamado é descartado em silêncio, com registro em log.

## Monitoramento em tempo real

Um script em Python, executado com sudo no Pi, lê os logs do kernel ao
vivo e mostra cada evento com cor:

- Verde, `CYBERWALL-OUT`: tráfego legítimo saindo da rede interna.
- Vermelho, `FW-DROP-IN`: tentativa de entrada descartada.
- Vermelho, `FW-DROP-OUT`: tráfego de saída bloqueado por regra.

## Testes realizados

### 1. Tráfego legítimo

Do Windows, `curl -I http://google.com` gera consulta DNS, UDP 53, e
conexão web, TCP 80. Os dois eventos aparecem em verde no monitor.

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
prova o bloqueio na hora, com alerta vermelho em tempo real. Para
reverter:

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
