## chakra install

npm i @chakra-ui/react @emotion/react
npx @chakra-ui/cli snippet add

layout.tsx
```
import { Provider } from "@/components/ui/provider"

export default function RootLayout(props: { children: React.ReactNode }) {
  const { children } = props
  return (
    <html suppressHydrationWarning>
      <body>
        <Provider>{children}</Provider>
      </body>
    </html>
  )
}
```

next.config.mjs
```
export default {
  experimental: {
    optimizePackageImports: ["@chakra-ui/react"],
  },
}
```
