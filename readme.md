# Домашнее задание к лекции «Модули» - Webpack

- решения должны быть построены на базе [шаблона Webpack](https://github.com/netology-code/ajs-homeworks/tree/ajs8/ci-template)

## Решение

### Убедитесь, что после экспорта, бандл запускается и работает (создайте для этого скрипт в npm, который запускает HTTP-сервер для каталога dist). HTTP-сервер выберите сами.

- В package.json файле уже был скрипт "show:dist": "live-server dist", поэтому просто установлен пакет live-server

### файл index.html (шаблон для HTMLWebpackPlugin) (содержимое файла - произвольно, скрипты и стили должны подключаться автоматически, за счёт использования HTMLWebpackPlugin и MiniCssExtractPlugin)

- HTMLWebpackPlugin уже был установлен. Был обновлен webpack.config.js файл. В секцию output добавлены две строки:
```js
  filename: 'bundle.[contenthash].js',
  clean: true,
```
- скачан пакет MiniCssExtractPlugin.
- В секцию plugins добавлены строки (webpack.config.js):
```js
  new MiniCssExtractPlugin({
    filename: 'styles.[contenthash].css'
  })
```
- обновлен правило для css лоадера:
```js
  use: [MiniCssExtractPlugin.loader, 'css-loader'],
```
