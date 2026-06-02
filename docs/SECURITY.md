# Política de Segurança — fat-tech-voz-panel

## Modelo de ameaça

1. **API key ElevenLabs vazando** — se hardcoded no front (NUNCA fazer).
2. **`agent-id` exposto publicamente** — não é segredo per se, mas pode ser abusado.
3. **Supply chain Vite/React** — deps transitivas.
4. **XSS no painel** — se exibir mensagens do agente sem sanitização.

## Mitigações

- API key ElevenLabs **nunca** no client. Sempre via backend proxy.
- `.env.example` documenta vars sem valor.
- `.gitignore` blocking `.env*`.
- CI roda `npm audit --audit-level=moderate`.
- gitleaks + grep custom no CI procura padrões de secret.
- Conteúdo do agente: o widget Convai já sanitiza.

## Reportar

- Email: walfredonetto@gmail.com (`[fat-tech-voz-panel SECURITY]`)
- WhatsApp: [wa.me/15559098369](https://wa.me/15559098369)
- GitHub Security Advisories: [security/advisories/new](https://github.com/ShunWalChin/fat-tech-voz-panel/security/advisories/new)
