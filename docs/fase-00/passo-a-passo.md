# Fase 0 — Passo a passo

Os comandos do Windows foram executados no PowerShell do host, salvo indicação. Os comandos Linux foram executados na SRV-MONITORAMENTO, por SSH.

> Em parte das capturas, o comando `function prompt { "PS> " }` foi usado para encurtar o prompt do PowerShell. O efeito dura até a janela ser fechada.

## 1. Host

### 1.1 Espaço em disco

O espaço livre foi conferido em Explorador de Arquivos → Este Computador: 228 GB livres de 929 GB no SSD.

![f0-01](capturas/f0-01-ssd-espaco-livre.png)

### 1.2 Atualização do VirtualBox

A versão nova foi instalada por cima da anterior e conferida em Ajuda → Sobre o VirtualBox: de 7.2.16 para 7.2.22.

![f0-02](capturas/f0-02-virtualbox-7.2.16.png)

![f0-03](capturas/f0-03-virtualbox-7.2.22.png)

### 1.3 Snapshots iniciais

Com as VMs desligadas, foi criado em cada uma o snapshot `antes-projeto-3` (Snapshots → Criar), como ponto de retorno.

![f0-04](capturas/f0-04-snapshot-dc01.png)

![f0-05](capturas/f0-05-snapshot-pc01.png)

![f0-06](capturas/f0-06-snapshot-srv.png)

### 1.4 Memória antes e depois do upgrade

A memória foi medida em Gerenciador de Tarefas → Desempenho → Memória.

- Antes: 16 GB, 7,6 GB em uso.
- Depois: 32 GB DDR4 a 3200 MT/s, 2 de 2 slots.
- Uso do Windows com os aplicativos de sempre, sem VMs, depois de ~2 h ligado: 9,1 GB.

![f0-07](capturas/f0-07-memoria-16gb.png)

![f0-08](capturas/f0-08-memoria-32gb-3200.png)

![f0-09](capturas/f0-09-memoria-windows-9gb.png)

Conta para o laboratório: 31,8 GB utilizáveis − 9,1 (Windows) − ~1 (VirtualBox) − 20 (todas as VMs) = **~1,7 GB de folga**. Por isso, na Fase 6 as VMs serão ligadas por cenário.

### 1.5 Teste da memória nova

```powershell
mdsched.exe
```

O comando abre o Diagnóstico de Memória do Windows, que testa a RAM no próximo reinício. Foi escolhida a opção "Reiniciar agora e verificar se há problemas".

Depois do reinício, o resultado foi consultado em Visualizador de Eventos → Logs do Windows → Sistema → Filtrar Log Atual → fonte `MemoryDiagnostics-Results`. Resultado: evento 1201, "não detectou erros".

![f0-10](capturas/f0-10-mdsched-resultado.png)

### 1.6 Virtualização religada na BIOS

Depois da troca de memória, a VM não ligou (`VERR_NEM_NOT_AVAILABLE` / `VERR_SVM_DISABLED`): a BIOS tinha voltado com a virtualização desligada.

![f0-11](capturas/f0-11-erro-svm-desabilitado.png)

Na BIOS, a opção **SVM Mode** foi alterada para **Enabled**. A conferência foi feita em Gerenciador de Tarefas → Desempenho → CPU → Virtualização: Habilitado.

![f0-12](capturas/f0-12-virtualizacao-habilitada.png)

### 1.7 Correção do relógio do Windows

```powershell
Get-WinEvent -FilterHashtable @{LogName='System'; ProviderName='Microsoft-Windows-Kernel-General'; Id=1} -MaxEvents 5 | Format-List TimeCreated, Message
```

O comando lista as últimas 5 mudanças de hora do sistema e o motivo de cada uma. Às 19:39 de 09/12, o Windows acertou a hora pelo relógio da placa-mãe ("System time synchronized with the hardware clock").

![f0-13](capturas/f0-13-relogio-eventos-windows-1.png)

![f0-14](capturas/f0-14-relogio-eventos-windows-2.png)

```powershell
w32tm /stripchart /computer:time.windows.com /samples:3 /dataonly
```

