# Fase 0 — Preparação do ambiente

> Projeto 3 do homelab: colocar a infraestrutura dos projetos 1 (AD, DNS, DHCP) e 2 (Zabbix, Grafana, GLPI) atrás de um firewall pfSense, em redes separadas, com detecção de ataques simulados (Wazuh e Suricata) e resposta registrada em chamado no GLPI.

- **Período:** 29/10/2026 a 16/12/2026
- **Passo a passo:** [passo-a-passo.md](passo-a-passo.md)
- **Capturas:** [capturas/](capturas/) (`f0-01` a `f0-86`)

## Objetivo

Deixar o computador e as três VMs herdadas prontos antes de instalar qualquer coisa nova: memória suficiente para o laboratório inteiro, virtualização funcionando, relógios certos, licenças válidas, domínio respondendo e os instaladores das próximas fases baixados e conferidos.

## Ambiente no fim da fase

| Item | Situação |
| :--- | :--- |
| Host | Ryzen 5 4600G, **32 GB DDR4 a 3200 MT/s**, Windows 11 Home 25H2 com VBS/Hyper-V ativo, VirtualBox **7.2.22** |
| DC01 | Windows Server 2022 Datacenter (avaliação), AD `lab.local`, DNS e DHCP, `192.168.10.10`, licença válida por 180 dias, Guest Additions 7.2.22 |
| PC01 | Windows 11 Pro, cliente do domínio, `192.168.10.100` por DHCP, Guest Additions 7.2.22 |
| SRV-MONITORAMENTO | Ubuntu 26.04.1 com Zabbix, Grafana e GLPI, 3 GB de RAM e 2 vCPUs, ainda em modo Bridge na rede de casa |

## O que foi feito

1. **Host:** espaço em disco conferido; VirtualBox atualizado de 7.2.16 para 7.2.22; snapshot `antes-projeto-3` nas três VMs; memória ampliada de 16 para 32 GB e testada; virtualização (SVM) religada na BIOS; relógio do Windows corrigido.
2. **Preparação do isolamento:** teste de controle mostrando que hoje o Windows alcança a rede de casa; limpeza dos adaptadores Host-only que o VirtualBox vinha acumulando; conferência das placas de rede de cada VM.
3. **SRV-MONITORAMENTO:** 2 vCPUs; diagnóstico da queda do MariaDB e do Zabbix depois do boot; fonte de dados do Grafana corrigida para `localhost`; atualizações automáticas e troca de kernel identificadas; boot seguinte validado.
4. **DC01:** licença de avaliação reativada; fuso horário corrigido; Guest Additions instalados sem sincronizar a hora com o host; Windows Update em modo manual.
5. **DHCP e PC01:** DNS entregue pelo DHCP corrigido; login do usuário de domínio funcionando no PC01; Guest Additions instalados.
6. **Downloads:** Netgate Installer (pfSense CE 2.9.2), Ubuntu Server 24.04.5 e Kali 2026.3, todos com SHA-256 conferido.

## Resultados

| Verificação | Resultado | Captura |
| :--- | :--- | :-: |
| Memória | 32 GB a 3200 MT/s; Windows usando 9,1 GB sem VMs ligadas | f0-08, f0-09 |
| Diagnóstico de memória | Nenhum erro (evento 1201) | f0-10 |
| Virtualização | Habilitada | f0-12 |
| Relógio do Windows | De +1758 s para −0,006 s em relação a `time.windows.com` | f0-15, f0-17 |
| Teste de controle: Windows alcança a rede de casa | `TcpTestSucceeded : True` | f0-18 |
| Adaptadores Host-only | Um só, sem nenhuma VM ligada a ele | f0-23, f0-24 |
| SRV: CPUs, serviços e kernel | 2 vCPUs, 5 serviços `active`, kernel `7.0.0-48` | f0-43, f0-46 |
| SRV: boot sem salto de relógio e sem queda do MariaDB | Buscas sem resultado | f0-44, f0-45 |
| Grafana | Fonte `localhost` com "Zabbix API version 8.0.0"; painéis com dados | f0-38, f0-47 |
| DC01: licença | `Licensed`, 180 dias | f0-63 |
| DC01: fuso | `E. South America Standard Time`, Bias 180 min | f0-58 |
| DC01: rede | Uma placa só, `192.168.10.10`; `dc01.lab.local` resolve | f0-65, f0-66 |
| DHCP: DNS entregue | `192.168.10.10` | f0-73 |
| PC01: login de domínio | `lab\joao` | f0-74 |
| PC01: rede | `192.168.10.100`, servidor DHCP e DNS `192.168.10.10` | f0-75 |
| Downloads | SHA-256 igual ao oficial nos três arquivos | f0-84 a f0-86 |

## Problemas encontrados

