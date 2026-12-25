# Fase 1 — Passo a passo

Os comandos do Windows foram executados no PowerShell do host. Os comandos do pfSense foram executados no console da VM, e os da Kali, no terminal dela.

> As tarjas pretas nas capturas cobrem endereços MAC, o Netgate Device ID e um código de sessão.

## 1. Barreira 1: Firewall do Windows

As regras foram criadas antes do pfSense, para que nenhuma VM nova tivesse acesso à rede de casa. Esta parte foi feita no PowerShell como administrador.

### 1.1 Estado do firewall

```powershell
Get-NetFirewallProfile | Select-Object Name, Enabled
```

- `Get-NetFirewallProfile`: lê os três perfis do Firewall do Windows.
- `Select-Object`: mostra só o nome e se o perfil está ativo.

Resultado: os três perfis com `True`.

![f1-001](capturas/f1-001-perfis-firewall-windows.png)

```powershell
Get-CimInstance -Namespace root/SecurityCenter2 -ClassName FirewallProduct | Select-Object displayName
```

O comando pergunta à Central de Segurança se há firewall de outro fabricante, que poderia ignorar as regras. O resultado veio vazio: não há.

![f1-002](capturas/f1-002-sem-firewall-de-terceiros.png)

### 1.2 Regras de bloqueio

```powershell
$redes = "10.0.0.0/8","172.16.0.0/12","192.168.0.0/16","169.254.0.0/16","::/1","8000::/1"
```

A linha guarda em `$redes` os destinos proibidos: as redes privadas, os endereços automáticos (`169.254`) e, nas duas últimas faixas, todo o IPv6.

![f1-003](capturas/f1-003-redes-a-bloquear.png)

```powershell
foreach ($exe in "VirtualBoxVM.exe","VBoxHeadless.exe") { New-NetFirewallRule -DisplayName "LAB - Bloqueia rede de casa ($exe)" -Direction Outbound -Action Block -Profile Any -Program "C:\Program Files\Oracle\VirtualBox\$exe" -RemoteAddress $redes | Select-Object DisplayName, Enabled, Direction, Action }
```

- `foreach`: repete o comando para os dois programas que executam VMs, com e sem janela.
- `-Direction Outbound -Action Block`: bloqueia a saída.
- `-Profile Any`: vale para qualquer tipo de rede.
- `-Program` e `-RemoteAddress`: limitam a regra ao VirtualBox e às redes de `$redes`.

![f1-004](capturas/f1-004-regras-barreira-1-criadas.png)

```powershell
Get-NetFirewallRule -DisplayName "LAB - *" | ForEach-Object { $_.DisplayName; ($_ | Get-NetFirewallApplicationFilter).Program; ($_ | Get-NetFirewallAddressFilter).RemoteAddress }
```

O comando busca as regras que começam com `LAB -` e mostra o nome, o programa e as redes de cada uma. Resultado: as 6 redes gravadas nas duas regras.

![f1-005](capturas/f1-005-regras-barreira-1-conferidas.png)

### 1.3 Teste de controle

```powershell
Test-NetConnection 192.168.100.1 -Port 80
```

O comando tenta conectar à página do roteador. Resultado: `True`. As regras afetam só o VirtualBox, e o Windows continua alcançando a rede de casa.

![f1-006](capturas/f1-006-windows-alcanca-roteador.png)

## 2. VM do pfSense

```powershell
function prompt { "PS> " }
$vbm = "C:\Program Files\Oracle\VirtualBox\VBoxManage.exe"
```

- `function prompt`: encurta o começo da linha até a janela ser fechada.
- `$vbm`: guarda o caminho do programa que controla o VirtualBox. Nos comandos seguintes, o `&` executa esse programa.

### 2.1 Instalador

O Netgate Installer foi baixado e conferido na Fase 0, compactado em `.gz`. Ele foi descompactado pelo próprio PowerShell:

```powershell
$in = [IO.File]::OpenRead("$HOME\Downloads\netgate-installer-v1.2-RELEASE-amd64.iso.gz")
$out = [IO.File]::Create("$HOME\Downloads\netgate-installer-v1.2-RELEASE-amd64.iso")
$gz = New-Object IO.Compression.GZipStream($in, [IO.Compression.CompressionMode]::Decompress); $gz.CopyTo($out); $gz.Close(); $out.Close()
Get-Item "$HOME\Downloads\netgate-installer*" | Select-Object Name, Length
```

- `OpenRead` e `Create`: abrem o arquivo compactado e criam o `.iso` vazio.
- `GZipStream`: descompacta, e o `CopyTo` grava o resultado no `.iso`.
- `Get-Item`: mostra o nome e o tamanho dos dois arquivos.

Resultado: `.iso` com 1.059.239.936 bytes. A captura mostra só o último comando. Nela, o `Test-Path` com `False` mostra que a VM ainda não existia.

![f1-007](capturas/f1-007-iso-descompactado.png)

### 2.2 Criação da VM

```powershell
& $vbm createvm --name "pfSense" --ostype FreeBSD_64 --register | Out-Null
Test-Path "$HOME\VirtualBox VMs\pfSense\pfSense.vbox"
```

- `createvm ... --register`: cria a VM e a adiciona à lista do VirtualBox. O pfSense é baseado em FreeBSD.
- `Out-Null`: esconde a saída, que mostraria o caminho com o nome do usuário.
- `Test-Path`: confirma que o arquivo da VM existe. Resultado: `True`.

![f1-008](capturas/f1-008-vm-pfsense-criada.png)

```powershell
& $vbm modifyvm "pfSense" --memory 1024 --cpus 2 --ioapic on --rtc-use-utc on --graphicscontroller vmsvga --boot1 disk --boot2 dvd --boot3 none --boot4 none
```

O comando define 1 GB de RAM, 2 processadores e a ordem de boot. O disco vem antes do DVD: vazio, ele passa a vez ao instalador e, depois de instalado, inicia primeiro.

![f1-009](capturas/f1-009-vm-memoria-cpu-boot.png)

```powershell
& $vbm modifyvm "pfSense" --nic1 nat --nic2 intnet --intnet2 LAB_LAN --nic3 intnet --intnet3 LAB_SRV --nic4 intnet --intnet4 LAB_ATK --nic-type1 82540EM --nic-type2 82540EM --nic-type3 82540EM --nic-type4 82540EM
```

- `--nic1 nat`: a placa 1 é a WAN, com internet pela NAT.
- `--nic2` a `--nic4` com `intnet`: redes internas isoladas, uma para cada segmento.
- `--nic-type 82540EM`: placa Intel PRO/1000, bem suportada pelo FreeBSD.

![f1-010](capturas/f1-010-vm-quatro-placas-de-rede.png)

```powershell
& $vbm modifyvm "pfSense" --nat-localhostreachable1 off --nat-dns-host-resolver1 on
```

- `--nat-localhostreachable1 off`: impede a VM de alcançar o próprio Windows pelo endereço `10.0.2.2`.
- `--nat-dns-host-resolver1 on`: pede que os nomes sejam resolvidos pelo Windows.

As duas opções não se comportaram como o esperado; os itens 3.5 e 4.3 mostram o que aconteceu.

![f1-011](capturas/f1-011-vm-opcoes-da-nat.png)

```powershell
& $vbm createmedium disk --filename "$HOME\VirtualBox VMs\pfSense\pfSense.vdi" --size 20480 | Out-Null
& $vbm storagectl "pfSense" --name "SATA" --add sata --controller IntelAhci --portcount 2 --bootable on
& $vbm storageattach "pfSense" --storagectl "SATA" --port 0 --device 0 --type hdd --medium "$HOME\VirtualBox VMs\pfSense\pfSense.vdi"
& $vbm storageattach "pfSense" --storagectl "SATA" --port 1 --device 0 --type dvddrive --medium "$HOME\Downloads\netgate-installer-v1.2-RELEASE-amd64.iso"
```

- `createmedium disk`: cria um disco virtual de 20 GB.
- `storagectl`: adiciona um controlador SATA com duas portas.
- `storageattach`: conecta o disco na porta 0 e o instalador, como DVD, na porta 1.