O comando compara o relógio do Windows com um servidor de hora, 3 vezes, e mostra a diferença. Antes da correção: **+1758 s** (Windows ~29 min atrasado).

![f0-15](capturas/f0-15-relogio-antes.png)

A correção foi feita em Configurações → Hora e idioma → Data e hora → **Sincronizar agora**.

![f0-16](capturas/f0-16-relogio-sincronizar.png)

O mesmo comando, repetido depois da correção, mostrou **−0,006 s**.

![f0-17](capturas/f0-17-relogio-depois.png)

## 2. Preparação do isolamento

### 2.1 Teste de controle

```powershell
Test-NetConnection 192.168.100.1 -Port 80
```

O comando tenta abrir uma conexão TCP na porta 80 do roteador de casa. Resultado: `True`. Esse é o "antes": na Fase 1, o mesmo teste, feito de dentro do laboratório, tem que falhar.

![f0-18](capturas/f0-18-test-netconnection.png)

### 2.2 Adaptadores Host-only acumulados

Cada VM ligada pedia permissão de administrador (UAC), e 6 adaptadores "VirtualBox Host-Only Ethernet Adapter" tinham se acumulado, todos desativados (Configurações → Rede e Internet → Configurações avançadas de rede).

![f0-19](capturas/f0-19-hostonly-adaptadores-antes.png)

```powershell
& "C:\Program Files\Oracle\VirtualBox\VBoxManage.exe" list hostonlyifs
```

O comando lista os adaptadores Host-only que o VirtualBox reconhece. O resultado veio vazio: os 6 eram órfãos.

![f0-20](capturas/f0-20-hostonly-vboxmanage-vazio.png)

Os 6 adaptadores foram removidos em Gerenciador de Dispositivos → Adaptadores de rede → botão direito em cada "VirtualBox Host-Only Ethernet Adapter" → Desinstalar dispositivo. Restou só a placa física.

![f0-21](capturas/f0-21-hostonly-gerenciador-dispositivos.png)

![f0-22](capturas/f0-22-hostonly-depois.png)

Causa: o VirtualBox só enxerga adaptadores Host-only **habilitados**; quando não acha nenhum, cria outro ao ligar uma VM, e era esse o pedido de permissão. Como os adaptadores criados eram desativados, eles se acumulavam. Depois da limpeza, o VirtualBox criou um novo adaptador ("Ethernet 2"), que foi mantido habilitado, e o pedido de permissão parou.

![f0-23](capturas/f0-23-hostonly-ethernet2-recriado.png)

### 2.3 Placas de rede de cada VM

```powershell
$vbm = "C:\Program Files\Oracle\VirtualBox\VBoxManage.exe"
foreach ($vm in "DC01","PC01","SRV-MONITORAMENTO") { "== $vm"; & $vbm showvminfo $vm --machinereadable | Select-String '^nic\d=|^hostonlyadapter\d=|^intnet\d=|^bridgeadapter\d=' }
```

A primeira linha guarda o caminho do VBoxManage numa variável. A segunda mostra, para cada VM, o tipo de cada placa e a rede a que ela está ligada. Resultado: DC01 e PC01 na rede interna `LAB_REDE`; SRV em Bridge na placa física; nenhuma no adaptador Host-only.

![f0-24](capturas/f0-24-vms-placas-de-rede.png)

## 3. SRV-MONITORAMENTO

### 3.1 Memória e serviços

A memória da VM foi definida em 3072 MB (Configurações → Sistema → Placa-Mãe).

![f0-25](capturas/f0-25-srv-3gb.png)

```bash
free -h
systemctl is-active zabbix-server zabbix-agent2 grafana-server apache2 mariadb
```

- `free -h`: mostra a memória total, usada e livre, em unidades legíveis.
- `systemctl is-active`: responde `active` ou `inactive` para cada serviço, na ordem.

Resultado: 2,6 GiB visíveis (3 GB) e 5 × `active`.

![f0-26](capturas/f0-26-srv-3gb-servicos.png)

### 3.2 Duas vCPUs

