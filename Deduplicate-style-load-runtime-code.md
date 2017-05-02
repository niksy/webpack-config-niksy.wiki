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