![f1-012](capturas/f1-012-vm-disco-e-dvd.png)

### 2.3 Conferência

```powershell
& $vbm showvminfo "pfSense" --machinereadable | Select-String '^(ostype|memory|cpus|boot\d|nic\d|nictype\d|intnet\d)='
```

- `showvminfo --machinereadable`: mostra as configurações da VM em texto simples.
- `Select-String`: deixa só as linhas de interesse, sem os endereços MAC.

![f1-013](capturas/f1-013-vm-configuracao-conferida.png)

```powershell
& $vbm showvminfo "pfSense" --machinereadable | Select-String '^"SATA-\d-0"=' | ForEach-Object { $_.Line -replace '=".*\\', '="' }
```

O filtro mostra o que está em cada porta SATA, e o `-replace` corta o caminho e deixa só o nome do arquivo.

![f1-014](capturas/f1-014-vm-disco-e-dvd-conferidos.png)

## 3. Instalação do pfSense

### 3.1 Início

O aviso de direitos autorais foi aceito, foi escolhida a opção **Install** e o instalador passou para a configuração da rede.

![f1-015](capturas/f1-015-instalador-aviso.png)

![f1-016](capturas/f1-016-instalador-install.png)

![f1-017](capturas/f1-017-instalador-rede.png)

### 3.2 WAN

A `em0`, primeira placa da VM, foi escolhida como WAN, no modo **DHCP**.

![f1-018](capturas/f1-018-instalador-wan-em0.png)

![f1-019](capturas/f1-019-instalador-wan-dhcp.png)

### 3.3 LAN

A `em1` foi escolhida como LAN. O instalador sugere `192.168.1.1/24`, trocado pelo endereço do projeto.

![f1-020](capturas/f1-020-instalador-lan-em1.png)

![f1-021](capturas/f1-021-instalador-lan-padrao.png)

Foram definidos o IP `10.10.10.1` e a faixa do DHCP, de `10.10.10.100` a `10.10.10.200`.

![f1-022](capturas/f1-022-instalador-lan-ip.png)

![f1-023](capturas/f1-023-instalador-dhcp-inicio.png)

![f1-024](capturas/f1-024-instalador-dhcp-fim.png)

![f1-025](capturas/f1-025-instalador-lan-conferida.png)

![f1-026](capturas/f1-026-instalador-placas-conferidas.png)

### 3.4 Erro de conexão com a Netgate

O instalador baixa o pfSense pela internet e parou em `Cannot reach the Netgate Servers`.

![f1-027](capturas/f1-027-instalador-erro-servidores-netgate.png)

A configuração da WAN foi reaberta por **Assign/Configure**, e a opção **Use local resolver** passou de `false` para `true`. Com ela, o próprio instalador resolve os nomes, sem depender do DNS da NAT. A instalação seguiu em frente.

![f1-028](capturas/f1-028-instalador-voltar-na-wan.png)

![f1-029](capturas/f1-029-instalador-wan-de-novo.png)

![f1-030](capturas/f1-030-instalador-resolver-local-false.png)

![f1-031](capturas/f1-031-instalador-resolver-local-true.png)

### 3.5 Causa do erro

```powershell
Get-Content "$HOME\VirtualBox VMs\pfSense\Logs\VBox.log" | Select-String -CaseSensitive 'NAT|DNS|Resolver|slirp' | Select-Object -First 40 | ForEach-Object { $_.Line }
```

- `Get-Content`: lê o diário da VM.
- `Select-String -CaseSensitive`: filtra as linhas sobre NAT e DNS, diferenciando maiúsculas.
- `Select-Object -First 40`: limita a saída a 40 linhas.

Resultado: apesar de `UseHostResolver (1)`, a NAT guardou `23374016` como servidor de DNS.

![f1-032](capturas/f1-032-dns-da-nat-no-log.png)

```powershell
([ipaddress]23374016).IPAddressToString
```

O comando converte o número em endereço. Resultado: `192.168.100.1`, o roteador de casa, bloqueado pela barreira 1.

