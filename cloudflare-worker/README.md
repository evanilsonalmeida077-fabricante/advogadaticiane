# Assistente virtual — Ticiane Vasconcelos Advocacia

Este diretório contém o backend do chat com IA. O site público continua no GitHub Pages; a chave da Gemini API fica guardada como segredo no Cloudflare Worker.

## Arquitetura
- Front-end: GitHub Pages.
- API: Cloudflare Workers.
- Modelo: Gemini API (Google AI Studio).
- Transferência para atendimento humano: link de WhatsApp do escritório.

## Antes de publicar
1. Criar/usar uma conta Cloudflare e abrir **Workers & Pages**.
2. Criar um Worker chamado `ticiane-assistente`.
3. Copiar o conteúdo de `worker.js` para o editor do Worker e publicar.
4. Em **Settings → Variables and Secrets**, adicionar `GEMINI_API_KEY` como **Secret** (nunca como variável pública).
5. Criar uma chave em Google AI Studio: https://aistudio.google.com/app/apikey
6. Copiar a URL pública do Worker (formato `https://NOME.SUBDOMINIO.workers.dev`). Ela será necessária para conectar o botão de chat do site.

## Custos e limites
- Cloudflare Workers tem plano gratuito com limite publicado de 100.000 requisições por dia; há limites técnicos adicionais.
- O uso da Gemini API depende da elegibilidade do projeto para o nível gratuito e das cotas atuais. Algumas contas/projetos podem exigir faturamento. Verifique a página de uso e cobrança antes de disponibilizar o chat.
- Nunca compartilhe a chave da API por mensagem, GitHub ou código do site.

## Segurança e privacidade
- O Worker aceita chamadas apenas da origem atual do GitHub Pages.
- Há limite best-effort de 8 mensagens por minuto por IP; isso não substitui proteção persistente/antiabuso. Antes de divulgar amplamente, configurar Cloudflare Turnstile ou rate limiting adequado.
- O chat deve orientar visitantes a não enviarem CPF, documentos, dados bancários, senhas ou detalhes médicos.
- Não há armazenamento intencional do histórico pelo código deste Worker. A chamada ao provedor de IA está sujeita aos termos e políticas do provedor.
- Antes de ativar em produção, a advogada deve revisar as respostas, o aviso de privacidade, a política de retenção e a conformidade com a LGPD e as regras profissionais aplicáveis.
