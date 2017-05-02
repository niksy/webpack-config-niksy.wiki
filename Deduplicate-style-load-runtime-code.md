By default, style load runtime code is duplicated in every chunk that needs styles, but that is unecessary and that runtime code can be moved to either it’s own entry point or merged with bootstrap entry point.

http://stackoverflow.com/questions/42293806/deduplicate-style-loader-and-css-loader-runtime-code

```js
module.exports = {
    entries: {
        runtime: [
            'style-loader/addStyles',
            'css-loader/lib/css-base',
        ]
    },
    plugins: [
        new webpack.optimize.CommonsChunkPlugin({
            names: ['runtime'],
            minChunks: Infinity
        }),
        new webpack.NormalModuleReplacementPlugin(new RegExp('style-loader/addStyles'), require.resolve('style-loader/addStyles')),
        new webpack.NormalModuleReplacementPlugin(new RegExp('css-loader/lib/css-base'), require.resolve('css-loader/lib/css-base'))
    ]
};
```