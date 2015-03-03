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

6. ./assets/css/style.css

line 7667 :
  font-size: 18px; (orginal px : 48)
