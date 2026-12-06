# feeback

This is a [Next.js](https://nextjs.org) project bootstrapped with [`create-next-app`](https://nextjs.org/docs/app/api-reference/cli/create-next-app).

## Features

- ✨ **Vercel Web Analytics** - Track page views and user interactions automatically
- 🎨 **Tailwind CSS** - For styling
- 📝 **TypeScript** - Type-safe development
- 🚀 **Next.js 16** - Latest App Router

## Getting Started

First, run the development server:

```bash
npm run dev
# or
yarn dev
# or
pnpm dev
# or
bun dev
```

Open [http://localhost:3000](http://localhost:3000) with your browser to see the result.

You can start editing the page by modifying `app/page.tsx`. The page auto-updates as you edit the file.

This project uses [`next/font`](https://nextjs.org/docs/app/building-your-application/optimizing/fonts) to automatically optimize and load [Geist](https://vercel.com/font), a new font family for Vercel.

## Vercel Web Analytics

This project is configured with [Vercel Web Analytics](https://vercel.com/docs/analytics) to track page views and user interactions.

The `<Analytics />` component from `@vercel/analytics/next` is integrated in the root layout (`app/layout.tsx`). Analytics will automatically start tracking when you deploy to Vercel and enable Web Analytics in your project dashboard.

### Local Development

Analytics work in both development and production modes. To test analytics locally:

1. Run `npm run dev`
2. Open your browser's Network tab
3. Navigate through pages to see analytics events being tracked

## Learn More

To learn more about Next.js, take a look at the following resources:

- [Next.js Documentation](https://nextjs.org/docs) - learn about Next.js features and API.
- [Learn Next.js](https://nextjs.org/learn) - an interactive Next.js tutorial.

You can check out [the Next.js GitHub repository](https://github.com/vercel/next.js) - your feedback and contributions are welcome!

## Deploy on Vercel

The easiest way to deploy your Next.js app is to use the [Vercel Platform](https://vercel.com/new?utm_medium=default-template&filter=next.js&utm_source=create-next-app&utm_campaign=create-next-app-readme) from the creators of Next.js.

Check out our [Next.js deployment documentation](https://nextjs.org/docs/app/building-your-application/deploying) for more details.
