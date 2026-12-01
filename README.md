<h1 align="center">Finanças do Casal</h1>

<p align="center">
  App de controle financeiro para casais: lançamentos, cartões, contas fixas, metas e o plano de morar juntos, sincronizado entre os dois celulares.
</p>

<p align="center">
  <a href="https://castrox-dev.github.io/financas-casal/"><b>Abrir o app</b></a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black" alt="JavaScript">
  <img src="https://img.shields.io/badge/PWA-5A0FC8?style=flat-square&logo=pwa&logoColor=white" alt="PWA">
  <img src="https://img.shields.io/badge/Firebase%20Firestore-FFCA28?style=flat-square&logo=firebase&logoColor=black" alt="Firebase">
  <img src="https://img.shields.io/badge/Web%20Push-4285F4?style=flat-square&logo=googlechrome&logoColor=white" alt="Web Push">
  <img src="https://img.shields.io/badge/GitHub%20Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white" alt="GitHub Actions">
  <img src="https://img.shields.io/badge/GitHub%20Pages-222222?style=flat-square&logo=githubpages&logoColor=white" alt="GitHub Pages">
</p>

---

## Funcionalidades

- **Lançamentos** com categoria, parcelamento e vínculo com metas.
- **Cartões de crédito** com dia de fechamento e vencimento: o app mostra os lançamentos de cada ciclo da fatura.
- **Gastos fixos e assinaturas**, com a lista das próximas contas a vencer.
- **Rendas** e **distribuição da renda** entre os gastos.
- **Metas** de economia e o **plano "Morar juntos"**.
- **Conselhos do mês**: alertas automáticos comparando os gastos com o mês anterior e com o orçamento.
- **Casal conectado**: um convite liga os dois aparelhos e os dados ficam sincronizados.
- **Funciona offline** e é instalável no celular (PWA).
- **Notificações** de manhã e à noite com lembretes do dia.
- **Backup**: exportar e importar os dados em JSON.

## Como funciona

```
Celular A ─┐                         ┌──► GitHub Actions (9h e 21h)
           ├──► Firebase Firestore ◄─┤        envia o push para cada aparelho inscrito
Celular B ─┘   (sincronização)       │
                                     └──► Service worker monta a notificação
                                           com os números do próprio aparelho
```

- O app é um **único `index.html`** em JavaScript puro, sem framework e sem build, publicado no GitHub Pages.
- O **service worker** (`sw.js`) guarda o app para uso offline e recebe as notificações.
- As **notificações** saem de um workflow agendado do GitHub Actions (`.github/workflows/notificacoes.yml`), que roda `scripts/enviar-push.mjs` com Web Push (VAPID). O texto é montado no próprio aparelho, então os valores financeiros não passam pelo servidor de push.

## Rodar localmente

Não precisa instalar dependências. Sirva a pasta com qualquer servidor estático:

```bash
npx serve .
```

Para as notificações funcionarem no seu fork, crie o secret `VAPID_PRIVATE` em
**Settings → Secrets and variables → Actions** e troque a chave pública e a
configuração do Firebase no `index.html`.

## Autor

Feito por **Marcelo Castro** · [LinkedIn](https://www.linkedin.com/in/castrox1) · [GitHub](https://github.com/castrox-dev)
