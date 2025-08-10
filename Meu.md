# Raspadinha — Sorte Total (1 a 300)

Projeto pronto para executar no Replit ou servidor Node.js.

## Valores padrão já inseridos
- Número Multicaixa Express: 929704642
- IBAN: 004000001978541710179 (já inserido)
- Senha admin padrão: troque_isto
- Contact/WhatsApp no site: +244 974 338 383
- Regra de prémio: ganho = aposta × 600 (no reveal)

## Como usar no Replit
1. Crie um novo Replit -> Import from ZIP -> selecione este ZIP.
2. Defina variável de ambiente `ADMIN_PASS` se desejar (por ex. `minhasenha123`) ou deixe `troque_isto`.
3. Clique em Run. O servidor irá executar em Node.js e o site ficará disponível.
4. Aceda a `/` para o frontend e `/admin` para o painel admin (use a senha definida).
5. Modifique `public/index.html` para mudar textos/imagens e inserir o IBAN se quiser.

## Observações importantes
- Pagamentos são **manuais**: o jogador envia o comprovante/observação e o admin confirma.
- Para pagamentos automáticos é necessário integrar um PSP ou API bancária (não incluído).
- Verifique regulamentação local antes de operar jogos de sorte e azar.
