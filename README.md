# Central Macatuba — Serviços e Jogos

Este repositório centraliza os projetos de serviços e jogos da Central Macatuba. Cada projeto possui deploy independente e está disponível em **cinco plataformas** para redundância e disponibilidade:

1. **Vercel** — hospedagem principal, com os domínios personalizados `qzz.io` e `dpdns.org`.
2. **CloudFlare Pages** — cópia de redundância.
3. **Netlify** — cópia conectada ao GitHub.
4. **Firebase Hosting** — cópia adicional publicada no projeto Firebase `centralmacatuba`.
5. **GitHub Pages** — hospedagem estática complementar, com acesso individual aos projetos pelos links desta tabela.

Os projetos mantidos diretamente neste repositório usam a branch `principal`. Os cinco projetos externos são forks independentes e usam a branch padrão de cada upstream (`master` para JSMinecraft e `main` para os demais). Durante o deploy do Firebase, eles são clonados temporariamente em `external-sites/`; não são copiados nem versionados neste monorepo.

## Projetos e links de acesso

| Projeto | Diretório | Vercel — principal | CloudFlare Pages | Netlify | Firebase Hosting | GitHub Pages |
|---|---|---|---|---|---|---|
| Minecraft (Scratch) | `minecraft/scratch/` | [Vercel](https://centralmacatuba-servicos-jogos-minecraft-scratch.vercel.app) - [qzz.io](https://scratch.minecraft.jogos.servicos.centralmacatuba.qzz.io) · [dpdns.org](https://scratch.minecraft.jogos.servicos.centralmacatuba.dpdns.org) | [CF Pages](https://centralmacatuba-servicos-jogos-minecraft-scratch.pages.dev) | [Netlify](https://centralmacatuba-servicos-jogos-minecraft-scratch.netlify.app) | [Firebase](https://scratch-game-b4d70.web.app) | [GH Pages](https://centralmacatuba.github.io/servicos-jogos/minecraft/scratch/) |
| JSMinecraft | raiz de `jsminecraft/` | [Vercel](https://centralmacatuba-servicos-jogos-minecraft-jsminecraft.vercel.app) · [qzz.io](https://jsminecraft.minecraft.jogos.servicos.centralmacatuba.qzz.io) · [dpdns.org](https://jsminecraft.minecraft.jogos.servicos.centralmacatuba.dpdns.org) | [CF Pages](https://centralmacatuba-servicos-jogos-minecraft-jsminecraft.pages.dev) | [Netlify](https://centralmacatuba-servicos-jogos-minecraft-jsminecraft.netlify.app) | [Firebase](https://jsminecraft.web.app) | [GH Pages](https://centralmacatuba.github.io/jsminecraft/) |
| Eaglercraft Dev | `minecraft/eaglercraft-dev/` | [Vercel](https://centralmacatuba-servicos-jogos-minecraft-eaglercraft-dev.vercel.app) · [qzz.io](https://eaglercraft-dev.minecraft.jogos.servicos.centralmacatuba.qzz.io) · [dpdns.org](https://eaglercraft-dev.minecraft.jogos.servicos.centralmacatuba.dpdns.org) | [CF Pages](https://centralmacatuba-servicos-jogos-minecraft-eaglercraft-dev.pages.dev) | [Netlify](https://centralmacatuba-servicos-jogos-minecraft-eaglercraft-dev.netlify.app) | [Firebase](https://eaglercraft-dev.web.app) | [GH Pages](https://centralmacatuba.github.io/servicos-jogos/minecraft/eaglercraft-dev/) |
| Eaglercraft IR | `minecraft/eaglercraft-ir/` | [Vercel](https://centralmacatuba-servicos-jogos-minecraft-eaglercraft-ir.vercel.app) · [qzz.io](https://eaglercraft-ir.minecraft.jogos.servicos.centralmacatuba.qzz.io) · [dpdns.org](https://eaglercraft-ir.minecraft.jogos.servicos.centralmacatuba.dpdns.org) | [CF Pages](https://centralmacatuba-servicos-jogos-minecraft-eaglercraft-ir.pages.dev) | [Netlify](https://centralmacatuba-servicos-jogos-minecraft-eaglercraft-ir.netlify.app) | [Firebase](https://eaglercraft-ir.web.app) | [GH Pages](https://centralmacatuba.github.io/servicos-jogos/minecraft/eaglercraft-ir/) |
| Eaglercraft | `minecraft/eaglercraft/` | [Vercel](https://centralmacatuba-servicos-jogos-minecraft-eaglercraft.vercel.app) · [qzz.io](https://eaglercraft.minecraft.jogos.servicos.centralmacatuba.qzz.io) · [dpdns.org](https://eaglercraft.minecraft.jogos.servicos.centralmacatuba.dpdns.org) | [CF Pages](https://centralmacatuba-servicos-jogos-minecraft-eaglercraft.pages.dev) | [Netlify](https://centralmacatuba-servicos-jogos-minecraft-eaglercraft.netlify.app) | [Firebase](https://eaglercraft-site.web.app) | [GH Pages](https://centralmacatuba.github.io/servicos-jogos/minecraft/eaglercraft/) |
| Koneclient | `minecraft/koneclient/` | [Vercel](https://centralmacatuba-servicos-jogos-minecraft-koneclient.vercel.app) · [qzz.io](https://koneclient.minecraft.jogos.servicos.centralmacatuba.qzz.io) · [dpdns.org](https://koneclient.minecraft.jogos.servicos.centralmacatuba.dpdns.org) | [CF Pages](https://centralmacatuba-servicos-jogos-minecraft-koneclient.pages.dev) | [Netlify](https://centralmacatuba-servicos-jogos-minecraft-koneclient.netlify.app) | [Firebase](https://koneclient.web.app) | [GH Pages](https://centralmacatuba.github.io/servicos-jogos/minecraft/koneclient/) |
| AmplerLauncher | `minecraft/amplerlauncher/` | [Vercel](https://centralmacatuba-servicos-jogos-minecraft-amplerlauncher.vercel.app) · [qzz.io](https://amplerlauncher.minecraft.jogos.servicos.centralmacatuba.qzz.io) · [dpdns.org](https://amplerlauncher.minecraft.jogos.servicos.centralmacatuba.dpdns.org) | [CF Pages](https://centralmacatuba-servicos-jogos-minecraft-amplerlauncher.pages.dev) | [Netlify](https://centralmacatuba-servicos-jogos-minecraft-amplerlauncher.netlify.app) | [Firebase](https://amplerlauncher.web.app) | [GH Pages](https://centralmacatuba.github.io/servicos-jogos/minecraft/amplerlauncher/) |
| Astra | `minecraft/astra/` | [Vercel](https://centralmacatuba-servicos-jogos-minecraft-astra.vercel.app) · [qzz.io](https://astra.minecraft.jogos.servicos.centralmacatuba.qzz.io) · [dpdns.org](https://astra.minecraft.jogos.servicos.centralmacatuba.dpdns.org) | [CF Pages](https://centralmacatuba-servicos-jogos-minecraft-astra.pages.dev) | [Netlify](https://centralmacatuba-servicos-jogos-minecraft-astra.netlify.app) | [Firebase](https://astra-game-e0382.web.app) | [GH Pages](https://centralmacatuba.github.io/servicos-jogos/minecraft/astra/) |
| Classicube | `minecraft/classicube/` | [Vercel](https://centralmacatuba-servicos-jogos-minecraft-classicube.vercel.app) · [qzz.io](https://classicube.minecraft.jogos.servicos.centralmacatuba.qzz.io) · [dpdns.org](https://classicube.minecraft.jogos.servicos.centralmacatuba.dpdns.org) | [CF Pages](https://centralmacatuba-servicos-jogos-minecraft-classicube.pages.dev) | [Netlify](https://centralmacatuba-servicos-jogos-minecraft-classicube.netlify.app) | [Firebase](https://classicube.web.app) | [GH Pages](https://centralmacatuba.github.io/servicos-jogos/minecraft/classicube/) |
| Mcraft | `minecraft/mcraft/` | [Vercel](https://centralmacatuba-servicos-jogos-minecraft-mcraft.vercel.app) · [qzz.io](https://mcraft.minecraft.jogos.servicos.centralmacatuba.qzz.io) · [dpdns.org](https://mcraft.minecraft.jogos.servicos.centralmacatuba.dpdns.org) | [CF Pages](https://centralmacatuba-servicos-jogos-minecraft-mcraft.pages.dev) | [Netlify](https://centralmacatuba-servicos-jogos-minecraft-mcraft.netlify.app) | [Firebase](https://mcraft.web.app) | [GH Pages](https://centralmacatuba.github.io/servicos-jogos/minecraft/mcraft/) |
| Pixel | `minecraft/pixel/` | [Vercel](https://centralmacatuba-servicos-jogos-minecraft-pixel.vercel.app) · [qzz.io](https://pixel.minecraft.jogos.servicos.centralmacatuba.qzz.io) · [dpdns.org](https://pixel.minecraft.jogos.servicos.centralmacatuba.dpdns.org) | [CF Pages](https://centralmacatuba-servicos-jogos-minecraft-pixel.pages.dev) | [Netlify](https://centralmacatuba-servicos-jogos-minecraft-pixel.netlify.app) | [Firebase](https://pixel-game-c088a.web.app) | [GH Pages](https://centralmacatuba.github.io/servicos-jogos/minecraft/pixel/) |
| WebWASM | `minecraft/webwasm/` | [Vercel](https://centralmacatuba-servicos-jogos-minecraft-webwasm.vercel.app) · [qzz.io](https://webwasm.minecraft.jogos.servicos.centralmacatuba.qzz.io) · [dpdns.org](https://webwasm.minecraft.jogos.servicos.centralmacatuba.dpdns.org) | [CF Pages](https://centralmacatuba-servicos-jogos-minecraft-webwasm.pages.dev) | [Netlify](https://centralmacatuba-servicos-jogos-minecraft-webwasm.netlify.app) | [Firebase](https://webwasm.web.app) | [GH Pages](https://centralmacatuba.github.io/servicos-jogos/minecraft/webwasm/) |
| Tabuleiros | `tabuleiros/` | [Vercel](https://centralmacatuba-servicos-jogos-tabuleiros.vercel.app) · [qzz.io](https://tabuleiros.jogos.servicos.centralmacatuba.qzz.io) · [dpdns.org](https://tabuleiros.jogos.servicos.centralmacatuba.dpdns.org) | [CF Pages](https://centralmacatuba-servicos-jogos-tabuleiros.pages.dev) | [Netlify](https://centralmacatuba-servicos-jogos-tabuleiros.netlify.app) | [Firebase](https://tabuleiros.web.app) | [GH Pages](https://centralmacatuba.github.io/servicos-jogos/tabuleiros/) |
| Verdade ou Desafio | `verdade-ou-desafio/` | [Vercel](https://centralmacatuba-servicos-jogos-verdade-ou-desafio.vercel.app) · [qzz.io](https://verdade-ou-desafio.jogos.servicos.centralmacatuba.qzz.io) · [dpdns.org](https://verdade-ou-desafio.jogos.servicos.centralmacatuba.dpdns.org) | [CF Pages](https://centralmacatuba-servicos-jogos-verdade-ou-desafio.pages.dev) | [Netlify](https://centralmacatuba-servicos-jogos-verdade-ou-desafio.netlify.app) | [Firebase](https://verdade-desafio-game.web.app) | [GH Pages](https://centralmacatuba.github.io/servicos-jogos/verdade-ou-desafio/) |
| Brincadeiras | `brincadeiras/` | [Vercel](https://centralmacatuba-servicos-jogos-brincadeiras.vercel.app) · [qzz.io](https://brincadeiras.jogos.servicos.centralmacatuba.qzz.io) · [dpdns.org](https://brincadeiras.jogos.servicos.centralmacatuba.dpdns.org) | [CF Pages](https://centralmacatuba-servicos-jogos-brincadeiras.pages.dev) | [Netlify](https://centralmacatuba-servicos-jogos-brincadeiras.netlify.app) | [Firebase](https://brincadeiras.web.app) | [GH Pages](https://centralmacatuba.github.io/servicos-jogos/brincadeiras/) |
| Uno | `uno/` | [Vercel](https://centralmacatuba-servicos-jogos-uno.vercel.app) · [qzz.io](https://uno.jogos.servicos.centralmacatuba.qzz.io) · [dpdns.org](https://uno.jogos.servicos.centralmacatuba.dpdns.org) | [CF Pages](https://centralmacatuba-servicos-jogos-uno.pages.dev) | [Netlify](https://centralmacatuba-servicos-jogos-uno.netlify.app) | [Firebase](https://uno-game.web.app) | [GH Pages](https://centralmacatuba.github.io/servicos-jogos/uno/) |
| Games Site | raiz de `games-site` | [Vercel](https://centralmacatuba-servicos-jogos-games-site.vercel.app) · [qzz.io](https://games-site.jogos.servicos.centralmacatuba.qzz.io) · [dpdns.org](https://games-site.jogos.servicos.centralmacatuba.dpdns.org) | [CF Pages](https://centralmacatuba-servicos-jogos-games-site.pages.dev) | [Netlify](https://centralmacatuba-servicos-jogos-games-site.netlify.app) | [Firebase](https://games-site.web.app) | [GH Pages](https://centralmacatuba.github.io/games-site/) |
| Tunnel Rush Top Vaz | raiz de `tunnelrushtopvaz` | [Vercel](https://centralmacatuba-servicos-jogos-tunnelrushtopvaz.vercel.app) · [qzz.io](https://tunnelrushtopvaz.jogos.servicos.centralmacatuba.qzz.io) · [dpdns.org](https://tunnelrushtopvaz.jogos.servicos.centralmacatuba.dpdns.org) | [CF Pages](https://centralmacatuba-servicos-jogos-tunnelrushtopvaz.pages.dev) | [Netlify](https://centralmacatuba-servicos-jogos-tunnelrushtopvaz.netlify.app) | [Firebase](https://tunnelrush-game.web.app) | [GH Pages](https://centralmacatuba.github.io/tunnelrushtopvaz/) |
| TGCOfficial | raiz de `tgcofficial` | [Vercel](https://centralmacatuba-servicos-jogos-tgcofficial.vercel.app) · [qzz.io](https://tgcofficial.jogos.servicos.centralmacatuba.qzz.io) · [dpdns.org](https://tgcofficial.jogos.servicos.centralmacatuba.dpdns.org) | [CF Pages](https://centralmacatuba-servicos-jogos-tgcofficial.pages.dev) | [Netlify](https://centralmacatuba-servicos-jogos-tgcofficial.netlify.app) | [Firebase](https://tgcofficial.web.app) | [GH Pages](https://centralmacatuba.github.io/tgcofficial/) |
| GX-Launcher | raiz de `centralmacatuba/GX-Launcher` | [Vercel](https://centralmacatuba-servicos-jogos-gx-launcher-centralmacatuba.vercel.app) · [qzz.io](https://gx-launcher.jogos.servicos.centralmacatuba.qzz.io) · [dpdns.org](https://gx-launcher.jogos.servicos.centralmacatuba.dpdns.org) | [CF Pages](https://centralmacatuba-servicos-jogos-gx-launcher.pages.dev) | Pendente — indisponível para criação no momento; nenhum projeto foi criado na Netlify | [Firebase](https://gx-launcher.web.app) | [GH Pages](https://centralmacatuba.github.io/GX-Launcher/) |

## Deploys e sincronização

- **Vercel:** os 15 projetos internos estão configurados com a pasta raiz correspondente e a opção de ignorar deploys quando não há alterações na pasta do projeto ou nas dependências detectadas.
- **Cloudflare Pages:** os 15 projetos internos mantêm a pasta raiz correspondente e agora usam Build Watch Paths específicos para cada diretório.
- **Netlify:** foram adicionados 15 arquivos `netlify.toml`, um por site, com `build.ignore` comparando os commits e permitindo o deploy somente quando há alterações na pasta correspondente. Para que cada arquivo seja aplicado, o campo **Package directory** de cada projeto Netlify precisa apontar para a respectiva pasta; a integração conectada não permite consultar esse campo para confirmar os 15 projetos.
- **Firebase Hosting:** cópia publicada no projeto Firebase `centralmacatuba`.
- **GitHub Pages:** hospedagem estática complementar, com os projetos publicados em caminhos individuais; os links de acesso correspondentes estão na tabela acima.
- **GitHub Actions:** no PR #7, o workflow passa a detectar mudanças por pasta e implantar somente o target Firebase correspondente. Alterações em `firebase.json` ou `.firebaserc` acionam os 15 sites internos; a implantação dos cinco sites externos permanece manual. Essas regras entram em vigor após o merge do PR.

Para habilitar o workflow, configure no repositório o segredo `FIREBASE_SERVICE_ACCOUNT_CENTRALMACATUBA` com o JSON de uma conta de serviço autorizada no projeto Firebase `centralmacatuba`. No disparo manual pela branch `principal`, `sync_forks=true` sincroniza os forks e **não faz deploy**; revise os commits resultantes antes de executar novamente com `sync_forks=false`, que publica o estado atual. Pushes na branch `principal` continuam publicando automaticamente.

Para os 15 projetos internos, cada plataforma deve apontar para a pasta correspondente indicada na tabela. Os cinco projetos externos são publicados a partir da raiz dos respectivos forks, sem sincronizar arquivos para dentro do monorepo. A implantação manual local de todos os 20 sites exige preencher primeiro os cinco diretórios externos:

```bash
mkdir -p external-sites
git clone --depth 1 --branch master https://github.com/centralmacatuba/jsminecraft.git external-sites/jsminecraft
git clone --depth 1 --branch main https://github.com/centralmacatuba/games-site.git external-sites/games-site
git clone --depth 1 --branch main https://github.com/centralmacatuba/tunnelrushtopvaz.git external-sites/tunnelrushtopvaz
git clone --depth 1 --branch main https://github.com/centralmacatuba/tgcofficial.git external-sites/tgcofficial
git clone --depth 1 --branch main https://github.com/centralmacatuba/GX-Launcher.git external-sites/gx-launcher
firebase deploy --only hosting --project centralmacatuba
```

Se os diretórios já existirem, atualize-os para as branches listadas na tabela antes do deploy.

## Repositórios originais

| Repositório | Projeto na Vercel |
|---|---|
| [jsminecraft](https://github.com/centralmacatuba/jsminecraft) | `centralmacatuba-servicos-jogos-minecraft-jsminecraft` |
| [games-site](https://github.com/centralmacatuba/games-site) | `centralmacatuba-servicos-jogos-games-site` |
| [tunnelrushtopvaz](https://github.com/centralmacatuba/tunnelrushtopvaz) | `centralmacatuba-servicos-jogos-tunnelrushtopvaz` |
| [tgcofficial](https://github.com/centralmacatuba/tgcofficial) | `centralmacatuba-servicos-jogos-tgcofficial` |
| [GX-Launcher](https://github.com/centralmacatuba/GX-Launcher) (fork de [XENOTECH-X/GX-Launcher](https://github.com/XENOTECH-X/GX-Launcher)) | `centralmacatuba-servicos-jogos-gx-launcher` |

### Sincronização dos cinco forks

O job `sync-forks` do workflow `.github/workflows/firebase-hosting.yml` mantém os forks alinhados aos respectivos upstreams sem sobrescrever alterações próprias:

| Fork | Upstream | Branch |
|---|---|---|
| [centralmacatuba/jsminecraft](https://github.com/centralmacatuba/jsminecraft) | [LabyStudio/js-minecraft](https://github.com/LabyStudio/js-minecraft) | `master` |
| [centralmacatuba/games-site](https://github.com/centralmacatuba/games-site) | [games-site/games-site.github.io](https://github.com/games-site/games-site.github.io) | `main` |
| [centralmacatuba/tunnelrushtopvaz](https://github.com/centralmacatuba/tunnelrushtopvaz) | [tunnelrushtopvaz/tunnelrushtopvaz.github.io](https://github.com/tunnelrushtopvaz/tunnelrushtopvaz.github.io) | `main` |
| [centralmacatuba/tgcofficial](https://github.com/centralmacatuba/tgcofficial) | [lolimcools/tgcofficial.github.io](https://github.com/lolimcools/tgcofficial.github.io) | `main` |
| [centralmacatuba/GX-Launcher](https://github.com/centralmacatuba/GX-Launcher) | [XENOTECH-X/GX-Launcher](https://github.com/XENOTECH-X/GX-Launcher) | `main` |

- A sincronização é exclusivamente manual pelo workflow, usando `sync_forks=true`. Não há sincronização agendada: isso evita incorporar e publicar alterações upstream sem revisão humana.
- Atenção: a sincronização atualiza diretamente a branch padrão de cada fork. Plataformas externas conectadas a essas branches (por exemplo, Vercel, Cloudflare Pages ou Netlify) podem iniciar seus próprios deploys automáticos. Para exigir revisão antes de qualquer publicação externa, desative o deploy automático nesses projetos ou use uma branch de publicação separada.
- A sincronização usa a API oficial **Sync a fork** do GitHub, com atualização fast-forward/merge upstream. Não utiliza force push e não descarta commits próprios.
- Cada fork é processado em job independente. Um conflito em um fork não impede a tentativa nos outros. A sincronização não inicia o deploy do Firebase; após revisar as alterações, execute separadamente o workflow com `sync_forks=false`.
- Quando o GitHub não consegue sincronizar por divergência conflitante, o job daquele fork falha para permitir intervenção manual; nenhum histórico é sobrescrito.
- Configure o segredo `FORKS_SYNC_TOKEN` no repositório `centralmacatuba/servicos-jogos`. Use um Fine-grained PAT limitado aos cinco forks, com **Contents: Read and write**. Não use um token com acesso amplo à conta.
- O segredo `FIREBASE_SERVICE_ACCOUNT_CENTRALMACATUBA` continua necessário para autenticar o deploy no projeto Firebase.

Na execução manual de `Deploy Firebase Hosting`, selecione a branch `principal`. Com `sync_forks=true`, somente os forks são sincronizados. Depois de revisar os commits nos cinco repositórios, execute novamente com `sync_forks=false` para publicar. A sincronização não publica automaticamente os sites Firebase.

## Observações

- O nome do projeto e o diretório de origem permanecem padronizados com os projetos `centralmacatuba-servicos-jogos-*` e `centralmacatuba-servicos-jogos-minecraft-*`.
- Alguns IDs do Firebase Hosting são menores ou possuem sufixo porque a plataforma reserva determinados nomes ou limita o tamanho dos IDs. Isso não altera o nome, o repositório nem o diretório do projeto na Vercel, Netlify ou Cloudflare Pages.
- Os links `qzz.io` da Vercel são apresentados como principais; os links `dpdns.org` são alternativas da mesma hospedagem.
