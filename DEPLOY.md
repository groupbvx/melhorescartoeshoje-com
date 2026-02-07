# Instruções de Deploy

O projeto foi criado com sucesso e está pronto para deploy.

## Pré-requisitos

1. Certifique-se de que o repositório GitHub `groupbvx/melhorescartoeshoje-com` existe
2. Configure as secrets no repositório GitHub:
   - `VERCEL_TOKEN`: Token de autenticação do Vercel
   - `VERCEL_ORG_ID`: ID da organização no Vercel
   - `VERCEL_PROJECT_ID`: ID do projeto no Vercel

## Deploy via GitHub Actions

Após configurar o repositório e as secrets:

```bash
cd /home/ubuntu/clawd/shared/melhorescartoeshoje-com/code

# Adicionar remote (se ainda não existir)
git remote add origin https://github.com/groupbvx/melhorescartoeshoje-com.git

# Fazer push para GitHub (vai precisar de autenticação)
git push -u origin main
```

O GitHub Actions irá automaticamente fazer o deploy para o Vercel.

## Deploy Manual via Vercel CLI

```bash
# Instalar Vercel CLI
npm install -g vercel

# Fazer login
vercel login

# Deploy
cd /home/ubuntu/clawd/shared/melhorescartoeshoje-com/code
vercel --prod
```

## URLs Após Deploy

Após o deploy bem-sucedido:

- **GitHub**: https://github.com/groupbvx/melhorescartoeshoje-com
- **Vercel**: https://melhorescartoeshoje.com (ou https://melhorescartoeshoje-com.vercel.app durante o domínio ser configurado)

## Estrutura do Projeto

- Página inicial: `/`
- Melhores cartões: `/melhores-cartoes`
- Comparar: `/comparar`
- Dicas: `/dicas`
- Categorias:
  - Cartões sem anuidade: `/cartoes-com-anuidade-gratis`
  - Cartões de viagem: `/cartoes-viagem`
  - Cartões com cashback: `/cartoes-com-cashback`
  - Cartões premium: `/cartoes-premium`
- Institucional:
  - Sobre: `/sobre`
  - Contato: `/contato`
  - Política de privacidade: `/politica-privacidade`
  - Termos de uso: `/termos-uso`

## Integrações Configuradas

✅ PostHog (analytics)
✅ Newsletter (API de leads)
✅ SEO (sitemap, meta tags, JSON-LD)
✅ Tailwind CSS (estilização)
✅ GitHub Actions (CI/CD)
