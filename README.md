<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/img/readme/varal-dark.png">
    <img alt="Varal — Nenhuma conta vence sem que alguém saiba." src="docs/img/readme/varal-light.png" width="720">
  </picture>
</p>

<p align="center">
  <a href="https://hmgvaral.codehub.systems"><b>Testar a homologação ↗</b></a>
</p>

O **Varal** é um app web mobile-first (PWA) para a família acompanhar boletos e Pix, no espaço pessoal e em grupos. Cada conta tem um responsável, um vencimento e um status sempre visível. O app lê o boleto, gera as contas recorrentes e avisa antes e depois do vencimento.

<p align="center">
  <img src="docs/img/readme/inicio-mobile.png" width="240" alt="Início no celular: total do mês e contas no varal">
  &nbsp;
  <img src="docs/img/readme/conferir-mobile.png" width="240" alt="Conferir conta: dados lidos do boleto">
  &nbsp;
  <img src="docs/img/readme/modo-simples-mobile.png" width="240" alt="Modo simples para quem só paga">
</p>

<p align="center">
  <img src="docs/img/readme/inicio-desktop.png" width="820" alt="Início no desktop">
</p>

## O que ele faz

- **Cadastro sem digitação**: lê o PDF do boleto, a linha digitável ou o Pix copia e cola, e preenche valor, vencimento e código.
- **Status pelas cores do logo**: 🔴 vencida, 🟠 vence em breve, 🟢 paga.
- **Grupos e casas**: convite por link, papéis (admin, membro, pagador, observador) e subgrupos para quem cuida de mais de uma casa.
- **Recorrência**: gera as contas do mês e avisa quando o boleto de uma conta fixa ainda não chegou.
- **Lembretes** por push (PWA) e e-mail, para quem paga e para quem criou a conta.
- **Comprovante e histórico** de cada pagamento.
- **Pedido de pagamento**: você manda uma conta do seu espaço para alguém do grupo pagar.
- **Modo simples** para quem só precisa ver o que pagar.

## Stack

| Camada | Tecnologia |
| --- | --- |
| API | Python 3.12, Django, Django REST Framework, drf-spectacular, django-allauth |
| Tarefas | Celery, Celery beat, Redis |
| Banco e arquivos | PostgreSQL 17, armazenamento compatível com S3 |
| Web | Next.js 16, React 19, TanStack Query, tipos gerados do OpenAPI |
| Testes | pytest, Vitest, Playwright (390×844 e 1440×900) |
| Deploy | Docker Compose no Coolify |

## Rodar localmente

Requisitos: Docker com Compose, Node 22+ e `npm ci` em `web/` na primeira vez.

```bash
make dev    # sobe api, worker, beat, postgres, redis e web em http://localhost:3000
make seed   # dados de desenvolvimento
make test   # pytest + Vitest
make e2e    # Playwright no celular e no desktop
make down   # para tudo
```

## Documentação

A especificação, os requisitos, as regras de negócio, os ADRs e o design estão em [docs/](docs/README.md). As telas acima são do canvas de design do projeto.

## Licença

Código proprietário. Todos os direitos reservados. Veja [LICENSE](LICENSE).