| Problema | Causa | Solução | Captura |
| :--- | :--- | :--- | :-: |
| VM não ligava: `VERR_NEM_NOT_AVAILABLE` / `VERR_SVM_DISABLED` | SVM desligado na BIOS depois da troca de memória | SVM Mode religado na BIOS | f0-11, f0-12 |
| Relógio do Windows ~29 min atrasado | Relógio da placa-mãe atrasado; ao ligar, o Windows acertou a hora por ele | "Sincronizar agora" em Data e hora | f0-13 a f0-17 |
| SSH sem resposta em `192.168.100.86` (`Connection timed out`) | A VM em Bridge recebe IP do DHCP da rede de casa; o endereço venceu e ela voltou com `.73` | Acesso pelo IP novo; IP fixo fica para a Fase 2, quando a VM sai do Bridge | f0-28, f0-29 |
| MariaDB abortou com `signal 6` aos 21 s do boot e derrubou o `zabbix-server`, que não voltou sozinho | A VM herdou o relógio atrasado do host e o chrony corrigiu 1760 s de uma vez | Relógio do host corrigido; `zabbix-server` religado; boot seguinte sem salto e sem queda | f0-31 a f0-35, f0-44, f0-45 |
| Grafana sem dados | Fonte de dados apontando para o IP antigo da VM | URL trocada para `http://localhost/zabbix/api_jsonrpc.php` | f0-36 a f0-38 |
| Reinícios em série do Zabbix e do MariaDB na madrugada de 10/12 | `unattended-upgrades` instalando atualizações (inclusive o kernel `7.0.0-48`) e reiniciando os serviços afetados | Explicado; a decisão sobre atualizações automáticas fica para a Fase 2 | f0-39 a f0-42 |
| *Soft lockups* no kernel da SRV (até 42 s) em 09/12 e 10/12 | Problema nº 1 do Projeto 2; causa provável: VirtualBox rodando sobre o Hyper-V | **Em aberto.** Continuou com 2 vCPUs, VirtualBox 7.2.22 e kernel novo | f0-30, f0-46 |
| Licença do DC01 expirada (`0xC004F009`); o rearme deu só 10 dias | Fim do prazo da avaliação; depois de expirar, o rearme só abre uma janela para ativar pela internet | Ativação online com uma placa NAT temporária, removida logo depois | f0-48, f0-54, f0-55, f0-61 a f0-64 |
| DC01 no fuso do Pacífico, com o horário interno ~5 h adiantado | Fuso padrão da instalação | Fuso de Brasília e data/hora acertados | f0-56 a f0-58 |
| Pedido de permissão (UAC) ao ligar VMs e 6 adaptadores Host-only acumulados | O VirtualBox só enxerga adaptadores habilitados e cria outro quando não acha nenhum; os criados vinham sendo desativados | Adaptadores órfãos removidos; o que o VirtualBox recriou fica habilitado, sem VM | f0-19 a f0-23 |
| PC01 recusava a senha nova do usuário do domínio | O DHCP entregava como DNS o IP antigo do DC01 (`192.168.10.1`); sem achar o controlador, o PC01 conferia a senha antiga guardada em cache | Opção 6 do escopo trocada para `192.168.10.10` | f0-67 a f0-74 |
| PC01 sem ativação (`0xC004F034`) | Windows 11 Pro instalado com chave genérica | Mantido assim: funciona sem prazo, só com marca-d'água e limites de personalização | f0-77 |

## Decisões

- **Segurança do Windows mantida:** VBS e Hyper-V continuam ligados, mesmo sendo a causa provável dos *soft lockups*.
- **Hora:** DC01 e PC01 não pegam a hora do host pelos Guest Additions; na Fase 3 a fonte de hora do domínio passa a ser o pfSense.
- **Windows Update manual no DC01**, para nada mudar no meio do laboratório.
- **PC01 continua sem ativação:** não atrapalha domínio, GPO nem o projeto.
- **Só versões estáveis:** pfSense CE 2.9.2 (a 26.10 BETA oferecida na mesma página foi ignorada), Ubuntu 24.04.5 LTS e Kali 2026.3 na imagem estável, não a semanal.

## Correções em relação aos projetos anteriores

- O PC01 é **Windows 11 Pro**, não Enterprise.
- O DHCP do Projeto 1 ainda entregava o DNS `192.168.10.1`; o IP do DC01 é `192.168.10.10`. Corrigido nesta fase.

## Pendências para as próximas fases

- **Fase 1:** ler as notas da versão 2.9.2 do pfSense; criar a regra no firewall do Windows antes de ligar o pfSense; revisar o adaptador Host-only.
- **Fase 2:** tirar a SRV do Bridge (o Bridge passa por fora do firewall do Windows); decidir sobre `unattended-upgrades` e kernel.
- **Todas as fases:** conferir *soft lockups* no fim de cada fase.
