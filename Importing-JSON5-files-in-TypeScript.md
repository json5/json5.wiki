TypeScript is not capable of automatically determining the type information from a JSON5 file like It can for JSON files with the `--resolveJsonModule` flag.

To get TypeScript to import a JSON5 file, you'll need to write a `.json.d.ts` file for each JSON5 file. This is a TypeScript [declaration file](https://www.typescriptlang.org/docs/handbook/declaration-files/introduction.html) that tells TypeScript what to expect when importing the JSON5 file.

For example, if `config.json5` looks like this:

```json5
// config.json5
{
  root: '~/foo',
  depth: 10,
}
```

You might write `config.json5.d.ts` like this:

```ts
// config.json5.d.ts
export interface Config {
  root: string;
  depth: number;
}
declare const config: Config;
export default config;
```

One way to automate this is to use a tool like [quicktype](https://quicktype.io/) to generate the `.d.ts` file for you. quicktype doesn't support JSON5 natively, but JSON5 can be easily converted to JSON.

Here's an example of using quicktype and the JSON5 CLI to generate a `.d.ts` for a JSON5 file. (Works in both Bash and PowerShell.)

```bash
# convert config.json5 to JSON and pipe it to quicktype to generate config.json5.d.ts
cat config.json5 | npx json5 | npx quicktype --lang ts --top-level Config --just-types --out config.json5.d.ts

# add const declaration and default export since quicktype doesn't do this
echo 'declare const config: Config;' >> config.json5.d.ts
echo 'export default config;' >> config.json5.d.ts
```