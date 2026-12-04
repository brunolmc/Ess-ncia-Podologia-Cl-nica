# Essência Podologia & Clínica | Site

Site institucional estático (HTML + CSS, sem build) da Essência Podologia & Clínica, Alphaville Lagoa dos Ingleses, Nova Lima/MG.

## Estrutura

```
index.html            Página inicial
404.html              Página de erro
vercel.json           Configuração da Vercel (cache e cabeçalhos)
robots.txt            Regras para buscadores
sitemap.xml           Mapa do site
site.webmanifest      Ícones para celular
assets/style.css      Estilos globais e botão flutuante do WhatsApp
assets/logo/          Logos em SVG (dourado e colorido)
assets/img/           Fotos do Spa na Festa
assets/favicon.svg    Ícone da aba do navegador
assets/og-image.jpg   Imagem que aparece ao compartilhar o link
```

## 1. Publicar no GitHub

Pelo navegador, sem instalar nada:

1. Entre em github.com e clique em **New repository**.
2. Nome sugerido: `essencia-site`. Deixe como **Private** ou **Public** e clique em **Create repository**.
3. Na tela do repositório vazio, clique em **uploading an existing file**.
4. Descompacte o .zip no seu computador e arraste **o conteúdo da pasta** `essencia-site` (index.html, assets, vercel.json etc.), não a pasta em si.
5. Clique em **Commit changes**.

Pelo terminal, se preferir:

```bash
cd essencia-site
git init
git add .
git commit -m "Site Essência Podologia & Clínica"
git branch -M main
git remote add origin https://github.com/SEU-USUARIO/essencia-site.git
git push -u origin main
```

## 2. Publicar na Vercel

1. Entre em vercel.com e faça login com a conta do GitHub.
2. Clique em **Add New > Project** e escolha o repositório `essencia-site`.
3. Em **Framework Preset** escolha **Other**.
4. Deixe **Build Command** e **Output Directory** em branco (o site não precisa de build).
5. Clique em **Deploy**. Em cerca de 1 minuto o site fica no ar em um endereço `.vercel.app`.

Cada nova alteração enviada ao GitHub é publicada automaticamente.

## 3. Domínio próprio

1. Na Vercel, abra o projeto e vá em **Settings > Domains**.
2. Adicione o domínio (ex.: `essenciapodologia.com.br`) e siga as instruções de DNS no Registro.br.
3. Depois, troque `SEU-DOMINIO.com.br` pelo domínio real em `robots.txt` e `sitemap.xml`.

## 4. Ajustes rápidos

| O que mudar | Onde |
|---|---|
| WhatsApp | procure `5531993500512` no `index.html` e no `404.html` |
| Endereço | seção `id="contato"` no `index.html` |
| Missão, visão e valores | seções `id="sobre"` e `id="valores"` no `index.html` |
| Foto da clínica | bloco verde com o logo, na seção `id="inicio"` |
| Foto da recepção | veja a seção "Foto da recepção" abaixo |

Dica: use fotos em JPG ou WebP com até 1600 px de largura para o site carregar rápido.

## Identidade visual

- Dourado Essência `#BC9257`
- Verde Essência `#253823`
- Verde Folha `#18613D`
- Bronze `#7D5C2A` (destaques em texto sobre fundo claro)
- Dourado Claro `#D9BE86` (textos sobre o verde)
- Marfim `#F6F1E8` e Areia `#EFE6D6` (fundos)
- Fontes: Cormorant Garamond (títulos) e Montserrat (textos), via Google Fonts

## Foto da recepção

O bloco verde com o logo, ao lado do título "Cuidado que transforma", foi pensado para receber a foto da recepção.

1. Salve a foto como `assets/img/recepcao.jpg` (horizontal ou quadrada, cerca de 1600 px de largura).
2. No `index.html`, procure `alt="Logo Essência"` e troque a linha inteira da imagem por:

```html
<img src="assets/img/recepcao.jpg" alt="Recepção da Essência Podologia & Clínica no Center 1 Alphaville" style="position: absolute; inset: 0; width: 100%; height: 100%; object-fit: cover">
```

3. Envie as alterações ao GitHub. A Vercel publica sozinha.
