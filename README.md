# Cardápio Digital

Cardápio digital com pedidos online e painel administrativo, desenvolvido como TCC (Projeto Integrador) do Bacharelado em Tecnologia da Informação da UNIVESP.

- **No ar:** [pi2-zeta.vercel.app](https://pi2-zeta.vercel.app)

## Funcionalidades

**Para o cliente**

- Cardápio por categorias, com foto ampliada do produto
- Produtos com variações, escolhidas num modal
- Carrinho com o endereço preenchido a partir do CEP e a escolha da opção de entrega
- Cadastro, login, "Meus pedidos" e "Minhas informações"

**No painel administrativo**

- Produtos, categorias e variações
- Pedidos recebidos
- Opções de entrega, com taxa e tempo estimado

## Stack

| Para quê | O quê |
|---|---|
| Aplicação | Next.js 15 (App Router e route handlers), React 19 e TypeScript |
| Interface | Tailwind CSS 4, React Icons e Swiper |
| Dados | Firebase (Cloud Firestore e Storage) |
| Deploy | Vercel |

O login é próprio, com os usuários guardados no Firestore, e não usa o Firebase Authentication.

## Como rodar

Precisa do Node.js 18.18 ou superior e do Yarn.

```bash
yarn install
yarn dev     # http://localhost:3000
yarn build   # build de produção
```

## Contato

Guilherme Hassã · [hassa.dev.br](https://hassa.dev.br) · [LinkedIn](https://www.linkedin.com/in/guilhermehassa/) · [contato@hassa.dev.br](mailto:contato@hassa.dev.br)
