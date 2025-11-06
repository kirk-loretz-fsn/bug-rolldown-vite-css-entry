# Steps to reproduce

1. Build with rollup `vite`.

   ```shell
   pnpm install

   pnpm build
   ```

2. Observe that no `style-[hash].js` file is created. Also, the manifest.json says that the `"file"` for `"src/style.css"` is a `.css` file.

3. Now, switch to `rolldown-vite`.

   ```shell
   pnpm add -D vite@npm:rolldown-vite@7.2.0

   pnpm build
   ```

4. Observe that a `style-[hash].js` file is created, containing only `/* empty css              */`. The manifest.json says that the `"file"` for `"src/style.css"` is this `.js` file.