![f1-033](capturas/f1-033-dns-da-nat-era-o-roteador.png)

### 3.6 Edição, disco e versão

O equipamento não tem assinatura do pfSense Plus, e foi escolhida a opção **Install CE**.

![f1-034](capturas/f1-034-instalador-install-ce.png)

Foram mantidos o sistema de arquivos ZFS e a tabela GPT. Com um disco só, o tipo é **Stripe**, sem redundância.

![f1-035](capturas/f1-035-instalador-zfs-gpt.png)

![f1-036](capturas/f1-036-instalador-stripe.png)

![f1-037](capturas/f1-037-instalador-disco-ada0.png)

![f1-038](capturas/f1-038-instalador-confirmacao.png)

A versão escolhida foi a **2.9.2**, marcada como atual.

![f1-039](capturas/f1-039-instalador-versao-2.9.2.png)

![f1-040](capturas/f1-040-instalador-log-final.png)

![f1-041](capturas/f1-041-instalador-reiniciar.png)

### 3.7 Primeiro boot

O console mostrou o pfSense 2.9.2 com a WAN em `10.0.2.15/24` e a LAN em `10.10.10.1/24`. A WAN também recebeu um IPv6 privado do VirtualBox, desligado no item 7.

![f1-042](capturas/f1-042-pfsense-console.png)

```powershell
& $vbm storageattach "pfSense" --storagectl "SATA" --port 1 --device 0 --type dvddrive --medium emptydrive
```

O `emptydrive` ejeta o instalador e deixa a unidade de DVD vazia.

![f1-043](capturas/f1-043-iso-ejetado.png)

## 4. Testes de isolamento pelo console

### 4.1 Preparação

```powershell
Test-NetConnection 127.0.0.1 -Port 135 | Select-Object RemotePort, TcpTestSucceeded
```

O comando confirma que o Windows atende na porta 135. Sem uma porta aberta do outro lado, uma falha no teste não provaria nada. Resultado: `True`.

![f1-044](capturas/f1-044-controle-porta-135-windows.png)

```powershell
function vm($t) { & $vbm controlvm "pfSense" keyboardputstring $t; & $vbm controlvm "pfSense" keyboardputscancode 1c 9c }
```

- `keyboardputstring`: digita um texto no console da VM.
- `keyboardputscancode 1c 9c`: aperta e solta a tecla Enter.

A função evita digitar direto na janela da VM, que prendia o mouse e o teclado. Com `vm "8"`, foi aberto o terminal do pfSense.

![f1-045](capturas/f1-045-funcao-vm.png)

![f1-046](capturas/f1-046-pfsense-shell.png)

### 4.2 Internet, roteador e DNS

```sh
nc -zv -w 3 1.1.1.1 443
nc -zv -w 3 192.168.100.1 80
host netgate.com
```

- `nc`: tenta abrir uma conexão. O `-z` só testa a porta, o `-v` mostra o resultado e o `-w 3` desiste depois de 3 segundos.
- `host`: consulta o DNS.

Resultado: internet funcionando, roteador de casa recusado e nomes resolvidos.

![f1-047](capturas/f1-047-console-internet-ok.png)

![f1-048](capturas/f1-048-console-roteador-bloqueado.png)

![f1-049](capturas/f1-049-console-dns-ok.png)

### 4.3 Falha no isolamento: o pfSense alcançava o Windows

```sh
nc -zv -w 3 10.0.2.2 135
```

O `10.0.2.2` é o endereço do Windows visto pela NAT. O teste deveria falhar, mas a conexão foi aceita.

![f1-050](capturas/f1-050-console-10.0.2.2-aberto.png)

```powershell
Get-Content "$HOME\VirtualBox VMs\pfSense\Logs\VBox.log" | Select-String 'LocalhostReachable' | ForEach-Object { $_.Line }
```

O comando procura no diário da VM a opção que controla esse acesso. Resultado: `(1)`, ou seja, ligada, apesar do `--nat-localhostreachable1 off` do item 2.2. É o comportamento descrito na issue #894 do VirtualBox.

