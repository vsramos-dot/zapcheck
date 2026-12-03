# ZapCheck · zapcheck.ca · Lab 2 · DMGC 500

Site estático de seis páginas (inglês) com seis páginas espelho em português.
Todas as referências citadas ficam em `references.html` / `pt/referencias.html`;
as outras páginas mantêm os links das matérias no texto e apontam para lá.
HTML e CSS puros, sem JavaScript e sem passo de build: os arquivos desta pasta
são o site.

## Estrutura

```
index.html            Home                     ↔ pt/index.html           Início
about.html            About                    ↔ pt/sobre.html           Sobre
the-algorithm.html    The Algorithm (Content 1)↔ pt/o-algoritmo.html     O algoritmo
case-study.html       Case Study: October 25   ↔ pt/estudo-de-caso.html  Estudo de caso
resources.html        Resources (Blog/Resource)↔ pt/recursos.html        Recursos
references.html       References               ↔ pt/referencias.html     Referências
css/style.css         paleta "Floresta e neve", fontes e layout (um arquivo para as 10 páginas)
images/               espaços reservados (SVG) para as ilustrações originais
images/brand/         logo e ícones do ZapCheck (do zapcheck-logo-pack.zip)
CNAME                 domínio zapcheck.ca para o GitHub Pages
```

Marca: o cabeçalho usa `zapcheck-logo-horizontal-reversed.svg` (versão clara,
para o fundo Floresta). O ícone da aba é `zapcheck-site-icon.svg`, com
`zapcheck-site-icon-512.png` para iPhone/Android. A imagem que aparece quando
alguém compartilha o link no WhatsApp ou nas redes é `zapcheck-avatar-1024.png`.
Para usar o logo sobre fundo claro, há `zapcheck-logo-horizontal.svg`.

O botão de idioma ("Português" / "English") fica sempre no canto superior
direito do cabeçalho e leva à página equivalente no outro idioma.

## Ver no computador

Abra `index.html` no navegador (duplo clique). Para testar como num servidor:

```bash
cd ~/meu-site && python3 -m http.server 8000
```

e acesse http://localhost:8000.

## Publicar de graça

### Opção A: Netlify Drop (mais rápido, sem Git)

1. Acesse https://app.netlify.com/drop e entre com uma conta gratuita.
2. Arraste a pasta `meu-site` inteira para a página.
3. O Netlify devolve um endereço do tipo `nome-aleatorio.netlify.app`.
   Em *Site configuration → Change site name* você troca o nome.
4. Para atualizar depois, em *Deploys*, arraste a pasta de novo.

### Opção B: GitHub Pages

1. Crie um repositório público no GitHub (por exemplo `meu-site`).
2. Envie os arquivos:

   ```bash
   cd ~/meu-site
   git init
   git add .
   git commit -m "Lab 2 site"
   git branch -M main
   git remote add origin https://github.com/SEU-USUARIO/meu-site.git
   git push -u origin main
   ```

3. No repositório: *Settings → Pages → Build and deployment → Source: Deploy
   from a branch*, branch `main`, pasta `/ (root)`, *Save*.
4. Em um ou dois minutos o site fica em
   `https://SEU-USUARIO.github.io/meu-site/`.

Todos os links são relativos, então o site funciona em qualquer uma das duas
opções sem mudar nada.

### Ligar o domínio zapcheck.ca

Escolha **uma** das duas hospedagens e configure o DNS no painel de onde o
domínio foi registrado. Os valores abaixo são os publicados por GitHub e
Netlify; confira na documentação deles antes de salvar.

**GitHub Pages.** O arquivo `CNAME` desta pasta já contém `zapcheck.ca`.

1. *Settings → Pages → Custom domain*: digite `zapcheck.ca` e salve.
2. No DNS do domínio:
   - Registros **A** para `zapcheck.ca` (`@`): `185.199.108.153`,
     `185.199.109.153`, `185.199.110.153`, `185.199.111.153`
   - Registro **CNAME** para `www`: `SEU-USUARIO.github.io`
