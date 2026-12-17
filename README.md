# Kebabeo
Infraestructura segura i de alta disponibilitat para Kebabeo.es (Projecte grup 4 )
Aquest projecte  l'hem creat 4 alumnes de ASIX-Cib

## Membres d'equip:
 - Mauro Risso
 - Diego Bejarano
 - Jhon Soldado
 - Tahlyl Amin

## Estructura dels fitxers:
- /config (Fitxers de configuració del firewall, l'VPN del WireGuard, Servidors Web i BBDD).
- /docs (Diagrames de xarxa, documentació tècnica i informació de la auditoria).
- /scripts (Scripts d'automatització per al desplegament, hardening i copies de seguretat).

## Entorn virtual:
- Proxmox

## Adreçament IP i VLANs:

| ID | Nom | Subxarxa | Passarel·la | DHCP | Funció |
|:--:|:---:|:--------:|:-----------:|:----:|--------|
| 10 | SERVIDORS | 10.10.10.0/24 | 10.10.10.1 | No (IPs fixes) | Dades, registres, còpies i monitoratge. Zona més protegida |
| 20 | WEB (DMZ) | 10.10.20.0/24 | 10.10.20.1 | No (IPs fixes) | Servidors exposats a Internet |
| 30 | DESENVOLUPAMENT | 10.10.30.0/24 | 10.10.30.1 | .100 – .199 | Entorn de proves, aïllat de producció |
| 40 | OFICINA ADMIN | 10.10.40.0/24 | 10.10.40.1 | .100 – .199 | Treballadors. Rang .10–.19 reservat a administradors |
| 50 | LOCAL | 10.10.50.0/24 | 10.10.50.1 | .100 – .250 | Wi-Fi de convidats, només accés a Internet |
| — | VPN (WireGuard) | 10.10.100.0/24 | 10.10.100.1 | No (IP fixa per clau) | Túnel dels administradors remots |
| — | WAN (simulada) | 192.168.100.0/24 | 192.168.100.1 | — | Simula Internet |