![f1-051](capturas/f1-051-localhostreachable-1.png)

Com a VM desligada, o valor foi gravado diretamente na configuração dela:

```powershell
& $vbm setextradata "pfSense" "VBoxInternal/Devices/e1000/0/LUN#0/Config/LocalhostReachable" 0
& $vbm getextradata "pfSense" "VBoxInternal/Devices/e1000/0/LUN#0/Config/LocalhostReachable"
```

- `setextradata`: grava uma opção interna, que é lida toda vez que a VM liga.
- `getextradata`: mostra o valor gravado.

![f1-052](capturas/f1-052-setextradata-localhostreachable.png)

Com a VM ligada de novo, o diário mostrou `(0)`, o acesso ao `10.0.2.2` falhou por tempo esgotado e a internet continuou funcionando.

![f1-053](capturas/f1-053-localhostreachable-0.png)

![f1-054](capturas/f1-054-console-10.0.2.2-bloqueado.png)

![f1-055](capturas/f1-055-console-internet-depois-da-correcao.png)

No dia seguinte, depois de o VirtualBox ser fechado, o diário e o teste deram o mesmo resultado.

![f1-056](capturas/f1-056-localhostreachable-0-dia-seguinte.png)

![f1-057](capturas/f1-057-console-10.0.2.2-bloqueado-dia-seguinte.png)

### 4.4 Snapshot

```powershell
& $vbm snapshot "pfSense" take "pfsense-instalado" --description "pfSense 2.9.2 instalado, isolamento testado, LocalhostReachable=0" | Out-Null
& $vbm snapshot "pfSense" list --machinereadable | Select-String '^SnapshotName'
```

- `snapshot ... take`: cria um ponto de retorno com a VM desligada.
- `snapshot ... list`: lista os snapshots, e o filtro deixa só os nomes.

![f1-058](capturas/f1-058-snapshot-pfsense-instalado.png)

## 5. Kali

### 5.1 Importação

```powershell
tar -xf "$HOME\Downloads\kali-linux-2026.3-virtualbox-amd64.7z" -C "$HOME\VirtualBox VMs"
Get-ChildItem "$HOME\VirtualBox VMs\kali-linux-*\*" | Select-Object Name, Length
```

- `tar -xf`: extrai a imagem oficial, conferida na Fase 0; o `-C` define a pasta de destino.
- `Get-ChildItem`: lista os arquivos extraídos.

![f1-059](capturas/f1-059-kali-descompactada.png)

```powershell
$k = (Get-ChildItem "$HOME\VirtualBox VMs\kali-linux-*\*.vbox").FullName
& $vbm registervm $k
& $vbm list vms | ForEach-Object { $_ -replace ' \{.*\}', '' }
& $vbm modifyvm "kali-linux-2026.3-virtualbox-amd64" --name "Kali"
& $vbm modifyvm "Kali" --memory 2048 --cpus 2 --nic1 intnet --intnet1 LAB_LAN --nic2 none
```

- `$k` e `registervm`: localizam o arquivo da VM e a adicionam ao VirtualBox.
- `list vms`: lista as VMs; o `-replace` esconde os identificadores.
- `modifyvm`: troca o nome e define 2 GB de RAM, 2 processadores e uma placa só, na `LAB_LAN`. A Kali não tem outro caminho além do pfSense.

![f1-060](capturas/f1-060-kali-registrada-e-ajustada.png)

```powershell
& $vbm showvminfo "Kali" --machinereadable | Select-String '^(name|memory|cpus|nic\d|intnet\d)='
```

O comando confere o nome, a memória, os processadores e as placas de rede.

![f1-061](capturas/f1-061-kali-configuracao-conferida.png)

### 5.2 Primeiro acesso e endereço IP

![f1-062](capturas/f1-062-kali-primeiro-login.png)

```bash
ip -4 -br a
```

O comando mostra os endereços IPv4 em formato curto. Resultado: `10.10.10.100/24`, entregue pelo DHCP do pfSense.

![f1-063](capturas/f1-063-kali-ip-por-dhcp.png)

