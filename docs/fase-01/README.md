# Fase 1 — pfSense e isolamento da rede de casa

> Projeto 3 do homelab: colocar a infraestrutura dos projetos 1 (AD, DNS, DHCP) e 2 (Zabbix, Grafana, GLPI) atrás de um firewall pfSense, em redes separadas, com detecção de ataques simulados (Wazuh e Suricata) e resposta registrada em chamado no GLPI.

- **Período:** 24/12/2026 a 25/12/2026
- **Passo a passo:** [passo-a-passo.md](passo-a-passo.md)
- **Capturas:** [capturas/](capturas/) (`f1-001` a `f1-113`)

## Objetivo

Instalar o pfSense e provar, com testes, que o laboratório tem internet mas não alcança a rede de casa, antes de colocar qualquer servidor atrás dele.

## Barreiras de isolamento

A WAN do pfSense usa a NAT do VirtualBox, que sozinha não isola: ela alcança tudo o que o Windows alcança. Por isso, o isolamento foi dividido em barreiras independentes.

| Barreira | Onde fica | Situação |
| :-: | :--- | :--- |
| 1 | Firewall do Windows: bloqueia a saída do VirtualBox para redes privadas e para todo o IPv6 | Criada e testada |
| 2 | pfSense: regra flutuante que bloqueia a rede de casa e a rede da NAT, com IPv6 desligado | Criada e testada |
| 3 | pfSense: segmento do atacante sem internet | Fase 2 |
| 4 | Cabo virtual da WAN desconectado durante os ataques | Fase 6 |

## Ambiente no fim da fase

| Item | Situação |
| :--- | :--- |
| pfSense | CE **2.9.2**, 1 GB de RAM, 2 vCPUs, 4 placas; WAN em NAT (`10.0.2.15`), LAN `10.10.10.1/24` com DHCP de `.100` a `.200` |
| Kali | **2026.3**, 2 GB de RAM, 2 vCPUs, uma placa em `LAB_LAN`, `10.10.10.100` por DHCP |
| Redes internas | `LAB_LAN` em uso; `LAB_SRV` e `LAB_ATK` ligadas ao pfSense, para a Fase 2 |
| Acesso ao painel | `https://127.0.0.1:8443`, só a partir do próprio Windows |
| Snapshots | `pfsense-instalado`, `pfsense-configurado` e `kali-configurada` |

## O que foi feito

1. **Barreira 1:** duas regras de saída no Firewall do Windows, para `VirtualBoxVM.exe` e `VBoxHeadless.exe`.
2. **pfSense:** VM criada pelo `VBoxManage`; versão 2.9.2 instalada pelo Netgate Installer; isolamento testado pelo console.
3. **Kali:** imagem oficial importada e ligada só à `LAB_LAN`; teclado, fuso e senha ajustados.
4. **Interface web:** assistente inicial, troca da senha padrão e IPv6 desligado.
5. **Barreira 2:** alias com as redes proibidas, regra flutuante com registro e testes antes e depois.
6. **Acesso pelo Windows:** porta `8443` presa a `127.0.0.1` e regra na WAN só para o host.

## Resultados

| Verificação | Resultado | Captura |
| :--- | :--- | :-: |
| Barreira 1 | Duas regras `Outbound` / `Block`, com as 6 redes | f1-004, f1-005 |
| Controle: o Windows alcança o roteador | `TcpTestSucceeded : True` | f1-006 |
| pfSense → internet | `1.1.1.1:443` conecta | f1-047, f1-055 |
| pfSense → roteador de casa | `Connection refused` | f1-048 |
| pfSense → Windows (`10.0.2.2:135`) | `Operation timed out` depois da correção, inclusive no dia seguinte | f1-054, f1-057 |
| Kali → internet | `1.1.1.1:443` conecta, antes e depois da barreira 2 | f1-087, f1-093 |
| Kali → roteador de casa | De `Connection refused` para `Connection timed out` com a barreira 2 | f1-087, f1-093 |
| Registro do firewall | 7 bloqueios com o nome da regra | f1-094 |
| WAN sem IPv6 | Só `10.0.2.15` no painel | f1-086 |
| DNS do pfSense | Responde à Kali | f1-097 |
| Painel pelo Windows | Login do `admin` a partir de `10.0.2.2` | f1-106, f1-107 |
| Porta `8443` | Escuta só em `127.0.0.1` | f1-109 |
| Placas de rede das VMs | Nenhuma em Host-only; Bridge só na SRV-MONITORAMENTO | f1-110 |

## Problemas encontrados

| Problema | Causa | Solução | Captura |
| :--- | :--- | :--- | :-: |
| Netgate Installer parou em `Cannot reach the Netgate Servers` | O DNS da NAT usava o roteador de casa (`192.168.100.1`), bloqueado pela barreira 1, mesmo com `--nat-dns-host-resolver1 on` | `Use local resolver` = `true` na WAN: o próprio instalador resolve os nomes | f1-027, f1-031, f1-032, f1-033 |
| O pfSense alcançava o Windows por `10.0.2.2:135` | O `--nat-localhostreachable1 off` não estava valendo: o diário da VM mostrava `LocalhostReachable (1)`. Comportamento descrito na issue #894 do VirtualBox, aberta na versão 7.2.22 | Valor `0` gravado na VM com `setextradata`; teste repetido no mesmo dia e no dia seguinte | f1-050 a f1-054, f1-056, f1-057 |
| Registros do pfSense 3 horas adiantados | Depois da troca do fuso, os programas já abertos continuaram gravando em UTC | Reinício do pfSense | f1-095, f1-107 |
| `unbound` com `bind: address already in use` ao aplicar a mudança na WAN | Provável: tentativa de abrir uma segunda cópia do serviço com a primeira ainda ativa | Nenhuma ação necessária: o DNS respondeu no teste feito depois | f1-096, f1-097 |

## Decisões

- **IPv6 bloqueado por inteiro:** os aparelhos da casa têm IPv6 público, e o laboratório só usa IPv4.
- **DNS próprio:** o pfSense consulta os servidores raiz e não aceita o DNS entregue pela WAN (*Override DNS* desmarcado).
- **Domínio `home.arpa` no pfSense**, separado do `lab.local` do Active Directory.
- **Painel só pelo próprio computador:** a porta foi presa a `127.0.0.1`, então os outros aparelhos da casa não a alcançam.
- **Regra da barreira 2 com registro ligado:** a barreira 1 já bloqueava os mesmos destinos, e só o registro prova qual das duas agiu.

## Pendências para as próximas fases

- **Fase 2:** tirar a SRV-MONITORAMENTO do Bridge, que passa por fora do Firewall do Windows; criar os segmentos SERVIDORES e ATACANTE e incluí-los na regra da barreira 2.
- **Fase 3:** decidir entre Kea e ISC no DHCP do pfSense, que está usando o ISC, marcado como obsoleto.
- **Soft lockups da SRV-MONITORAMENTO:** a VM ficou desligada nesta fase; a conferência continua na Fase 2.
