<!-- Projekt.md - Autoheal - START -->
# Docker Stack: Autoheal (automatischer Container-Neustart)

Autoheal ueberwacht Docker-Container anhand ihres Healthcheck-Status und startet
Container, die als `unhealthy` markiert sind, automatisch neu. Einfaches
Self-Healing ohne vollstaendigen Orchestrator (kein Kubernetes noetig).

Ueberwacht werden nur Container mit dem Label `autoheal=true`.

## Projektseite auf GitHub und Doku
<https://github.com/willfarrell/docker-autoheal>

## Docker Hub
<https://hub.docker.com/r/willfarrell/autoheal>
<!-- Projekt.md - Autoheal - ENDE -->