### 5.3 Teclado, fuso e senha

```bash
sudo sed -i 's/^XKBMODEL=.*/XKBMODEL="abnt2"/; s/^XKBLAYOUT=.*/XKBLAYOUT="br"/' /etc/default/keyboard
grep XKB /etc/default/keyboard
setxkbmap -model abnt2 -layout br
```

- `sed -i`: troca o modelo e o idioma do teclado no arquivo de configuração.
- `grep`: confere as linhas alteradas.
- `setxkbmap`: aplica o teclado na sessão atual, sem reiniciar.

O teste com `/`, `?` e `ç` confirmou o teclado ABNT2.

![f1-064](capturas/f1-064-kali-teclado-abnt2.png)

![f1-065](capturas/f1-065-kali-teclado-conferido.png)

![f1-066](capturas/f1-066-kali-teclado-na-sessao.png)

![f1-067](capturas/f1-067-kali-teclado-teste.png)

```bash
sudo timedatectl set-timezone America/Sao_Paulo
timedatectl
```

O primeiro comando define o fuso de Brasília, e o segundo mostra a hora e o fuso em uso.

![f1-068](capturas/f1-068-kali-fuso.png)

```bash
passwd
```

O comando troca a senha padrão da imagem.

![f1-069](capturas/f1-069-kali-senha-trocada.png)

### 5.4 Snapshot

```powershell
& $vbm snapshot "Kali" take "kali-configurada" --description "Kali 2026.3 na LAB_LAN, ABNT2, fuso de Brasilia, senha trocada" | Out-Null
& $vbm snapshot "Kali" list --machinereadable | Select-String '^SnapshotName'
```

Os comandos são os mesmos do item 4.4, agora para a Kali desligada.

![f1-070](capturas/f1-070-snapshot-kali-configurada.png)

## 6. Primeiro acesso à interface web

Pela Kali, foi aberto `https://10.10.10.1`. O navegador avisa sobre o certificado porque ele é criado pelo próprio pfSense. O acesso inicial usa o usuário e a senha padrão, e o painel alerta para isso.

![f1-071](capturas/f1-071-pfsense-login-web.png)

![f1-072](capturas/f1-072-assistente-inicio.png)

No assistente, foram definidos:

| Tela | Configuração |
| :--- | :--- |
| General Information | Hostname `pfSense`, domínio `home.arpa`, DNS vazios e *Override DNS* desmarcado |
| Time Server | `2.pfsense.pool.ntp.org`, fuso `America/Sao_Paulo` |
| WAN | DHCP, com os bloqueios de redes privadas e *bogons* ligados |
| LAN | `10.10.10.1/24` |
| Admin Password | Senha padrão trocada (tela não capturada) |

![f1-073](capturas/f1-073-assistente-nome-dominio-dns.png)

![f1-074](capturas/f1-074-assistente-hora.png)

![f1-075](capturas/f1-075-assistente-wan-dhcp.png)

![f1-076](capturas/f1-076-assistente-wan-bloqueios.png)

![f1-077](capturas/f1-077-assistente-lan.png)

![f1-078](capturas/f1-078-assistente-reload.png)

![f1-079](capturas/f1-079-assistente-concluido.png)

Depois do assistente, o alerta da senha padrão não apareceu mais.

![f1-080](capturas/f1-080-painel-sem-aviso-de-senha.png)

## 7. IPv6 desligado

Em Interfaces → WAN, **IPv6 Configuration Type** foi alterado para **None**. A LAN já estava em **None**.

![f1-081](capturas/f1-081-ipv6-wan-none.png)

![f1-082](capturas/f1-082-ipv6-wan-aplicado.png)

![f1-083](capturas/f1-083-ipv6-lan-none.png)

Em System → Advanced → Networking, a opção **Allow IPv6** foi desmarcada, o que bloqueia todo o tráfego IPv6 no firewall.

![f1-084](capturas/f1-084-ipv6-bloqueado.png)

![f1-085](capturas/f1-085-ipv6-bloqueio-salvo.png)

No painel, a WAN passou a mostrar só `10.0.2.15`.

