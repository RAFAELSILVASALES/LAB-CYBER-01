# Cyber Home Lab — Kali Linux + Ubuntu no VirtualBox

Laboratório isolado de cibersegurança criado para praticar descoberta de hosts e serviços, análise de tráfego web, firewall e correlação de evidências.

> Material de referência: `Cyber_Home_Lab_Command_Cheat_Sheet.pdf`
>
> Todos os testes foram realizados somente em máquinas virtuais próprias, em rede isolada.

## Objetivo

Montar um ambiente seguro de estudo com uma máquina de teste e uma máquina defensora, seguindo o ciclo:

**scan → observe → explain**

Ou seja: gerar o tráfego a partir do Kali, observar as evidências no Ubuntu e explicar o que aconteceu.

## Ambiente utilizado

| Componente | Papel | Endereço IP |
|---|---|---|
| Kali Linux | Máquina de teste | `192.168.56.10` |
| Ubuntu | Servidor / defensor | `192.168.56.20` |
| VirtualBox | Virtualização | Rede Host-Only ou Internal Network |
| Rede do laboratório | Rede isolada | `192.168.56.0/24` |

Antes das alterações, foram criados snapshots das máquinas virtuais para permitir o retorno a um estado funcional.

## Ferramentas utilizadas

- **Nmap** — descoberta de hosts, portas e versões de serviços
- **Wireshark** — captura e análise de pacotes
- **Burp Suite** — interceptação e inspeção de requisições HTTP
- **tcpdump** — captura de tráfego pela linha de comando
- **curl** — testes de requisições web
- **Apache2** — servidor web no Ubuntu
- **UFW** — firewall do Ubuntu
- **ss** e **journalctl** — verificação de serviços e logs

## Procedimento realizado

### 1. Descoberta e verificação

No Kali, confirmei o endereço IP, testei a comunicação com o Ubuntu e realizei a descoberta de hosts e serviços:

ip -br a

ip route

ping -c 3 192.168.56.20

nmap -sn 192.168.56.0/24

nmap -sV 192.168.56.20

nmap -p 22,80 192.168.56.20


No Ubuntu, conferi os resultados pela perspectiva do defensor:

ip -br a

ss -tulpn

sudo ufw status verbose


Isso permitiu comparar a visão externa obtida pelo Nmap com os serviços realmente em escuta no Ubuntu.

### 2. Tráfego web

Instalei e iniciei o Apache2 no Ubuntu:

sudo apt update

sudo apt install apache2

sudo systemctl enable --now apache2

curl http://127.0.0.1


A partir do Kali, acessei o servidor web e analisei as respostas:

curl -I http://192.168.56.20

curl -v http://192.168.56.20


Também interceptei uma requisição com o Burp Suite, capturei o tráfego no Wireshark e acompanhei o registro no Ubuntu:

sudo tail -f /var/log/apache2/access.log


Filtros utilizados no Wireshark:

ip.addr == 192.168.56.20

tcp.port == 80

http.request


### 3. Defesa e investigação

Configurei e revisei as regras do firewall UFW no Ubuntu, controlando o acesso às portas utilizadas no laboratório:

sudo ufw default deny incoming

sudo ufw allow 22/tcp

sudo ufw allow 80/tcp

sudo ufw enable

sudo ufw status numbered


Depois, validei novamente o acesso a partir do Kali com Nmap e `curl`, comparando o comportamento antes e depois das alterações no firewall.

## Mini-labs concluídos

- **Port Truth:** iniciei o Apache no Ubuntu, escaneei o serviço pelo Kali e comprovei seu funcionamento com Nmap, `ss -tulpn` e `/var/log/apache2/access.log`.
- **Firewall Change:** controlei a porta `80/tcp` com o UFW, realizei um novo escaneamento e observei a mudança no acesso.
- **HTTP Evidence:** enviei uma requisição pelo Burp Suite e localizei a mesma atividade no Wireshark e no log de acesso do Apache.

## Evidências

- [ ] Descoberta e escaneamento com Nmap
- [ ] Serviços em escuta com `ss -tulpn`
- [ ] Requisição interceptada no Burp Suite
- [ ] Pacote HTTP capturado no Wireshark
- [ ] Registro no `/var/log/apache2/access.log`
- [ ] Regras do firewall com `sudo ufw status numbered`

As capturas estão na pasta `evidencias/`.

## Aprendizados

- O Nmap mostra o que está visível pela rede.
- O comando `ss` mostra o que realmente está em escuta no host.
- Wireshark e `tcpdump` mostram os pacotes que trafegaram.
- Os logs mostram como o serviço registrou a atividade.
- Alterações no firewall mudam a superfície exposta e devem ser validadas com um novo teste.
- Correlacionar várias fontes de evidência torna a análise mais confiável.

## Habilidades praticadas

- Virtualização com VirtualBox
- Configuração de rede isolada
- Descoberta de hosts e serviços
- Análise de tráfego HTTP
- Administração básica de servidor Linux
- Configuração de firewall com UFW
- Análise de logs
- Documentação técnica

## Conclusão

O laboratório foi concluído com comunicação funcional entre Kali e Ubuntu, identificação de serviços, funcionamento do Apache, análise de tráfego HTTP e aplicação de regras de firewall.

O principal aprendizado foi comprovar um mesmo evento por diferentes fontes: rede, pacotes, serviços e logs.

## Aviso

Este projeto tem finalidade educacional. Testes de segurança devem ser realizados apenas em sistemas próprios ou com autorização explícita.



Troque SEU-USUARIO pelo seu usuário do GitHub. Depois do push, o relatório já aparecerá formatado na página inicial do repositório.
