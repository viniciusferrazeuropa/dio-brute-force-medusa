# 🔐 Segurança Cibernética – Brute Force com Kali Linux e Medusa

## 📌 Sobre o projeto

Este projeto foi desenvolvido como parte de um desafio de aprendizagem da plataforma DIO, com o objetivo de compreender ataques de força bruta, ferramentas de auditoria de segurança e mecanismos de proteção contra tentativas de acesso não autorizado.

O projeto possui caráter educacional e documental, abordando cenários de testes em ambientes controlados e intencionalmente vulneráveis.

## 🎯 Objetivos

- Compreender o funcionamento de ataques de força bruta.
- Conhecer as funcionalidades da ferramenta Medusa.
- Entender a importância da enumeração de serviços.
- Identificar vulnerabilidades relacionadas à autenticação.
- Estudar mecanismos de prevenção e mitigação.
- Desenvolver habilidades de documentação técnica.

## 🛠️ Ferramentas estudadas

| Ferramenta | Finalidade |
|---|---|
| Kali Linux | Sistema operacional voltado à segurança da informação |
| Medusa | Auditoria de mecanismos de autenticação |
| Metasploitable 2 | Ambiente intencionalmente vulnerável |
| DVWA | Aplicação web vulnerável para estudos |
| Nmap | Mapeamento de redes e serviços |
| VirtualBox | Virtualização de ambientes de testes |
| GitHub | Documentação e compartilhamento do projeto |

## 🖥️ Arquitetura proposta

O ambiente de laboratório consiste em duas máquinas virtuais conectadas por uma rede isolada.

```text
VirtualBox
    |
    +-- Rede Host-Only
          |
          +-- Kali Linux
          |     Ferramentas de auditoria
          |
          +-- Metasploitable 2
                FTP / SMB / DVWA
```

O isolamento do ambiente é importante para impedir que os testes afetem sistemas externos ou dispositivos de terceiros.

## 🔎 Conceitos estudados

### Ataque de força bruta

Consiste na realização de múltiplas tentativas de autenticação para identificar uma combinação válida de credenciais.

### Ataque de dicionário

Utiliza uma lista previamente definida de possíveis senhas, conhecida como wordlist.

### Password Spraying

Consiste em testar uma quantidade reduzida de senhas contra diferentes contas de usuários.

### Enumeração

Processo de coleta de informações detalhadas sobre serviços, usuários, grupos e recursos disponíveis em um sistema.

## 🧪 Cenários de estudo

### Cenário 1 – Serviço FTP

**Objetivo:** compreender os riscos relacionados ao uso de credenciais fracas em serviços de transferência de arquivos.

**Riscos identificados teoricamente:**

- Acesso indevido a arquivos.
- Exposição de informações confidenciais.
- Alteração ou exclusão de documentos.
- Transmissão de credenciais sem criptografia no FTP convencional.

**Medidas de proteção:**

- Substituição do FTP por SFTP.
- Utilização de senhas fortes.
- Restrição de acesso por rede.
- Monitoramento de tentativas de autenticação.

### Cenário 2 – Autenticação Web (DVWA)

**Objetivo:** estudar vulnerabilidades em formulários de autenticação de aplicações web.

**Riscos identificados teoricamente:**

- Ausência de limitação de tentativas.
- Utilização de senhas previsíveis.
- Ausência de autenticação multifator.
- Comprometimento de contas.

**Medidas de proteção:**

- Implementação de MFA.
- Limitação de tentativas de autenticação.
- Monitoramento de atividades suspeitas.
- Bloqueio temporário ou progressivo de tentativas excessivas.

### Cenário 3 – Serviço SMB

**Objetivo:** compreender os riscos associados à autenticação e ao compartilhamento de recursos em redes corporativas.

**Riscos identificados teoricamente:**

- Exposição de arquivos compartilhados.
- Comprometimento de contas.
- Movimentação lateral.
- Acesso indevido a recursos corporativos.

**Medidas de proteção:**

- Desativação de versões obsoletas, como SMBv1.
- Aplicação de políticas de senhas.
- Segmentação de redes.
- Princípio do menor privilégio.
- Monitoramento dos logs de autenticação.

## 📝 Exemplo de wordlist didática

Exemplo fictício de senhas previsíveis para demonstrar a importância de políticas de segurança:

```text
123456
password
admin123
teste123
qwerty
```

Esses exemplos ilustram combinações que não devem ser utilizadas em ambientes reais.

## 🛡️ Recomendações de segurança

| Medida | Benefício |
|---|---|
| Senhas fortes e exclusivas | Dificulta tentativas de adivinhação |
| MFA | Reduz o risco associado ao comprometimento de senhas |
| Rate limiting | Limita tentativas automatizadas |
| Monitoramento de logs | Auxilia na identificação de ataques |
| Segmentação de rede | Reduz o alcance de incidentes |
| Atualizações de segurança | Corrige vulnerabilidades conhecidas |
| Menor privilégio | Reduz o impacto de contas comprometidas |
| Treinamento de usuários | Fortalece a cultura de segurança |

## 📊 Resultados esperados

| Cenário | Vulnerabilidade estudada | Mitigação principal |
|---|---|---|
| FTP | Credenciais fracas | Senhas fortes e SFTP |
| DVWA | Tentativas excessivas de login | MFA e rate limiting |
| SMB | Password Spraying | Políticas de autenticação e monitoramento |

Os resultados apresentados são teóricos. Não representam evidências de ataques efetivamente executados.

## 📚 Aprendizados

Durante o desenvolvimento deste estudo, foi possível compreender a importância das políticas de autenticação, do monitoramento de eventos de segurança e da utilização de ferramentas de auditoria em ambientes autorizados.

Também foi possível identificar como a combinação de controles preventivos e mecanismos de detecção contribui para reduzir os riscos de comprometimento de sistemas.

## ⚠️ Aviso legal e ético

Este projeto possui finalidade exclusivamente educacional.

Testes de segurança devem ser realizados apenas em ambientes próprios ou mediante autorização expressa dos responsáveis.

## 🔗 Referências

- [Kali Linux](https://www.kali.org/)
- [Medusa](http://www.foofus.net/jmk/medusa/medusa.html)
- [Nmap](https://nmap.org/book/)
- [DVWA](https://github.com/digininja/DVWA)
- [OWASP](https://owasp.org/)
- [DIO](https://www.dio.me/)

## 👨‍💻 Autor

Vinicius Jesus Ferraz

Projeto desenvolvido para fins de aprendizagem e aprimoramento de conhecimentos em segurança cibernética.
