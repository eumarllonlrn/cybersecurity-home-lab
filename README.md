# 🛡️ Home lab de Cibersegurança

Home lab em que pratico fundamentos de **Linux** e **Blue Team (SOC)** em uma máquina virtual isolada. Neste repositório, documento como montei o home lab, os problemas que resolvi durante a configuração e os exercícios que faço ao longo dos meus estudos de Cibersegurança.

## 🖥️ Ambiente do home lab

| Componente | Detalhes |
| :-- | :-- |
| Máquina hospedeira | Windows 11 · Lenovo IdeaPad Slim 3 (Ryzen 7 7735HS, 16 GB RAM) |
| Hipervisor | Oracle VirtualBox 7.2 |
| Sistema operacional convidado | Ubuntu Desktop 24.04 LTS |
| Recursos da VM | 4 GB de RAM · 2 vCPUs · disco de 35 GB com alocação dinâmica |
| Rede | NAT |
| Recuperação | Snapshot da instalação limpa e atualizada |

## 📂 Conteúdo

| # | Seção | O que aborda |
| :-- | :-- | :-- |
| 01 | [Configuração do home lab](01-lab-setup/) | Criação da VM, instalação do Ubuntu, atualizações, Guest Additions e snapshots |
| 02 | [Resolução de problemas](02-troubleshooting/) | Problemas que encontrei durante a configuração e como os resolvi |
| 03 | [Fundamentos de Linux](03-linux-basics/) | Navegação, arquivos e permissões de arquivos (`chmod`, princípio do menor privilégio) |
| 04 | [Investigação de logs](04-log-investigation/) | Leitura de `auth.log` e investigação de uma tentativa simulada de brute-force |

## 🧠 Competências praticadas

- Virtualização com VirtualBox (recursos da VM, snapshots e Guest Additions)
- Linha de comando do Linux (`pwd`, `ls`, `cd`, `mkdir`, `touch`, `echo`, `cat`, `grep`, `tail`, `wc`)
- Permissões de arquivos, notação simbólica (`rwx`) e numérica (`600`, `775`) e princípio do menor privilégio
- Análise de logs com `grep`, `tail` e pipes (`|`)
- Fluxo básico de investigação para organizar o caso, coletar evidências, contar eventos e proteger as evidências
- Resolução de conflitos de virtualização no Windows e de problemas com pacotes ausentes no Linux

## 🗺️ Plano de evolução

- [x] **Home lab v1:** VM com Ubuntu, fundamentos de Linux e primeira investigação de logs
- [ ] Usuários, grupos e privilégios de `sudo`
- [ ] VM com Kali Linux
- [ ] **Home lab v2:** firewall pfSense/OPNsense entre as VMs
- [ ] **Laboratório de SOC:** SIEM Wazuh com Sysmon em uma VM com Windows

## 👤 Autor

**Marllon Lorran** · Estudante de Cibersegurança · [LinkedIn](https://www.linkedin.com/in/eumarllonlrn/) · [GitHub](https://github.com/eumarllonlrn)
