# 🖥️ DARNEYLAB — Homelab de infraestructura propia

Proyecto personal de infraestructura real, no una demo ni un laboratorio de
pruebas desechable: tres servidores físicos en producción continua, sirviendo
servicios reales (nube personal, gestor de contraseñas, DNS, streaming,
automatización) día a día desde hace meses.

Documentado como registro técnico de decisiones, migraciones y problemas
reales resueltos — incluyendo los que no salieron bien a la primera.

🌐 Web en vivo: [darneylab.local](https://darneylab.local:8443/) *(red local;
publicación pública en curso — ver sección "Próximos pasos")*

---

## 🏗️ Infraestructura

| Equipo | Rol | Hardware |
|---|---|---|
| **usv01** | Servidor Docker — media stack + Nextcloud + Pi-hole secundario | Intel i5-10500T (6c/12t), 32GB RAM |
| **usv02** | Servidor Docker — Vaultwarden, sitios web, automatización, Pi-hole primario | Intel i5-6500 (4c), 32GB RAM |
| **wsv01** | Windows Server — Active Directory + PKI interna | Lenovo ThinkCentre M710q |
| **OPNsense** | Firewall / router / DHCP+DNS | — |
| Switch gestionable | TP-Link TL-SG608E | — |

## 📍 Topología de red

![Topología DARNEYLAB](TOPOLOGIA%20RED%20HOMELAB%20DARNEYLAB.jpg)

Red segmentada en VLANs (servidores, almacenamiento, clientes/Wi-Fi,
firewall), validada primero en Cisco Packet Tracer antes de aplicarla al
hardware real:

![Simulación Packet Tracer](PACKET_TRACER_VLANS_SIMULACION.png.PNG)

## 🐳 Servicios en producción (Docker)

| Servicio | Qué hace |
|---|---|
| Nextcloud | Nube personal (fotos, archivos) |
| Vaultwarden | Gestor de contraseñas propio (compatible Bitwarden) |
| Pi-hole (×2) | DNS con bloqueo de publicidad, con failover entre los dos nodos |
| Jellyfin | Streaming de medios |
| n8n | Automatización de flujos de trabajo |
| Radarr / Bazarr / qBittorrent / Jackett | Gestión automatizada de biblioteca multimedia |
| nginx (proxy reverso) | Enrutamiento por hostname + terminación TLS para los sitios propios |

## 🔁 De Kubernetes a Docker: una decisión, no un accidente

El homelab corrió originalmente sobre un **clúster k3s de 3 nodos** con alta
disponibilidad. En diciembre de 2026 se retiró por completo y se reconstruyó
todo desde cero en **Docker plano**, como ejercicio deliberado de práctica y
por una razón concreta: para la escala real de este homelab (un puñado de
servicios, dos servidores), Kubernetes añadía complejidad operativa
(Longhorn, Traefik, CNI, etcd) sin un beneficio proporcional. Docker Compose
resultó más simple de operar, depurar y documentar — la lección de ingeniería
más valiosa de todo el proyecto no fue montar el clúster, sino reconocer
cuándo desmontarlo.

## 🗺️ Progreso del proyecto

| Fase | Estado |
|---|---|
| Topología y segmentación VLANs | ✅ Completado |
| Simulación VLANs (Packet Tracer) | ✅ Completado |
| Active Directory + PKI interna (wsv01) | ✅ Completado, en producción |
| OPNsense (NAT, routing, firewall, DNS/DHCP redundante) | ✅ Completado |
| Clúster Kubernetes (k3s, 3 nodos HA) | 🗄️ Retirado deliberadamente — ver arriba |
| Migración completa a Docker (2 hosts) | ✅ Completado |
| Redundancia DNS (Pi-hole doble + failover) | ✅ Completado, verificado en vivo |
| Publicación pública segura (Cloudflare Tunnel + dominio propio) | 🔨 En curso |
| Resiliencia ante cortes de energía (UPS) | 📋 Pendiente |

## 📬 Contacto

- 💼 [LinkedIn](https://www.linkedin.com/in/didhier-palacios)
- 📧 didhierpalacios@gmail.com
