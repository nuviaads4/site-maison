# MAISON — Luxury Store Homepage

Homepage de loja de luxo construída com **Next.js 16 + TypeScript + Tailwind CSS**.

## Stack
- Next.js 16 (App Router)
- TypeScript
- Tailwind CSS v4
- Google Fonts: Cormorant Garamond + Jost

## Deploy na Vercel

### Opção 1 — Drag & drop (mais rápida)
1. Acesse [vercel.com/new](https://vercel.com/new)
2. Arraste a pasta do projeto para a área de upload
3. Vercel detecta Next.js automaticamente
4. Clique **Deploy**

### Opção 2 — Via CLI
```bash
npm i -g vercel
vercel
```

### Opção 3 — Via GitHub
1. Faça push para um repositório GitHub
2. Conecte o repo na Vercel
3. Deploy automático a cada push

## Desenvolvimento local
```bash
npm install
npm run dev
# Abra http://localhost:3000
```

## Estrutura do projeto
```
src/
├── app/
│   ├── globals.css        # Design tokens + todos os estilos
│   ├── layout.tsx         # Root layout + Google Fonts
│   └── page.tsx           # Homepage (monta os componentes)
├── components/
│   ├── NavBar.tsx          # Navegação (transparente → frosted)
│   ├── Hero.tsx            # Hero com parallax
│   ├── MarqueeBand.tsx     # Banda de texto animado
│   ├── CollectionGrid.tsx  # Grade de produtos
│   ├── ProductCard.tsx     # Card de produto reutilizável
│   ├── EditorialSplit.tsx  # Seção editorial 50/50
│   ├── CraftStrip.tsx      # 4 pilares de artesanato
│   ├── LookbookGrid.tsx    # Grade lookbook
│   ├── Testimonial.tsx     # Citação de cliente
│   ├── Newsletter.tsx      # Formulário de e-mail
│   ├── Footer.tsx          # Rodapé completo
│   ├── CustomCursor.tsx    # Cursor customizado (desktop)
│   └── ScrollReveal.tsx    # IntersectionObserver reveal
└── lib/
    └── products.ts         # Dados de produtos e looks
```

## Substituir imagens dos produtos
Os cards de produto usam gradients CSS como placeholder.
Para adicionar imagens reais, edite `ProductCard.tsx`:

```tsx
// Substitua:
<div className={`product-img-inner ${product.imgClass}`} />

// Por:
<Image src={product.image} alt={product.name} fill className="object-cover" />
```

E adicione o campo `image` em `src/lib/products.ts`.