![f1-086](capturas/f1-086-painel-wan-sem-ipv6.png)

## 8. Barreira 2: regra no pfSense

### 8.1 Teste antes da regra

```bash
nc -nzv -w 3 1.1.1.1 443
nc -nzv -w 3 192.168.100.1 80
```

As opções são as do item 4.2, com o `-n`, que usa só o número do IP, sem consultar o DNS. Resultado: internet `open` e roteador `Connection refused`, ainda por causa da barreira 1.

![f1-087](capturas/f1-087-kali-testes-antes-da-regra.png)

### 8.2 Alias

Em Firewall → Aliases → IP, foi criado o alias `REDES_PROIBIDAS`, do tipo **Network(s)**, com `192.168.100.0/24` (rede de casa) e `10.0.2.0/24` (rede da NAT).

![f1-088](capturas/f1-088-alias-redes-proibidas.png)

![f1-089](capturas/f1-089-alias-aplicado.png)

### 8.3 Regra flutuante

Em Firewall → Rules → Floating, foi criada a regra:

| Campo | Valor | Motivo |
| :--- | :--- | :--- |
| Action | Block | Descarta sem responder |
| Quick | Marcado | A regra vale na hora, sem que outra libere depois |
| Interface e Direction | LAN, `in` | Tráfego que entra no pfSense vindo da LAN |
| Address Family e Protocol | IPv4, Any | Qualquer protocolo; o IPv6 já está bloqueado |
| Destination | `REDES_PROIBIDAS` | As duas redes do alias |
| Log | Marcado | Registra cada bloqueio |
| Description | `LAB - Bloqueia rede de casa` | Identifica a regra no registro |

![f1-090](capturas/f1-090-regra-barreira-2-parte-1.png)

![f1-091](capturas/f1-091-regra-barreira-2-parte-2.png)

![f1-092](capturas/f1-092-regra-barreira-2-aplicada.png)

### 8.4 Teste depois da regra

```bash
nc -nzv -w 3 1.1.1.1 443
nc -nzv -w 3 192.168.100.1 80
nc -nzv -w 3 10.0.2.2 135
```

Resultado: internet `open`; roteador e Windows com `Connection timed out`. A mudança de `refused` para `timed out` mostra que o pedido passou a ser descartado pelo pfSense, antes de chegar à barreira 1.

![f1-093](capturas/f1-093-kali-testes-depois-da-regra.png)

### 8.5 Registro dos bloqueios

Em Status → System Logs → Firewall, o filtro pela origem `10.10.10.100` mostrou 7 bloqueios com o nome da regra: 4 para `192.168.100.1:80` e 3 para `10.0.2.2:135`. As linhas se repetem porque a Kali tenta de novo antes de desistir.

![f1-094](capturas/f1-094-registro-dos-bloqueios.png)

### 8.6 Dois avisos no registro do sistema

Os horários apareciam 3 horas adiantados: o teste das 18:05 foi registrado às 21:05. Depois da troca do fuso no assistente, os programas já abertos continuaram em UTC, e só os novos usavam o horário de Brasília. Na captura, a linha das `17:39:35` está entre as das `20:38` e `20:46`.

![f1-095](capturas/f1-095-registro-com-dois-fusos.png)

O registro também mostrava o `unbound`, serviço de DNS do pfSense, com `bind: address already in use`, no momento em que a mudança na WAN foi aplicada. A causa provável é uma segunda cópia do serviço aberta com a primeira ainda ativa.

![f1-096](capturas/f1-096-unbound-porta-em-uso.png)

```bash
host netgate.com 10.10.10.1
```

O comando consulta o nome diretamente no pfSense. Resultado: o DNS respondeu normalmente.

![f1-097](capturas/f1-097-dns-do-pfsense-ok.png)

## 9. Acesso ao painel pelo Windows

### 9.1 Regra na WAN

Em Firewall → Rules → WAN, foi liberado só o acesso do host (`10.0.2.2`) ao próprio pfSense (`WAN address`), por TCP, na porta 443.

![f1-098](capturas/f1-098-regra-painel-parte-1.png)

