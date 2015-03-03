Welcome to the english.collearning.com wiki!

This website is based on Boston theme.

[Update History]

1. copy full-slide10.jpg into "/var/www/ghost/content/themes/boston/assets/images/content"

2. ./patials/menu.hbs

line 5:
        <nav id="navigation" class="navbar navbar-default remove-left-red" role="navigation">
line 14:
        {{! Change your logo or name here }}
        {{!<a class="navbar-brand" href="/"><strong>Bos</strong>ton</a>}}
        <a class="navbar-brand" href="/">English Academy</a>

3. ./index.hbs

line 15:
        {{> header-slogan}}

4. ./partials/header-slogan.hbs
line 5:
{{!
                <p class="h2">
                    TRUST US</br>
                </p>
                <p class="h1 square">
                    <strong>WE ARE</strong></br>
                </p>
                <p class="h3">
                    DESIGNERS
                </p>
}}
                <p class="h4">
                    </br>
                </p>
                <p class="h4">
                    collaborative & lean</br>
                </p>
                <p class="h3">
                    learning</br>
                </p>

line 38:
                {{!<img src="/assets/images/content/full-slider9.jpg" alt="preview">}}
                <img src="/assets/images/content/full-slider10.jpg" alt="preview">

5../partials/footer.hbs

line 3:
    {{!<div class="container text-center padding-small">}}
    <div class="container text-center padding-bottom-small">

updated many lines related to social icons T.T

line 85:
        {{!<p class="copy">Copyright © 2014 CreateIT</p>>}}
        <p class="copy">2015©collearning. All right reserved.</p> 

5. update font awesome(./assets/awesome) into version 4.3.0 to use the lates icons
   replace font-awesome.less in ./assets/less with the latest file

6. ./assets/css/style.css

line 5982: version update
  src: url('../awesome/fonts/fontawesome-webfont.eot?v=4.3.0');
  src: url('../awesome/fonts/fontawesome-webfont.eot?#iefix&v=4.3.0') format('embedded-opentype'), url('../awesome/fonts/fontawesome-webfont.woff?v=4.3.0') format('woff'), url('../awesome/fonts/fontawesome-webfont.ttf?v=4.3.0') format('truetype'), url('../awesome/fonts/fontawesome-webfont.svg?v=4.3.0#fontawesomeregular') format('svg');

line 7312: add some icons
.fa-send:before,
.fa-paper-plane:before {
  content: "\f1d8";
}


line 7667:
  font-size: 18px; (orginal px : 48)

5. default.hbs

line 42:
{{!
<a href="#top" id="toTop" class="btn-scroll"><i class="fa fa-chevron-up"></i><span class="sr-only">Back to top</span></a>
}}