Com a VM desligada, o número de processadores foi alterado para 2 (Configurações → Sistema → Processador).

![f0-27](capturas/f0-27-srv-2vcpu.png)

### 3.3 Mudança do IP da VM

```powershell
ssh guilherme@192.168.100.86
```

O comando abre uma sessão SSH na VM pelo IP usado até então. Resultado: `Connection timed out`.

![f0-28](capturas/f0-28-ssh-timeout-ip-antigo.png)

A tela de login da VM mostrou o IP novo, `192.168.100.73`: em Bridge, a VM recebe endereço do DHCP da rede de casa, e o antigo tinha vencido. A partir desse ponto, o acesso por SSH passou a usar o `.73`. O IP fixo ficou para a Fase 2.

![f0-29](capturas/f0-29-srv-console-ip-novo.png)

### 3.4 Verificação geral (09/12)

> A linha de comando ficou fora do enquadramento nas capturas f0-30 e f0-46; os comandos abaixo produzem a mesma saída.

```bash
nproc
systemctl is-active zabbix-server zabbix-agent2 grafana-server apache2 mariadb
sudo journalctl -k -b | grep -i "soft lockup"
```

- `nproc`: mostra quantas CPUs a VM enxerga.
- `journalctl -k -b`: mostra as mensagens do kernel no boot atual; o `grep` deixa só as de *soft lockup*.

Resultado: 2 CPUs; `zabbix-server` **inactive**; três registros de *soft lockup* (o maior de 42 s). Os *soft lockups* são o Problema nº 1 do Projeto 2 e continuam em aberto; nesta fase eles foram apenas registrados.

![f0-30](capturas/f0-30-srv-servicos-softlockup-0912.png)

### 3.5 Parada do zabbix-server

```bash
systemctl is-enabled zabbix-server
sudo systemctl status zabbix-server --no-pager -l
sudo tail -n 30 /var/log/zabbix/zabbix_server.log
```

- `is-enabled`: confirma se o serviço sobe sozinho no boot.
- `status`: mostra o estado atual e as últimas mensagens.
- `tail -n 30`: mostra as 30 últimas linhas do log do Zabbix.

Resultado: o serviço estava habilitado, mas parado, e o log repetia `Can't connect to local MySQL server`. O banco tinha caído.

![f0-31](capturas/f0-31-zabbix-server-parado.png)

### 3.6 Queda do MariaDB

```bash
sudo journalctl -b -o short-monotonic --no-pager | grep -iE "timesyncd|time has been changed|systemd\[1\].*(mariadb|zabbix)|oom|killed|watchdog|signal" | head -n 30
```

- `-b`: limita a busca ao boot atual.
- `-o short-monotonic`: marca cada linha com os segundos desde o boot, que não mudam quando o relógio é corrigido.
- `grep -iE`: filtra por várias palavras de uma vez.
- `head -n 30`: mostra as 30 primeiras linhas.

Resultado: `mariadbd got signal 6` e `Failed with result 'core-dump'`. Logo depois, o systemd parou o `zabbix-server`, que depende do banco. Não apareceu nenhum sinal de falta de memória (`oom`).

![f0-32](capturas/f0-32-mariadb-abort.png)

### 3.7 O gatilho: salto do relógio

```bash
sudo journalctl -b -o short-monotonic -u chrony --no-pager | head -n 15
```

A opção `-u chrony` mostra só o serviço de hora. Resultado: `System clock wrong by 1760.018210 seconds` e, aos 21,037 s do boot, `System clock was stepped by 1760.018210 seconds`. A VM iniciou com o relógio atrasado do host (item 1.7), e o chrony corrigiu tudo de uma vez, enquanto o MariaDB subia.

![f0-33](capturas/f0-33-chrony-salto.png)

```bash
pgrep -a VBoxService || echo "sem VBoxService"
```

O comando procura o processo dos Guest Additions, que também poderia mexer no relógio; se não o encontra, imprime a mensagem. Resultado: `sem VBoxService`. O ajuste veio só do chrony.

![f0-34](capturas/f0-34-sem-vboxservice.png)

