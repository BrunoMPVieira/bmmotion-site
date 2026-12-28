# BMMotion — site

Site estático (HTML, CSS e JS puros) de vídeos cinematic, shorts e intros para MU Online.
Publicado no Netlify: https://bmmotion.online

- Sem etapa de build: o Netlify publica a raiz do repositório (`netlify.toml`).
- Cores e tipografia: `assets/css/style.css` (bloco `:root`).
- Interações: `assets/js/main.js`.

## Parceria oficial — ZenMU (registrada em 13/12/2026)

A BMMotion é a Video Maker oficial do ZenMU (MU Online, Season 2). A seção fica em `index.html`
(`#parceiro-oficial`), logo depois da faixa amarela e antes de "Por trás de cada frame";
os estilos estão no bloco "Parceiro oficial · ZenMU" no fim de `assets/css/style.css`.

**Logo:** `parceiros/zenmu-logo.png` (327×334, fundo transparente) + `parceiros/zenmu-logo.webp`
(sem perdas, mesmos pixels). É a logo normal do cabeçalho de https://zenmu.com.br
(`/templates/celestial-aegis/img/logo-zen.png`), conferida pixel a pixel com o arquivo enviado
pelo Bruno. **Não usar** `logo-zen-natal.png` (versão de Natal, com gorro) nem `logo.svg`
(ícone genérico do template).

**Links oficiais confirmados** (rodapé de https://zenmu.com.br em 13/12/2026):

| Rede | Link | Como foi confirmado |
|---|---|---|
| Site | https://zenmu.com.br/ | site oficial |
| Instagram | https://www.instagram.com/zenmuseason2 | rodapé do site; o perfil "ZenMu (@zenmuseason2)" aponta de volta para zenmu.com.br |
| Discord | https://discord.gg/c9f3tJwjuN | rodapé do site; convite válido, servidor "ZenMu - Season 2" |
| WhatsApp | https://zenmu.com.br/whatsappgroups | rodapé do site; a página avisa que o ZenMU **não tem grupo oficial**, só grupos da comunidade, por isso o rótulo é "Grupos da comunidade" |

**Fora da seção:** Facebook (o link no site é só `https://facebook.com/`, sem página) e YouTube
(o site não indica canal oficial; o vídeo embutido é de criador).

**Vídeo:** `assets/video/short-zenmu.mp4` (vertical 720×1280, enviado pelo Bruno) + pôster.

**Botões de contato da seção:**
- "Quero ser parceiro oficial": mesmo WhatsApp do site (5511994223692) com a mensagem
  "Olá, BMMotion! Vi que a BMMotion é a Video Maker oficial do ZenMU e quero uma parceria de
  vídeos para o meu servidor. Não quero mais me preocupar com edição. Podemos conversar?"
- Grupo de clientes BMMotion: https://chat.whatsapp.com/G8Bi1B5B8oh7ZcTnYlpCbK

## Parcerias oficiais — MU LOTUS e MU PVP (registradas em 28/12/2026)

Cards em `index.html` (`#parceiro-mulotus` e `#parceiro-mupvp`), logo abaixo do ZenMU e no mesmo layout.
Logos enviadas pelo Bruno, reduzidas para 720 px: `parceiros/mulotus-logo.*` e `parceiros/mupvp-logo.*`.
Links informados pelo Bruno.

| Parceiro | Season | Site | Redes |
|---|---|---|---|
| MU LOTUS | 2 | http://mulotus.net/ | [Discord](https://discord.com/invite/pDmB2dfk4u), [Instagram](https://www.instagram.com/mulotusonline), [YouTube](https://www.youtube.com/@MuLotus), [WhatsApp](https://chat.whatsapp.com/CdIK99bCgtXA2RWqMLSnc2), [Facebook](https://www.facebook.com/profile.php?id=61591806652197) |
| MU PVP | 6 | https://mupvp.net/ | só [WhatsApp](https://chat.whatsapp.com/GE6kXXr2B1yCw8K3UTOCr6) |

**Contador do MU PVP:** conta até 18/01/2027 20:00 de Brasília, a mesma data do contador de https://mupvp.net
(conferida em 28/12/2026). Se o servidor mudar a data, atualizar `data-countdown` e o texto em `index.html`.
Ao zerar, só o contador some.

**Vídeos:** o MU LOTUS usa `assets/video/short-mu-lotus-halloween.mp4`. O MU PVP ainda não tem vídeo e mostra
o quadro "Em breve" (`.soon`); quando o vídeo chegar, trocar esse bloco pelo botão `.short-media` dos outros cards.

## Portfólio — alterações de 13/12/2026
- MU AX: o vídeo do YouTube (`AGCszsNfr1c`) foi trocado pelo novo trailer local `assets/video/mu-ax.mp4`.
- Louis Emulator saiu do grid de trabalhos e deu lugar ao MU TRON (`assets/video/mu-tron.mp4`).
  A página `trabalhos/louis-emulator-mu-online/` e os links do rodapé continuam no ar.
- MU SACRED: miniatura agora é local (`assets/video/mu-sacred-poster.jpg`), sem depender do YouTube.
- Números do topo: "+70 servidores de MU Online desde 2017" (informado pelo Bruno), no lugar de "6 servidores no portfólio".
