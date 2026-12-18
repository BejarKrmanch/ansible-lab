# Ansible-lab – automatiserad serverkonfiguration

Syftet med detta projekt är att jämföra en automatiserad konfiguration av en Linux-servermiljö med Ansible mot manuell konfiguration med avseende på tid och antalet fel. Detta är mitt examensarbete på EC Utbildning.

## Labbmiljö
| VM | Roll | IP |
|---|---|---|
| ansible-ctrl | Kontrollnod | 192.168.100.10 |
| server1–4 | Hanterade noder | 192.168.100.11–14 |

Labbmiljön består av fem VM:ar i Hyper-V, som kör Ubuntu 24.04.3 LTS och är kopplade till ett internt NAT-nät.

## Vad playbooken gör
- Uppdaterar paketlistan och alla installerade paket
- Installerar webbservern nginx
- Skapar användaren admin1 med bash som skal och medlemskap i gruppen sudo
- Sätter brandväggsregler: tillåt SSH (22/tcp) och HTTP (80/tcp), blockerar allt annat inkommande och slår på brandväggen

## Så kör du playbooken
    ansible all -i inventory.ini -m ping
    ansible-playbook -i inventory.ini setup.yml -K

## Resultat
| | Manuellt | Ansible |
|---|---|---|
| Tid | 9 min 50 s | 1 min 37 s |
| Fel enligt checklistan | 0 | 0 |

## Filer
- `setup.yml` – En playbook som beskriver vad Ansible ska göra på servrarna
- `inventory.ini` – Listan över de servrar som Ansible ska styra
