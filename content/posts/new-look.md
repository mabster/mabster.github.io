+++
title = "A New Look"
date = 2026-12-05T15:01:38+11:00
draft = false
slug = "new-look"
authors = []
tags = ['hugo']
categories = []
externalLink = ""
series = []
+++

A fresh coat of paint for mabster.net!

<!--more-->

Until now, mabster.net has been using the [Coder](https://github.com/luizdepra/hugo-coder/) theme for Hugo. It's an awesome theme with lots of great features, but unfortunately the latest version of Hugo no longer supports Sass out of the box, and Coder still uses Sass. So I was left with two options:

1. Figure out how to install a Sass compiler as a separate step in the GitHub Actions workflow, or
2. Make my own theme!

I chose the latter, and this is it!

As you can likely tell, it's heavily inspired by Coder. But I wrote all the CSS from scratch using modern CSS techniques like light-dark() and grid layout, and incorporated some of the features I'd already added to this site like the "View on GitHub" link in posts.

If you're interested in stealing this theme, or turning it into an official Hugo theme, please do! But let me know! I've called the theme simply "mabster" and you'll find it under the [/themes](https://github.com/mabster/mabster.github.io/tree/main/themes) folder for the site on GitHub.