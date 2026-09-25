> ℹ️ Which app reads which `.env` file: README § [Configuration you may want to change](https://github.com/a-gondolkodas-orome/durer-aion/blob/main/README.md#configuration-you-may-want-to-change). `npm run setup` creates them.

We have monorepo: apps and packages.

Apps have env files, while packages do not have env file. (We need to pass each value to packages, e.g. common frontend.)