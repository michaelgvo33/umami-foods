# Umami Foods | Versão Desktop

Site de uma loja de comida japonesa, desenvolvido em Angular como parte do Projeto Integrador do curso de Análise e Desenvolvimento de Sistemas no SENAC. Esta é a versão para navegador desktop, que consome a API do projeto mantida no servidor acadêmico.

> A versão mobile, com app em React Native, API própria em Spring Boot e banco MySQL, está em [umami-foods-mobile](https://github.com/michaelgvo33/umami-foods-mobile).

## Páginas

- **Início**: apresentação da loja e destaques
- **Produtos**: catálogo com página de detalhe de cada produto
- **Carrinho**: barra lateral com os itens e pagamento por Pix ou cartão
- **Login e cadastro** de clientes
- **Meu perfil**: área protegida, acessível só depois do login
- **Contato**: formulário e canais de atendimento

## Tecnologias

- Angular 21 e TypeScript
- HTML e CSS com componentes reutilizáveis (cabeçalho, rodapé, card de produto, carrinho)
- Rotas com proteção de acesso (`authGuard`)
- Serviços para autenticação, carrinho e produtos, consumindo uma API REST

## Como rodar

Você precisa de Node.js instalado.

```bash
npm install
```

```bash
npm start
```

Depois, abra `http://localhost:4200` no navegador.

> A API usada pelo site fica no servidor acadêmico do SENAC. Fora da rede da faculdade, as páginas abrem, mas os dados de produtos e clientes podem não carregar.

---

Desenvolvido por **Michael Gouveia** · [LinkedIn](https://www.linkedin.com/in/michael-gouveiia/) · [Portfólio](https://michaelgvo33.github.io)
