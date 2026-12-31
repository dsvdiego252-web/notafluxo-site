# NotaFluxo — Site institucional

Landing page estática (HTML + CSS num arquivo só, sem build). Pronta para GitHub + Vercel.

## Publicar

1. Crie um repositório no GitHub (ex.: `notafluxo-site`) e suba o `index.html`:
   ```bash
   git init
   git add index.html README.md
   git commit -m "Site NotaFluxo"
   git branch -M main
   git remote add origin https://github.com/SEU-USUARIO/notafluxo-site.git
   git push -u origin main
   ```
2. Na Vercel: **Add New → Project → Import** o repositório. Framework preset: **Other**. Sem comando de build, sem pasta de output — deploy direto.
3. (Opcional) Aponte o domínio próprio em **Settings → Domains**.

## Antes de divulgar

- [x] WhatsApp confirmado: 16 99295-6215 (botões) e 16 99360-1822 (final da página e rodapé) — buscar por `wa.me` no `index.html`.
- [x] Logo oficial aplicada.
- [ ] Depois da primeira nota real com IBS/CBS, procuração e cancelamento, tirar o selo "Validado só em ambiente de teste" (classe `teste`) do `index.html`.
- [ ] Definir se entra preço na página (hoje está só "solicitar demonstração").