![f1-099](capturas/f1-099-regra-painel-parte-2.png)

![f1-100](capturas/f1-100-regra-painel-aplicada.png)

Em Interfaces → WAN, a opção **Block private networks** foi desmarcada: o `10.0.2.2` é um endereço privado e seria recusado antes da regra. A WAN continua aceitando só o que uma regra libera.

![f1-101](capturas/f1-101-wan-aceita-redes-privadas.png)

![f1-102](capturas/f1-102-wan-aplicada.png)

### 9.2 Porta no VirtualBox

O pfSense foi desligado em Diagnostics → Halt System.

![f1-103](capturas/f1-103-pfsense-halt.png)

```powershell
& $vbm modifyvm "pfSense" --nat-pf1 "painel,tcp,127.0.0.1,8443,,443"
& $vbm showvminfo "pfSense" --machinereadable | Select-String '^Forwarding'
```

- `--nat-pf1`: redireciona uma porta do Windows para a placa 1 da VM.
- `painel,tcp,127.0.0.1,8443,,443`: nome, protocolo, endereço e porta no Windows, IP da VM (vazio) e porta na VM. O `127.0.0.1` limita o acesso ao próprio computador.

![f1-104](capturas/f1-104-passagem-8443-criada.png)

```powershell
& $vbm startvm "pfSense"
Get-Content "$HOME\VirtualBox VMs\pfSense\Logs\VBox.log" | Select-String 'LocalhostReachable' | ForEach-Object { $_.Line }
```

O `startvm` liga a VM, e o segundo comando repete a conferência do item 4.3. Resultado: `(0)`, com o isolamento mantido.

![f1-105](capturas/f1-105-pfsense-ligado-isolamento-ok.png)

### 9.3 Login pelo Windows

O painel abriu em `https://127.0.0.1:8443`.

![f1-106](capturas/f1-106-painel-pelo-windows.png)

Em Status → System Logs, o login aparece com a origem `10.0.2.2`. O horário também ficou certo depois do reinício.

![f1-107](capturas/f1-107-login-pelo-windows.png)

## 10. Conferência final

Depois de o computador ser desligado e ligado, o isolamento foi conferido mais uma vez. Resultado: `(0)`.

![f1-108](capturas/f1-108-localhostreachable-0-depois-de-desligar-o-pc.png)

```powershell
Get-NetTCPConnection -LocalPort 8443 -State Listen | Select-Object LocalAddress, LocalPort, State
```

O comando mostra em que endereço o Windows atende a porta 8443. Resultado: só `127.0.0.1`; os outros aparelhos da casa não alcançam o painel.

![f1-109](capturas/f1-109-porta-8443-so-local.png)

```powershell
& $vbm list vms | ForEach-Object { $v = $_.Split('"')[1]; $v; & $vbm showvminfo $v --machinereadable | Select-String '^nic\d="(?!none)' | ForEach-Object { "  " + $_.Line } }
```

- `Split('"')[1]`: separa o nome de cada VM.
- `'^nic\d="(?!none)'`: mostra só as placas em uso.

Resultado: nenhuma VM em Host-only, e a SRV-MONITORAMENTO é a única em Bridge. Ela fica desligada até sair dele, na Fase 2.

![f1-110](capturas/f1-110-placas-de-rede-das-vms.png)

```powershell
& $vbm list runningvms
```

O comando lista as VMs ligadas. O resultado vazio confirma que todas estavam desligadas antes do snapshot.

![f1-111](capturas/f1-111-vms-desligadas.png)

```powershell
& $vbm snapshot "pfSense" take "pfsense-configurado" --description "pfSense 2.9.2 com barreira 2, IPv6 desligado e painel pelo Windows" | Out-Null
& $vbm snapshot "pfSense" list --machinereadable | Select-String '^SnapshotName'
```

O estado final do pfSense foi guardado no snapshot `pfsense-configurado`.

![f1-112](capturas/f1-112-snapshot-pfsense-configurado.png)

![f1-113](capturas/f1-113-snapshots-do-pfsense.png)
