```bash
# root
yarn test ./packages/eslint-plugin-react-hooks
# package dir
npm version prerelease --preid alpha
# root
yarn build
# build/node_modules/eslint-plugin-react-hooks
npm publish --access public
```