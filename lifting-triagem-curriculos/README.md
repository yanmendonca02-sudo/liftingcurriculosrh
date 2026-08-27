# Lifting · Triagem de Currículos

Aplicação web estática para triagem de currículos em PDF usando a API do Google Gemini diretamente no navegador.

## Estrutura

- `index.html` — aplicação completa.

## Deploy na Vercel

1. Suba estes arquivos para um repositório no GitHub.
2. Na Vercel, clique em **Add New → Project**.
3. Importe o repositório.
4. Framework Preset: **Other**.
5. Build Command: deixe vazio.
6. Output Directory: deixe vazio.
7. Clique em **Deploy**.

A aplicação não precisa de servidor ou banco de dados.

## Observação de segurança

A chave do Gemini é informada pelo próprio usuário no navegador e enviada diretamente à API do Google. Para um sistema público/empresarial com uma única chave compartilhada, o ideal é migrar a chamada da API para uma função serverless/backend e manter a chave em variável de ambiente da Vercel.