### 3.8 Zabbix religado

```bash
sudo systemctl start zabbix-server
systemctl is-active zabbix-server
```

O primeiro comando liga o serviço; o segundo confere o estado. Resultado: `active`.

![f0-35](capturas/f0-35-zabbix-server-religado.png)

### 3.9 Grafana sem dados

Em Connections → Data sources → `alexanderzobnin-zabbix-datasource`, a URL ainda apontava para o IP antigo.

![f0-36](capturas/f0-36-grafana-fonte-ip-antigo.png)

A URL foi trocada para `http://localhost/zabbix/api_jsonrpc.php`. Como o Grafana e o Zabbix estão na mesma VM, a fonte de dados deixou de depender do IP.

![f0-37](capturas/f0-37-grafana-fonte-localhost.png)

O teste pelo botão **Save & test** respondeu "Zabbix API version 8.0.0".

![f0-38](capturas/f0-38-grafana-save-test.png)

### 3.10 Reinícios na madrugada e kernel novo

```bash
sudo tail -n 30 /var/log/unattended-upgrades/unattended-upgrades.log
```

O comando mostra as 30 últimas linhas do log das atualizações automáticas. Resultado: o script começou às 00:11 UTC de 10/12.

![f0-39](capturas/f0-39-unattended-upgrades-log.png)

```bash
grep -E "^(Start-Date|Upgrade|Install)" /var/log/apt/history.log | grep -A1 "2026-12-10" | cut -c1-300
```

- `grep -E "^(...)"`: deixa só as linhas que começam com data, atualização ou instalação.
- `grep -A1 "2026-12-10"`: mostra as linhas de 10/12 e a linha seguinte a cada uma.
- `cut -c1-300`: corta as linhas muito longas.

Resultado: dezenas de pacotes atualizados entre 00:18 e 00:41 UTC, entre eles a instalação do kernel `7.0.0-48`.

![f0-40](capturas/f0-40-apt-history-kernel48.png)

No journal do mesmo período, o MariaDB e o Zabbix foram parados e religados várias vezes a partir de 00:18: o `needrestart` reinicia os serviços que usam bibliotecas recém-atualizadas.

![f0-41](capturas/f0-41-zabbix-reinicios.png)

```bash
ls /boot/vmlinuz-*
```

O comando lista os kernels instalados: `7.0.0-38` e `7.0.0-48`.

![f0-42](capturas/f0-42-kernels-instalados.png)

### 3.11 Validação no boot seguinte (10/12)

```bash
uname -r
```

O comando mostra o kernel em uso: `7.0.0-48-generic`.

![f0-43](capturas/f0-43-srv-kernel48.png)

```bash
sudo journalctl -b -o short-monotonic -u chrony --no-pager | grep -iE "wrong by|stepped"
```

O comando procura saltos de relógio no boot atual. Nenhuma linha apareceu: o relógio não saltou.

![f0-44](capturas/f0-44-chrony-sem-salto.png)

```bash
sudo journalctl -b --no-pager | grep -iE "mariadbd.*signal|core-dump"
```

O comando procura quedas do MariaDB no boot atual. Nenhuma linha apareceu: o banco não caiu.

![f0-45](capturas/f0-45-mariadb-sem-abort.png)

A verificação geral do item 3.4 foi repetida. Resultado: 2 CPUs, 5 × `active` e um *soft lockup* de 25 s.

![f0-46](capturas/f0-46-srv-servicos-1012.png)

O Grafana voltou a exibir dados no painel "Homelab - Monitoramento de Infraestrutura".

![f0-47](capturas/f0-47-grafana-com-dados.png)

## 4. DC01

Os comandos desta seção foram executados no Prompt de Comando como administrador, dentro da VM, salvo indicação.

### 4.1 Licença expirada

```cmd
slmgr /dlv
```

O comando mostra os detalhes da licença do Windows. Resultado: `Notification`, `0xC004F009 (grace time expired)`. O prazo da avaliação tinha acabado.

![f0-48](capturas/f0-48-dc01-licenca-expirada.png)

### 4.2 Sincronização de hora com o host desligada