3. Quando o certificado sair (pode levar até um dia), marque
   *Enforce HTTPS*.

**Netlify.** O arquivo `CNAME` é ignorado; pode deixar.

1. *Domain management → Add a domain*: `zapcheck.ca`.
2. No DNS do domínio, use os valores que o Netlify mostrar (em geral um
   registro **A** para `@` apontando ao balanceador do Netlify e um **CNAME**
   de `www` para `nome-do-site.netlify.app`), ou passe o domínio para o
   Netlify DNS.
3. O HTTPS é emitido automaticamente.

Os endereços completos (`https://zapcheck.ca/...`) aparecem só nas tags
`canonical`, `hreflang` e `og:` do cabeçalho de cada página, que servem para o
Google e para a prévia do link no WhatsApp. A navegação continua relativa.

### Antes de entregar

- Abra o link numa **janela privada** e clique em cada item do menu e no botão
  de idioma das 12 páginas.
- Abra no celular.
- Procure `[TODO` em todos os arquivos: nenhum marcador pode sobrar.

```bash
grep -rn "TODO" --include=*.html ~/meu-site
```

## Como preencher o que falta

Todo texto que falta aparece no site como uma caixa amarela tracejada
`[TODO: ...]`. Troque o marcador pelo texto final, nas duas versões (inglês e
português).

- **Ilustrações:** salve a imagem final em `images/` com o mesmo nome do
  espaço reservado (ou troque o `src`), mantenha `width`/`height` coerentes,
  revise o `alt` e preencha o crédito na legenda.
- **Cartões "Cheque antes de compartilhar":** o site mostra e oferece para
  baixar `images/card-check-N.png` (1200×1500, o formato que o WhatsApp
  aceita). O `card-check-N.svg` ao lado é o original editável. Depois de mudar
  um SVG, gere o PNG de novo com o Chrome:

  ```bash
  cd ~/meu-site/images && "/Applications/Google Chrome.app/Contents/MacOS/Google Chrome" --headless=new --hide-scrollbars --force-device-scale-factor=2 --window-size=600,750 --screenshot="$PWD/card-check-1.png" "file://$PWD/card-check-1.svg"
  ```

- **Áudio dos episódios:** o piloto (em inglês) está em
  `audio/zapcheck-cast-ep1-en.mp3`, com player e botão de download no Início e
  na Home. Para os episódios 2 e 3, há um comentário HTML com o `<audio>`
  pronto: salve o MP3 em `audio/`, troque `AUDIO-URL`/`URL-DO-AUDIO` pelo
  caminho e tire o selo "Em breve".
- **Comunidade do WhatsApp:** o botão "Entrar na comunidade" aparece em
  `index.html`, `resources.html`, `pt/index.html` e `pt/recursos.html`. Se o
  link de convite mudar (por exemplo, se você redefinir o link no WhatsApp),
  troque o endereço `https://chat.whatsapp.com/...` nos quatro arquivos.

## Cores e contraste (WCAG AA)

| Texto / fundo | Contraste |
|---|---|
| Grafite #1F2A26 sobre Neve #F7F8F6 | 13,9 : 1 |
| Floresta #0F3D2E sobre Neve | 11,4 : 1 |
| Neve sobre Floresta (menu, rodapé) | 11,4 : 1 |
| Bórdo #C8372D (links) sobre Neve | 4,9 : 1 |
| Bórdo sobre o painel #EEF3F0 | 4,6 : 1 |
| Ouro #E8B923 sobre Floresta | 6,6 : 1 |

O Ouro sobre Neve dá só 1,7 : 1, por isso ele aparece apenas em bordas e
detalhes, nunca como cor de texto sobre fundo claro.

Fontes: Fraunces (títulos) e Source Sans 3 (texto), carregadas do Google Fonts.
Sem internet, o navegador usa Georgia e a fonte do sistema.
