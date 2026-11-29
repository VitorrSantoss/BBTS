# BBTS: Sistema de Gestão de Competências

Sistema da BB Tecnologia e Serviços para acompanhar competências profissionais no modelo SFIA.
Cada competência tem uma sigla de 4 letras e um nível atual sobre o nível máximo, como `ITSP 5/6`.

- **Colaborador:** vê seus níveis, o perfil, as lacunas de conhecimento e a jornada de capacitação.
- **Gestor:** acompanha equipes e a aderência às competências mínimas, convida membros, adiciona competências e envia feedback.

Esta é a versão 3: a mesma estrutura do BBTS (rotas, fluxo, telas, dados e integração com a API), com stack e interface modernizadas.

## Stack

- React 19 e Vite 8, em **TypeScript** (strict)
- React Router 8, com cada tela carregada sob demanda
- **Tailwind CSS 4** com os tokens da marca (a paleta padrão do Tailwind está desligada)
- **TanStack Query** para os dados (cache, loading, erro e nova tentativa)
- **React Hook Form + Zod** para os formulários
- **Radix UI** para menus, diálogos e avisos acessíveis
- Zustand para a sessão (perfil e usuário)
- jsPDF para a ficha do colaborador, baixado só quando alguém gera o PDF
- Vitest + Testing Library, ESLint 9 com jsx-a11y, e Prettier

## Como rodar

Requer Node 20.19 ou mais novo e a **BBTS-API** rodando (repositório `BBTS-API`, Java 21 e MySQL).

```bash
# 1. API, na pasta BBTS-API (sobe em http://localhost:8080)
./mvnw spring-boot:run

# 2. Front, nesta pasta
npm install
npm run dev
```

O app abre em <http://localhost:3000>. Todos os dados vêm da API: sem ela no ar, as telas mostram o erro com "Tentar de novo".

| Script                 | O que faz                               |
| ---------------------- | --------------------------------------- |
| `npm run dev`          | Servidor de desenvolvimento             |
| `npm run build`        | Typecheck e build em `dist/`            |
| `npm run preview`      | Serve o build localmente                |
| `npm test`             | Testes                                  |
| `npm run lint`         | ESLint, com as regras de acessibilidade |
| `npm run format`       | Formata com Prettier                    |
| `npm run format:check` | Confere a formatação                    |

A porta 3000 é proposital: é a porta local liberada no CORS da API.

## Variáveis de ambiente

| Variável       | Uso        | Padrão                  |
| -------------- | ---------- | ----------------------- |
| `VITE_API_URL` | URL da API | `http://localhost:8080` |

Copie `.env.example` para `.env`. Para outra API só na sua máquina, use um `.env.local`.

## Rotas

| Rota                               | Tela                              | Perfil      |
| ---------------------------------- | --------------------------------- | ----------- |
| `/`                                | Seleção de perfil                 | Público     |
| `/login`                           | Login                             | Público     |
| `/cadastro`                        | Cadastro                          | Público     |
| `/colaborador`                     | Início                            | Colaborador |
| `/colaborador/perfil`              | Perfil                            | Colaborador |
| `/colaborador/editar`              | Edição do cadastro                | Colaborador |
| `/gestor`                          | Dashboard do gestor               | Gestor      |
| `/gestor/equipes/:id`              | Equipe                            | Gestor      |
| `/gestor/colaboradores/:id`        | Colaborador                       | Gestor      |
| `/gestor/colaboradores/:id/perfil` | Perfil completo visto pelo gestor | Gestor      |

O fluxo é `/`, depois `/login`, depois o painel do perfil. O login confere e-mail, senha e perfil na API; o perfil e o id do usuário ficam no localStorage, e quem tenta abrir rotas sem login ou do outro perfil volta para `/`. O menu da conta, no cabeçalho, tem "Trocar perfil" e "Sair".

## O que mudou em relação à versão 2

- **Cabeçalho:** a navegação ficou em pílulas e o gestor ganhou o menu "Equipes" com todas as equipes. O menu da conta mostra foto, nome e cargo, e no celular a navegação vira um painel.
- **Indicadores no topo** de cada painel: nível total, lacunas, aderência média e pessoas abaixo do mínimo. O amarelo destaca o que pede ação.
- **Aderência às competências mínimas,** calculada por pessoa e por equipe. Aparece nos cards de equipe, na tabela de membros (com as siglas em falta) e em "x de N membros atendem" em cada mínimo.
- **Equipe:** os membros ficam numa tabela no desktop e numa lista no celular. "Convidar membros" abre um diálogo que aceita vários e-mails em chips.
- **Dashboard do gestor:** "Nova equipe" virou um diálogo com nome, foco e convites.
- **Cadastro:** o painel lateral fica fixo com foto, salvar e PDF, e tem um índice das seções. O PDF agora tem a faixa azul da marca.
- **Perfil:** formação e experiência aparecem em linha do tempo, e idiomas e habilidades ganharam uma barra de proficiência.
- **Feedback:** o formulário tem campo de tipo (reconhecimento ou desenvolvimento) e já vem com o e-mail do colaborador preenchido.
- **Imagens** em WebP no tamanho em que aparecem: o total caiu de 4 MB para 300 KB.

