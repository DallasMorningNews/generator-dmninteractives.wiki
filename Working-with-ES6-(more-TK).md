Here's a quick tutorial for using re-usable graphics in a `page-generator`-type project.

1. Install jQuery & choropleth.

    npm i -S jquery

    npm i -S dmn-elex-usa-choropleth

2. Add "#chart" div to article.

    _I did this like so, between the first and second `<p>` tags:_

        <div id="chart" class="inline-block"></div>

3. Add choropleth styles to the bundled SCSS file.

    _Append the following to `./src/scss/styles.scss`:_

        #chart {
          height: 420px;
        }

        $UsaChoropleth-container: '#chart';

        $font-family-sans-serif: $sans;
        $chartGrey: #808080;
        $tooEarlyLabelGrey: #A9A9A9;
        $choroplethLineStrokeColor: #DDDDDD;

        @import '../../node_modules/dmn-elex-usa-choropleth/src/scss/chart-styles';
        @import '../../node_modules/dmn-elex-usa-choropleth/src/scss/lead-classes';

4. Add data to `./src/assets/`.

    _You'll need two files:_

    -   [Remote `./dist/data/update.json`](https://raw.githubusercontent.com/DallasMorningNews/dmn-elex-usa-choropleth/master/dist/data/update.json?token=AAn3du8201lV7cJRsHVMH7Mu7ciKpTmZks5YnnA_wA%3D%3D), saved as `./src/assets/choropleth.json`.
    -   [Remote `./dist/data/us.json`](https://raw.githubusercontent.com/DallasMorningNews/dmn-elex-usa-choropleth/master/dist/data/us.json?token=AAn3dqQmU2RiX-UmwpJTfE2PUQIVDnnhks5Ynm6UwA%3D%3D), saved as `./src/assets/usa.topojson`.

5. Add the JS to enable the chart.

    _Replace the contents of `./src/js/scripts.js` with the following:_

        import $ from 'jquery';
        import UsaChoropleth from 'dmn-elex-usa-choropleth';

        const myChart = new UsaChoropleth();

        $.getJSON('assets/choropleth.json', (data) => {
          $.getJSON('assets/usa.topojson', (geoData) => {
            myChart.create('#chart', data, geoData);
          });
        });