Os comandos foram executados no PowerShell do host, com o DC01 desligado:

```powershell
& "C:\Program Files\Oracle\VirtualBox\VBoxManage.exe" setextradata "DC01" "VBoxInternal/Devices/VMMDev/0/Config/GetHostTimeDisabled" 1
& "C:\Program Files\Oracle\VirtualBox\VBoxManage.exe" getextradata "DC01" "VBoxInternal/Devices/VMMDev/0/Config/GetHostTimeDisabled"
```

- `setextradata ... 1`: impede que os Guest Additions copiem a hora do host para a VM. Um controlador de domínio deve ter uma única fonte de hora (na Fase 3, o pfSense).
- `getextradata`: confere a configuração. Resultado: `Value: 1`.

![f0-49](capturas/f0-49-dc01-gethosttimedisabled-set.png)

![f0-50](capturas/f0-50-dc01-gethosttimedisabled-get.png)

### 4.3 Guest Additions

Antes da instalação, foi criado o snapshot `antes-guest-additions`.

![f0-51](capturas/f0-51-dc01-snapshot-antes-guest-additions.png)

A imagem de CD foi inserida pelo menu da VM (Dispositivos → Inserir imagem de CD dos Adicionais para Convidado), e o `VBoxWindowsAdditions` foi executado a partir da unidade de CD, com as opções padrão e **Reboot now** no final. Depois do reinício, a área de transferência foi configurada como bidirecional (Dispositivos → Área de Transferência Compartilhada).

![f0-52](capturas/f0-52-dc01-guest-additions-inicio.png)

![f0-53](capturas/f0-53-dc01-guest-additions-fim.png)

### 4.4 Rearme da avaliação

```cmd
slmgr /rearm
shutdown /r /t 0
```

- `/rearm`: reinicia o período de avaliação e pede um reinício.
- `shutdown /r /t 0`: reinicia a VM na hora.

![f0-54](capturas/f0-54-dc01-rearm.png)

Depois do reinício, o `slmgr /dlv` mostrou `Initial grace period` com **10 dias** e 5 rearmes restantes. Como a avaliação já tinha expirado, o rearme só abriu uma janela para ativar pela internet (item 4.7).

![f0-55](capturas/f0-55-dc01-rearm-10-dias.png)

### 4.5 Fuso horário

```cmd
tzutil /g
```

O comando mostra o fuso atual: `Pacific Standard Time`. O relógio exibia o horário de Brasília, mas por dentro o horário UTC estava ~5 h adiantado, o que atrapalha o Kerberos.

![f0-56](capturas/f0-56-dc01-fuso-pacific.png)

```cmd
tzutil /s "E. South America Standard Time"
echo %date% %time%
date 12/13/2026
time 20:33:00
```

- `tzutil /s`: troca para o fuso de Brasília.
- `echo %date% %time%`: mostra a data e a hora atuais. Apareceu 14/12, 01:30, porque o horário interno estava errado.
- `date` e `time`: acertam a data e a hora.

![f0-57](capturas/f0-57-dc01-fuso-corrigido.png)

```cmd
w32tm /tz
```

O comando confere o fuso: `E. South America Standard Time`, `Bias: 180min` (UTC−3).

![f0-58](capturas/f0-58-dc01-w32tm-tz.png)

### 4.6 Windows Update manual

```cmd
sconfig
```

O comando abre o menu de configuração do Windows Server. A atualização estava em "Download only" e foi alterada para Manual (opção 5 → M).

![f0-59](capturas/f0-59-dc01-update-antes.png)

![f0-60](capturas/f0-60-dc01-update-manual.png)

### 4.7 Ativação com internet temporária

Com a VM desligada, o Adaptador 2 foi habilitado e ligado a **NAT** (Configurações → Rede → Adaptador 2 → Habilitar Placa de Rede).

![f0-61](capturas/f0-61-dc01-nat-temporaria.png)

Ao ligar, o Windows perguntou se o computador deveria ficar visível na rede. Foi escolhida a opção **No** (perfil Público).

![f0-62](capturas/f0-62-dc01-rede-publica.png)

