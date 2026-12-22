# Vitrine de clientes

[English](README.md)

Meu site para negócios locais: mostra os projetos que consigo fazer para eles, cada um como uma cena em tela cheia que se abre conforme você rola.

Feito com Astro, Tailwind CSS, GSAP e Lenis. A troca de cenas é um shader WebGL pequeno, sem biblioteca.

## Rodar no computador

Precisa do Node.js 22 ou mais novo.

```bash
npm install      # só na primeira vez
npm run dev      # abre em http://localhost:4321
npm run build    # gera o site em dist/
```

## Páginas

| Página | Conteúdo |
|--------|----------|
| `index` | A vitrine |
| `lsa` | Site da LSA, marcenaria de móveis sob medida |
| `lsa-sistema` | Demonstração do sistema da marcenaria |
| `links` | Página de links para a bio do Instagram |

As páginas da LSA também têm repositório próprio, [woodshop-lsa](https://github.com/felipebsa/woodshop-lsa). A cópia daqui mantém os links da vitrine funcionando até aquele site ser publicado.

## Onde mudar

| O quê | Arquivo |
|-------|---------|
| Contato (WhatsApp, e-mail, Instagram) | `src/config.ts` |
| Projetos exibidos (`ativo: false` esconde) | `src/data/projetos.ts` |
| Capas animadas | `src/scripts/capas.ts` |
| Efeito da troca de cenas | `src/scripts/vidro.ts` |

A demonstração da barbearia está em `public/barbearia/`: o pagamento é simulado e qualquer senha entra no painel. Com movimento reduzido as capas ficam paradas, e sem WebGL as cenas aparecem empilhadas.

## Página de links do Instagram

`src/pages/links.astro` abre em `/links`, o endereço que vai na bio. "Clientes" leva à vitrine e "Emprego" ao portfólio técnico. Para liberar "Estudo", preencha o `href` dele na lista do começo do arquivo e troque o "Em breve".

## Publicar no Netlify

É o caminho mais simples para este site: Add new site, Import an existing project, e escolha este repositório. O `netlify.toml` já diz como montar.

## Publicar no Railway

1. New Project, depois Deploy from GitHub repo, e escolha este repositório. O Railway acha o `Dockerfile`.
2. Em Settings, Networking, clique em Generate Domain e faça um novo deploy, para a imagem de prévia do link sair com o endereço certo.
3. Com domínio próprio, crie a variável `SITE_URL` com o endereço completo e faça outro deploy.

Não precisa de banco nem de senha.
