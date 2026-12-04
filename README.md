# Convite – Aniversário do Vicente

Site estático (HTML + imagens). Não precisa de build.

## Publicar no Vercel
1. No GitHub, crie um repositório novo e envie todo o conteúdo desta pasta (arraste os arquivos e a pasta `assets` para a página do repositório).
2. No Vercel: **Add New > Project**, escolha o repositório e clique em **Deploy**.
   - Framework Preset: **Other**
   - Build Command: deixe vazio. Output Directory: deixe vazio.

## Onde editar
- **Dados da festa** (data, horário, local, WhatsApp): em `index.html`, procure por `var FESTA=` (início do script).
- **Calendário**: o botão baixa o arquivo `aniversario-vicente.ics`. Se mudar data, horário ou local, edite este arquivo também (DTSTART, DTEND e LOCATION, em horário UTC).
- **Fundo em alta resolução**: substitua `assets/bg.jpg` por outro arquivo com o mesmo nome e proporção 16:9.
- **Prévia no WhatsApp**: depois de publicar, adicione em `index.html`, junto das outras tags `og:`:
  `<meta property="og:image" content="https://SEU-SITE.vercel.app/assets/og.jpg">`
