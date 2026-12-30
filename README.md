# portfolio-helm-website

A simple personal portfolio website built with Helm and deployed on Kubernetes.

## Games

`values.yaml` lists the games on [games.aidenharwood.uk](https://games.aidenharwood.uk). `templates/games/games.yaml` gives each one its hosting and `templates/games/portal.yaml` puts it on the portal. To add one, follow the README of [portfolio-games](https://github.com/aidenharwood/portfolio-games).

Cel Blade has its own templates, because it runs a database and several servers.
