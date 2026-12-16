**# Semana 1 — Protocolos de Identidade e Arquitetura Entra ID

## Dia 1 — SAML 2.0, OAuth 2.0, OpenID Connect (OIDC) e JWT

### AuthN vs. AuthZ
* **Autenticação (AuthN):** Provar *quem* é o usuário (ex.: credenciais + MFA).
* **Autorização (AuthZ):** Definir *o que* esse usuário ou aplicação pode acessar depois de autenticado.

### Comparativo de Protocolos Federados
| Protocolo | Papel Principal | Formato | Uso Corporativo Comum |
| :--- | :--- | :--- | :--- |
| **SAML 2.0** | Autenticação (SSO) e autorização básica | XML | Workforce IAM (Entra ID / Okta integrados a ERPs e sistemas web legados) |
| **OAuth 2.0** | Apenas autorização delegada (não autentica usuário) | JSON | Permitir que um app ou script consuma uma API sem receber a senha do usuário |
| **OpenID Connect (OIDC)** | Autenticação (SSO) sobre OAuth 2.0 | JSON / JWT | Apps mobile, SPAs, CIAM (Keycloak / Cognito) e login moderno |

### Tokens e Impacto em Resposta a Incidentes (Security+)
* **ID Token (OIDC):** Identidade do usuário para a aplicação cliente (AuthN).
* **Access Token:** Credencial temporária (~1h) com escopos de acesso para APIs (AuthZ).
* **Refresh Token:** Credencial de longa duração usada para emitir novos Access Tokens sem novo login.
* **Lição de Contenção:** Em caso de comprometimento de conta (ex.: phishing AiTM), apenas redefinir a senha não expulsa o atacante imediatamente. É obrigatório **revogar sessões/Refresh Tokens ativos** (`Revoke-MgUserSignInSession` no Microsoft Graph) e contar com **Continuous Access Evaluation (CAE)**.

### Anatomia e Risco do JWT (JWS)
* Estrutura: `Header.Payload.Signature`.
* **Codificação ≠ Criptografia:** Header e Payload usam Base64Url (qualquer pessoa pode decodificar e ler). Nunca armazenar dados sensíveis no payload de um JWT padrão.
* A **Signature** garante **Integridade** e **Autenticidade**, não **Confidencialidade** (que exigiria JWE + TLS).
