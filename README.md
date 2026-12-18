# Bora pro Mercado: como instalar no celular

App de compras para a casa nova. A **lista** fica ligada ao **carrinho**: você anota o preço de cada produto e vê o total na hora. Também dá para personalizar os produtos e criar os seus.

O app funciona **sem internet** e guarda tudo no próprio aparelho: lista, carrinho, preços e produtos criados.

## O que tem nesta pasta

| Pasta / arquivo | Para que serve |
|---|---|
| `www/` | O app pronto (versão web instalável, PWA). Roda em Android e iPhone. |
| `android/` | Projeto nativo Android (gera o arquivo `.apk`). |
| `ios/` | Projeto nativo iOS (abre no Xcode, num Mac). |
| `.github/workflows/` | Gera o `.apk` e publica o site automaticamente no GitHub. |

---

## Caminho 1: instalar pelo navegador (Android e iPhone, grátis)

1. Coloque a pasta `www/` num endereço com **https**. O jeito mais fácil é o **Netlify Drop** (app.netlify.com/drop): arraste a pasta `www` para a página e ele dá um link. O GitHub Pages também serve; veja o Caminho 3.
2. Abra o link no celular:
   - **iPhone (Safari):** toque em Compartilhar e depois em **Adicionar à Tela de Início**.
   - **Android (Chrome):** toque no menu ⋮ e depois em **Instalar app** (ou **Adicionar à tela inicial**).
3. O ícone amarelo do carrinho aparece na tela inicial. O app abre em tela cheia, como um app comum, e funciona offline.

## Caminho 2: Android com arquivo APK

Baixe o APK na aba **Actions** (veja o Caminho 3) ou gere no seu computador:

1. Mande o arquivo para o celular (WhatsApp, Google Drive, cabo USB…).
2. Toque no arquivo. O Android vai pedir para **permitir instalar apps desta fonte**. Permita.
3. Toque em **Instalar**.

> Esse APK é de teste (assinado em modo debug). Funciona normalmente no seu celular, mas não serve para publicar na Google Play.

Para gerar o APK no seu computador (precisa do Android Studio instalado):

```bash
npm install
npm run android:apk
# o arquivo sai em android/app/build/outputs/apk/debug/app-debug.apk
```

## Caminho 3: GitHub gera tudo sozinho

A cada envio para a branch `main`, a aba **Actions** roda dois fluxos:

- **Gerar APK Android:** abra a execução mais recente e baixe *Artifacts › BoraProMercado-android*. O arquivo vem zipado; dentro está o `app-debug.apk`.
- **Publicar site (GitHub Pages):** publica a pasta `www/` com um link https, pronto para o Caminho 1. No plano grátis do GitHub, o Pages só funciona em repositório **público**. Para ligar:
  1. **Settings › General › Danger Zone › Change visibility › Public**. O código fica visível; seus dados de compras não, porque ficam só no celular.
  2. **Settings › Pages › Source: GitHub Actions**.
  3. Em **Actions**, rode de novo o fluxo *Publicar site*. O link aparece na execução: `https://SEU-USUARIO.github.io/bora-pro-mercado/`.

Se preferir manter o repositório privado, use o Netlify Drop (Caminho 1).

## Caminho 4: iPhone como app nativo (precisa de um Mac)

A Apple só permite gerar apps de iPhone no **Xcode**, que roda apenas em Mac.

```bash
npm install
npx cap sync ios
npx cap open ios
```

No Xcode, em **Signing & Capabilities**, escolha seu Apple ID, conecte o iPhone e aperte ▶.

- Com um **Apple ID grátis**, o app instala, mas expira em 7 dias e precisa ser reinstalado.
- Com a conta de desenvolvedor paga da Apple (US$ 99 por ano), dá para usar o TestFlight ou publicar na App Store.

Se não tiver Mac, use o **Caminho 1** no iPhone: o resultado é praticamente o mesmo.

---

## Atualizar o app depois de mudanças

Se o conteúdo de `www/` mudar, rode `npx cap sync` antes de gerar um novo APK ou abrir o Xcode. Na versão web, o app instalado se atualiza sozinho quando o site é republicado.
