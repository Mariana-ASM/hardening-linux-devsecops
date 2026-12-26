# Hardening e Auditoria de Servidores Linux

Atividade prática do módulo **DevSecOps e Segurança da Infra** focada na implementação de medidas de *hardening* (endurecimento) e auditoria de segurança em um servidor **Ubuntu Server 22.04 LTS**, provisionado localmente com **Vagrant** e **VirtualBox**.

---

## Resultados da Auditoria (Lynis 3.0.7)

| Indicador | Antes do Hardening | Depois do Hardening | Evolução |
|---|---:|---:|---|
| **Hardening Index** | `59` | **`74`** | **+15 pontos (+25,4%)** |
| **Avisos (Warnings)** | `2` | **`0`** | **100% eliminados** |
| **Sugestões (Suggestions)** | `50` | **`39`** | **-11 sugestões (-22%)** |
| **Testes Realizados** | `254` | `255` | +1 teste |

---

## Medidas de Segurança Implementadas

1. **Provisionamento Seguro & Snapshot Inicial:** VM Ubuntu Server 22.04.5 LTS (`ubuntu/jammy64`) com 2 vCPUs, 2 GB RAM, interface privada Host-Only (`192.168.56.10`) e snapshot `inicial` salvo antes das alterações.
2. **Inventário e Redução da Superfície de Ataque (Etapa 1):** levantamento de portas/processos (`ss -tulpn`), serviços ativos (`systemctl`) e remoção dos clientes legados em texto claro `telnet`, `ftp` e `tnftp`.
3. **Hardening do SSH (Etapa 2):** criação do usuário administrativo `mariana` (grupo `sudo`), autenticação exclusiva por chave assimétrica **Ed25519**, bloqueio de `root` e de autenticação por senha (`PermitRootLogin no`, `PasswordAuthentication no`, `MaxAuthTries 3`, `AllowUsers mariana` e parâmetros adicionais recomendados pelo Lynis), validados com `sshd -t`, `sshd -T` e testes reais de bloqueio/acesso.
4. **Firewall UFW (Etapa 3):** política padrão `deny (incoming)` e `allow (outgoing)`, liberando exclusivamente a porta `22/tcp` (SSH).
5. **Proteção contra Força Bruta com Fail2ban (Etapa 4):** jail `[sshd]` configurada em `/etc/fail2ban/jail.local` com `maxretry = 3`, `findtime = 10m` e `bantime = 1h`.
6. **Atualizações Automáticas de Segurança (Etapa 5):** `unattended-upgrades` habilitado e validado com aplicação real de patches críticos e conferência de logs em `/var/log/unattended-upgrades/`.
7. **Princípio do Menor Privilégio (Etapa 6):** operação administrativa via conta nominal com `sudo` e diretório restrito `/srv/confidencial` protegido com `chown` e `chmod` (`700`/`600`), comprovando bloqueio (`Permission denied`) a outros usuários locais.
8. **Auditoria Comparativa com Lynis (Etapa 7):** comparação detalhada entre os relatórios antes e depois do hardening e análise de recomendações implementadas e futuras para produção.

---

## Estrutura do Repositório

```text
.
├── Relatorio_Hardening_Linux_Mariana_Monteiro.pdf   # Relatório completo da entrega (15 páginas)
├── relatorio-hardening.html                         # Fonte HTML utilizada na geração do PDF
├── Vagrantfile                                      # Definição da VM Ubuntu 22.04 LTS + rede privada
├── evidencias/                                      # 15 capturas de tela reais das execuções
├── lynis-antes.txt                                  # Saída completa da auditoria inicial do Lynis
├── lynis-depois.txt                                 # Saída completa da auditoria final do Lynis
├── lynis-report-antes.dat                           # Dados estruturados do Lynis (antes)
├── lynis-report-depois.dat                          # Dados estruturados do Lynis (depois)
└── Prática_ Hardening Linux.pdf                     # Enunciado original da atividade
```

---

## Como Reproduzir o Ambiente

Pré-requisitos: **Vagrant** e **Oracle VirtualBox**.

```bash
vagrant up
vagrant snapshot save inicial
vagrant ssh
```

---

**Autora:** Mariana Monteiro
