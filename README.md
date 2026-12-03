# SpiderFoot OSINT Lab · Docker + AlmaLinux

Laboratorio de ciberseguridad: instalación y uso de [SpiderFoot](https://github.com/smicallef/spiderfoot), herramienta de código abierto que automatiza la recopilación de información pública (OSINT).

**Tecnologías:** AlmaLinux 9 · Docker Compose · SpiderFoot 4.0 · VMware Workstation

## Entorno
Máquina virtual con 2 vCPU, 4 GB de RAM, 20 GB de disco y red en modo puente.

## Instalación
Como `root` en AlmaLinux 9:

```bash
dnf install -y dnf-plugins-core git
dnf config-manager --add-repo https://download.docker.com/linux/rhel/docker-ce.repo
dnf install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
systemctl enable --now docker

git clone https://github.com/smicallef/spiderfoot.git
cd spiderfoot
docker compose up -d
docker compose ps
```

La interfaz queda en `http://IP-DE-LA-VM:5001`. No la expongas a internet.

## Prueba realizada
Escaneo **Passive** de `vulnweb.com`, un dominio público de pruebas de seguridad.

| Resumen | Grafo de relaciones |
|---|---|
| ![Resumen del escaneo](img/resumen.png) | ![Grafo de relaciones](img/grafo.png) |

![Resultados por tipo de dato](img/resultados.png)

## Uso responsable
Utiliza la herramienta solo sobre objetivos propios o autorizados. SpiderFoot es un proyecto de terceros con licencia MIT; este repositorio solo documenta su despliegue y uso.
