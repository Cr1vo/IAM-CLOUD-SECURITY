# IAM & Cloud Security — Laboratórios Práticos

Repositório dedicado à documentação de laboratórios práticos, arquiteturas de defesa, scripts de auditoria e playbooks de resposta a incidentes com foco em **Identity and Access Management (IAM)**, **Cloud Security (Microsoft Entra ID / Azure / AWS)**.

## Foco Técnico
* **Arquitetura de Identidade:** Zero Trust, AAA (AuthN/AuthZ/Accounting), RBAC/ABAC e ciclo de vida (JML)
* **Protocolos:** Kerberos, NTLM, LDAP/LDAPS, SAML 2.0, OAuth 2.0, OpenID Connect (OIDC) e JWT
* **Identidade Híbrida & Nuvem:** Active Directory, Microsoft Entra ID, Acesso Condicional, PIM e contas Break-Glass
* **Detecção e Automação:** Windows Event Logs, KQL, PowerShell (`Microsoft.Graph`) e auditoria de domínio (SPF/DKIM/DMARC/TLS)

## Estrutura do Repositório

| Módulo | Foco | Status |
| :--- | :--- | :--- |
| `semana-01` | Fundação Security+, Controles de Segurança, Zero Trust e AAA | Em andamento |
| `semana-02` | Criptografia, PKI/TLS, SAML/OAuth/OIDC e Projeto Auditor de Domínio | Planejado |
| `semana-03` | Active Directory, Kerberos vs. NTLM e Caça em Windows Event Logs | Planejado |
| `semana-04` | Microsoft Entra ID, Identidade Híbrida, Break-Glass e Projeto de Defesa | Planejado |

## Projetos em Destaque
* **Projeto 1 — Auditor Automatizado de Postura de Domínio (PowerShell):** Validação de SPF, DMARC e validade de certificados TLS *(em construção)*
* **Projeto 2 — Arquitetura e Playbook de Defesa em Identidade Híbrida:** Hardening de AD + Entra ID, matriz de riscos e resposta a conta comprometida *(em construção)*
