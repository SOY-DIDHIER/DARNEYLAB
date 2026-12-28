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

## 🧰 Stack técnico

`Windows Server` · `Active Directory (AD DS)` · `PKI / CA interna (AD CS)` ·
`Ubuntu Server` · `Docker` · `Docker Compose` · `OPNsense (firewall/router)` ·
`VPN WireGuard` · `VLANs / segmentación de red` · `UniFi Network` ·
`DNS (Pi-hole)` · `Cisco Packet Tracer` · `Switches gestionables` ·
`nginx (proxy reverso)` · `MongoDB` · `Automatización (n8n)`

---

## 🏗️ Infraestructura

| Equipo | Rol | Hardware |
|---|---|---|
| **usv01** | Ubuntu Server + Docker — media stack + Nextcloud + Pi-hole secundario | Intel i5-10500T (6c/12t), 32GB RAM |
| **usv02** | Ubuntu Server + Docker — Vaultwarden, sitios web, automatización, Pi-hole primario | Intel i5-6500 (4c), 32GB RAM |
| **wsv01** | Windows Server 2022 — Active Directory (AD DS) + PKI interna (AD CS) | Lenovo ThinkCentre M710q |
| **OPNsense** | Firewall / router / DHCP+DNS | — |
| Switch gestionable | TP-Link TL-SG608E | — |

## 📍 Topología de red

![Topología DARNEYLAB](TOPOLOGIA%20RED%20HOMELAB%20DARNEYLAB.jpg)

Red segmentada en VLANs (servidores, almacenamiento, clientes/Wi-Fi,
firewall), validada primero en Cisco Packet Tracer antes de aplicarla al
hardware real:

![Simulación Packet Tracer](PACKET_TRACER_VLANS_SIMULACION.png.PNG)

🗺️ **[Ver diagrama de red objetivo](Diagrama%20DarneyLab.drawio)** — el
diseño final hacia el que avanza la segmentación (VLANs, interfaces,
enlaces), abierto directamente en el visor de diagramas de GitHub. No todo
lo que muestra está implementado todavía; se actualiza a medida que el
homelab avanza (ver "Progreso del proyecto" más abajo).

## 🔥 OPNsense — Firewall y segmentación

Firewall/router con segmentación en **7 interfaces/VLANs** (servidores,
almacenamiento, clientes Wi-Fi, administración, firewall, VPN), reglas de
firewall por interfaz, DNS/DHCP redundante (ver sección DNS más abajo) y
acceso remoto vía VPN WireGuard.

*(Capturas de la configuración real — dashboard, interfaces/VLANs, reglas de
firewall, DNS/DHCP, WireGuard — en [`capturas/opnsense/`](capturas/opnsense/),
se irán agregando a medida que se documenten.)*

## 🔐 Active Directory — Windows Server

Controlador de dominio con **AD DS** (usuarios, grupos, unidades
organizativas), **directivas de grupo (GPO)** aplicadas, y **PKI interna
(AD CS)** emitiendo certificados propios para los servicios internos del
homelab (evitando advertencias de certificado no confiable en la red local).

*(Capturas de usuarios/equipos, directivas de grupo, la CA/PKI y el estado
del controlador de dominio en
[`capturas/active-directory/`](capturas/active-directory/), se irán
agregando a medida que se documenten.)*

## 📶 Gestión de red Wi-Fi (UniFi)

Access point UniFi gestionado vía **UniFi Network Server**, incluyendo
troubleshooting real de administración de sistemas:

- **Recuperación de acceso sin reset destructivo**: tras quedar bloqueado el
  login del controller (sin servidor SMTP configurado para el reset por
  correo), se diagnosticó y corrigió el hash de contraseña directamente en la
  base de datos **MongoDB** embebida del controller (`SHA-512 crypt`),
  evitando el factory-reset del access point que sugería la propia interfaz.
- **Reasignación de VLAN en caliente**: migración del AP de una VLAN a otra
  mediante reconfiguración del puerto del switch gestionable, con el
  dispositivo re-aprovisionando su IP por DHCP en la subred correcta sin
  intervención manual en el propio equipo.
- **Migración de plataforma en curso**: traslado del controller desde
  instalación nativa a un contenedor Docker, incluyendo exportación/
  restauración de configuración completa (redes, VLANs, SSIDs) entre
  instancias. Bloqueo real identificado y documentado: la versión actual de
  UniFi no expone la función de reasignar el punto de acceso a un controller
  distinto desde la interfaz web — requiere acceso SSH directo al equipo,
  cuya credencial no está disponible por diseño en esta versión del
  firmware. Solución validada pendiente de ejecutar: factory-reset físico del
  access point y re-adopción desde el controller nuevo.

*(Capturas del dashboard, redes/VLANs/SSIDs y el access point gestionado en
[`capturas/unifi/`](capturas/unifi/), se irán agregando a medida que se
documenten.)*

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

*(Capturas de `docker ps` en ambos hosts y configuraciones `docker-compose`
representativas en [`capturas/docker/`](capturas/docker/), se irán agregando
a medida que se documenten.)*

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
