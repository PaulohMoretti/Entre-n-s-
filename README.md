# Entre Nós + Gemini

Projeto com site estático e uma função de servidor Vercel para analisar o teste completo com Gemini.

## Antes de publicar

- Use Node.js 22 ou superior.
- Crie uma chave no Google AI Studio.
- Nunca coloque a chave em `index.html`, em arquivos JavaScript do navegador ou no GitHub.
- A análise por IA só acontece no teste completo e depois que a dupla marca o consentimento.
- Os nomes digitados no cadastro não são enviados ao Gemini. As respostas e escolhas do teste completo são enviadas ao Google Gemini para análise. O teste rápido continua sendo processado no navegador.
- A opção de responder em aparelhos diferentes continua desativada, pois exige banco de dados e fluxo de convite.

## Publicar gratuitamente na Vercel

1. Crie uma conta no GitHub e um repositório novo chamado `entre-nos-gemini`.
2. Envie todos os arquivos desta pasta para a raiz do repositório, mantendo a pasta `api`.
3. Entre em https://vercel.com e faça login com GitHub.
4. Escolha **Add New → Project** e importe o repositório `entre-nos-gemini`.
5. Antes de concluir o deploy, abra **Environment Variables** e adicione:
   - Name: `GEMINI_API_KEY`
   - Value: sua chave nova do Google AI Studio
   - Environment: Production (e Preview, se quiser testar prévias)
6. Clique em **Deploy**.
7. Abra o endereço `.vercel.app` criado e teste primeiro com respostas fictícias.

Se adicionar ou trocar a variável depois do deploy, faça um novo redeploy para que a função passe a usar o valor novo.

## Teste local (opcional)

```bash
npm install
npx vercel dev
```

Configure `GEMINI_API_KEY` no ambiente local ou em `.env.local` (não envie esse arquivo ao GitHub).