```cmd
slmgr /ato
slmgr /dlv
```

- `/ato`: ativa a licença pela internet.
- `/dlv`: confere o resultado: `Licensed`, 180 dias, 5 rearmes.

![f0-63](capturas/f0-63-dc01-licenca-ativada.png)

Em seguida, a VM foi desligada e o Adaptador 2, desabilitado.

![f0-64](capturas/f0-64-dc01-nat-desligada.png)

```cmd
ipconfig
nslookup dc01.lab.local
```

- `ipconfig`: mostra as placas de rede. Resultado: uma placa só, `192.168.10.10/24`, sem gateway.
- `nslookup`: consulta o DNS. Resultado: `dc01.lab.local` resolve para `192.168.10.10`. O aviso "DNS request timed out" vem da falta de uma zona reversa para `::1`. É inofensivo, e a zona reversa está prevista na Fase 3.

![f0-65](capturas/f0-65-dc01-ipconfig-sem-nat.png)

![f0-66](capturas/f0-66-dc01-nslookup.png)

## 5. DHCP e PC01

### 5.1 Sintoma

A senha do usuário `joao` foi redefinida no DC01 (Active Directory Users and Computers → `lab.local` → Financeiro → Usuarios → Joao → Reset Password), mas o PC01 continuava recusando a senha nova.

![f0-67](capturas/f0-67-joao-senha-redefinida.png)

![f0-68](capturas/f0-68-pc01-senha-recusada.png)

### 5.2 DHCP no DC01

Os comandos foram executados no PowerShell como administrador, dentro do DC01:

```powershell
Get-DhcpServerv4Scope | Select-Object ScopeId,StartRange,EndRange,State
```

O comando lista os escopos do DHCP: `192.168.10.0`, de `.100` a `.200`, `Active`.

![f0-69](capturas/f0-69-dhcp-escopo.png)

```powershell
Get-DhcpServerv4Lease -ScopeId 192.168.10.0 | Select-Object IPAddress,HostName,AddressState,LeaseExpiryTime
```

O comando lista os endereços emprestados: `PC01.lab.local` com `192.168.10.100`.

![f0-70](capturas/f0-70-dhcp-concessao-pc01.png)

```powershell
Get-DhcpServerv4OptionValue -ScopeId 192.168.10.0 | Select-Object OptionId,Name,Value
```

O comando lista as opções que o escopo entrega aos clientes. A opção 6 (DNS Servers) era `192.168.10.1`, o IP antigo do DC01. Sem achar o controlador de domínio, o PC01 conferia a senha pela credencial guardada em cache, que era a antiga.

![f0-71](capturas/f0-71-dhcp-dns-antes.png)

```powershell
Set-DhcpServerv4OptionValue -ScopeId 192.168.10.0 -DnsServer 192.168.10.10
```

O comando troca o DNS entregue pelo escopo para o IP certo do DC01. A conferência com o comando anterior mostrou `192.168.10.10`.

![f0-72](capturas/f0-72-dhcp-dns-correcao.png)

![f0-73](capturas/f0-73-dhcp-dns-depois.png)

### 5.3 PC01

O DC01 precisa estar ligado antes do PC01: sem o DHCP dele, o PC01 fica sem endereço (`169.254.x.x`). Com o DC01 ligado e o PC01 reiniciado, foram executados no Prompt de Comando:

```cmd
whoami
```

O comando mostra o usuário logado: `lab\joao`.

![f0-74](capturas/f0-74-pc01-login-joao.png)

```cmd
ipconfig /all
```

O comando mostra a configuração de rede completa: `192.168.10.100`, servidor DHCP e DNS `192.168.10.10`, sufixo `lab.local`.

![f0-75](capturas/f0-75-pc01-ipconfig.png)

```cmd
tzutil /g
```

O fuso do PC01 já estava certo: `E. South America Standard Time`.

![f0-76](capturas/f0-76-pc01-fuso.png)

```cmd
cscript //nologo %windir%\system32\slmgr.vbs /dli
```

