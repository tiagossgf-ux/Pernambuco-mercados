
# Pernambuco Deals (PWA) - Projeto entregue por Xoxito

Este é um projeto React + Vite mínimo configurado como PWA (manifest + service-worker)
e com exemplos de ofertas dos mercados: Atacadão, Assaí, Mix Matheus e Novo Atacarejo.

## Como usar localmente

1. Instale dependências:
   ```
   npm install
   ```

2. Rodar em modo desenvolvimento:
   ```
   npm run dev
   ```

3. Build para produção:
   ```
   npm run build
   npm run preview
   ```

4. Para testar PWA no celular:
   - Rode `npm run build`
   - Sirva a pasta `dist` localmente com `npx serve -s dist` (ou `serve -s dist`)
   - Abra o IP do seu computador no celular (mesma rede), por exemplo `http://192.168.0.15:3000`
   - Clique em "Adicionar à tela inicial" no navegador do celular

## Deploy
Recomenda-se subir o repositório no GitHub e conectar no Vercel (deploy automático).

## Estrutura
- public/manifest.json
- public/service-worker.js
- public/data/*.json (ofertas de exemplo)
- src/* (código React)