## Estrutura

```text
src/
  app/          rotas (lazy), proteção por perfil, raiz e providers
  layouts/      cabeçalho, faixa azul, breadcrumb, layouts público/autenticado e tela dividida
  components/
    ui/           Button, Card, Tag, Avatar, campos, estados, Toast, Dialog, Menu, StatCard...
    competencias/ CompetencyBar, CompetencyList e DonutChart
    colaborador/  cartão e painel de competências
    gestor/       adicionar membros (vários e-mails), feedback e nova equipe
  pages/        Entrada, Colaborador, Gestor e Cadastro
  services/     api.ts (único ponto de rede e conversão dos dados da API), cadastro, PDF e sessão
  hooks/        dados (TanStack Query), navegação e animação de valores
  styles/       tokens.css e global.css
  utils/        competências, equipes, formatadores, máscaras e validação (Zod)
  types/        tipos do domínio
test/           setup do Vitest
docs/           plano e relatório da migração para React (versão 2)
legacy/         versão original em HTML, CSS e JS puros, só para consulta
```

## De onde vêm os dados

Tudo vem do banco, pela BBTS-API. Não há mais dados de exemplo no front.

| Tela / ação                          | Endpoint                                                                                                                               |
| ------------------------------------ | -------------------------------------------------------------------------------------------------------------------------------------- |
| Login                                | `POST /auth/login` (e-mail, senha e perfil)                                                                                            |
| Cadastro e edição                    | `POST/PUT /usuarios`, `PUT /usuarios/:id/foto`, `/idiomas`, `/tecnologias`, `/experienciaProfissional`, `/formacoes`, `/certificacoes` |
| Painel e perfil do colaborador       | `GET /usuarios/:id/completo` (equipe, níveis, lacunas, jornada e currículo)                                                            |
| Feedbacks recebidos                  | `GET /feedbacks?destinatarioId=`                                                                                                       |
| Dashboard do gestor e menu "Equipes" | `GET /equipes?gestorId=` e `GET /feedbacks?autorId=` (conversas recentes)                                                              |
| Equipe                               | `GET /equipes/:id`, `POST /equipes/:id/membros`                                                                                        |
| Nova equipe                          | `POST /equipes`                                                                                                                        |
| Registrar competência                | `GET /competencias` (catálogo SFIA) e `PUT /usuarios/:id/competencias`                                                                 |
| Enviar feedback                      | `POST /feedbacks`                                                                                                                      |

- **Lacunas e jornada** são calculadas pela API: lacuna é cada mínimo da equipe que o colaborador não atinge, e a jornada traz os cursos dessas competências.
- **Adicionar membros** coloca na equipe quem já tem cadastro de colaborador; e-mails sem cadastro voltam na tela.
- **Primeiro acesso:** quem foi cadastrado sem senha define a senha no primeiro login.
- As imagens das equipes são ilustrações do front (a API não guarda imagem de equipe).

A edição fica bloqueada se os dados atuais não carregarem, para o PUT não apagar o que já está na API.

## Design tokens

`src/styles/tokens.css` é o único arquivo com cores, raios, sombras e tipografia: azul `#3333BD`, amarelo `#FCFC30`, azul de progresso `#465EFF`, fundo `#F5F5F5` e Inter.

- Amarelo nunca é texto ou ícone sobre branco ou cinza claro. Use amarelo sobre azul, ou como fundo com texto azul.
- Sem gradientes, sem glassmorphism e sem modo escuro, pela regra de identidade.
- Os breakpoints são 640px, 960px e 1200px.

## Deploy no Render

Site estático, igual à versão anterior:

| Campo                  | Valor                                           |
| ---------------------- | ----------------------------------------------- |
| Build Command          | `npm ci --include=dev && npm run build`         |
| Publish Directory      | `dist`                                          |
| Environment            | `VITE_API_URL=<URL pública da BBTS-API>`        |
| Redirects and Rewrites | Source `/*`, Destination `/index.html`, Rewrite |

## Autores

Vitor Santos, Renan Souza, Maria Vitória e Priscila Barboza.

---

**BBTS:** desenvolvendo competências, construindo futuro.