O comando executa o `slmgr` com a saída no próprio prompt, em vez de uma janela. Resultado: Windows 11 **Pro**, canal RETAIL, `0xC004F034`. O sistema foi instalado com chave genérica e não está ativado, o que não tem prazo e não atrapalha o domínio.

![f0-77](capturas/f0-77-pc01-licenca-pro.png)

### 5.4 Guest Additions no PC01

No PowerShell do host, com o PC01 desligado, foram executados os mesmos comandos do item 4.2, com `"PC01"` no lugar de `"DC01"`. Resultado: `Value: 1`.

![f0-78](capturas/f0-78-pc01-gethosttimedisabled-set.png)

![f0-79](capturas/f0-79-pc01-gethosttimedisabled-get.png)

O snapshot `antes-guest-additions` e a instalação seguiram o item 4.3. O pedido de permissão foi atendido com uma conta de administrador do domínio.

![f0-80](capturas/f0-80-pc01-snapshot-antes-guest-additions.png)

![f0-81](capturas/f0-81-pc01-guest-additions.png)

```cmd
w32tm /query /source
```

O comando mostra de onde o Windows pega a hora. Com o usuário `joao`, o resultado foi `Access is denied`, porque ele é usuário comum. A fonte de hora será conferida como administrador na Fase 3.

![f0-82](capturas/f0-82-pc01-w32tm-acesso-negado.png)

## 6. Downloads das próximas fases

| Arquivo | Origem | Hash oficial |
| :--- | :--- | :--- |
| `netgate-installer-v1.2-RELEASE-amd64.iso.gz` | Netgate Store (Netgate Installer, gratuito) | `pfSense-plus-installer-checksums.txt`, no site da Netgate |
| `ubuntu-24.04.5-live-server-amd64.iso` | releases.ubuntu.com/24.04.5 | `SHA256SUMS`, salvo como `SHA256SUMS.txt` |
| `kali-linux-2026.3-virtualbox-amd64.7z` | kali.org, imagem para VirtualBox | Hash exibido na página de download |

O Netgate Installer baixa o pfSense CE 2.9.2 durante a instalação, então a Fase 1 vai precisar de internet. Os arquivos `.gz` e `.7z` foram conferidos **sem descompactar**, porque o hash publicado é o do arquivo compactado.

```powershell
function prompt { "PS> " }
cd $HOME\Downloads
Get-ChildItem .\netgate-installer*, .\pfSense-plus-installer-checksums.txt
```

- `function prompt`: deixa o prompt curto até a janela ser fechada.
- `cd`: entra na pasta de downloads.
- `Get-ChildItem`: lista os dois arquivos, com tamanho e data.

![f0-83](capturas/f0-83-downloads-pfsense.png)

```powershell
$h = (Get-FileHash .\netgate-installer-v1.2-RELEASE-amd64.iso.gz -Algorithm SHA256).Hash
$h
Select-String -Path .\pfSense-plus-installer-checksums.txt -Pattern $h
```

- `Get-FileHash ... -Algorithm SHA256`: calcula o hash do arquivo; `.Hash` pega só o valor, que fica guardado em `$h`.
- `$h`: mostra o hash calculado.
- `Select-String`: procura esse hash no arquivo oficial. Se o encontra, mostra a linha, o que prova que o download está íntegro.

Resultado: hash encontrado na linha 2 do arquivo da Netgate.

![f0-84](capturas/f0-84-hash-pfsense.png)

O Ubuntu foi conferido da mesma forma, com `ubuntu-24.04.5-live-server-amd64.iso` e `SHA256SUMS.txt`. Resultado: hash encontrado na linha 7.

![f0-85](capturas/f0-85-hash-ubuntu.png)

No caso do Kali, o hash fica na página de download, não em arquivo. Por isso a comparação foi direta:

```powershell
$h = (Get-FileHash .\kali-linux-2026.3-virtualbox-amd64.7z -Algorithm SHA256).Hash
$h
$h -eq "<hash copiado da página>"
```

O `-eq` compara os dois textos e responde `True` quando são iguais. Resultado: `True`.

![f0-86](capturas/f0-86-hash-kali.png)
