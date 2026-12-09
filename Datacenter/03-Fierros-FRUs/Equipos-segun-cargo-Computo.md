---
created: 2026-12-09
tags: [datacenter, cargo, computo, fierros, fabricato, hard]
---

# 🖥️ Equipos que manipulo según mi cargo — foco cómputo

> Cargo: Técnico Especialista Data Center Hardware (DCs de IA). Fuente: XIO Fabricato (74 racks · 637 equipos) + inventario HARD.
> Rol: despliegue, preventivo/correctivo, diagnóstico, reemplazo FRUs, RMA, commissioning, inventarios, DCIM.

---

## 1. CÓMPUTO — tu cancha principal

| Equipo | Cant | Qué es | FRUs que SÍ tocas | Regla |
|---|---|---|---|---|
| **SYS-422GS** 4U liquid | 144 | Servidor GPU 8× B300 + 2 Xeon 6700. Entrenamiento/inferencia | 4× PSU 6.6kW (hot-swap), 4× fan, 32× DIMM DDR5, 8× E1.S NVMe, GPU tray | 84kg — 2 personas. PSU en caliente sí, resto con shutdown. `nvidia-smi` + Xid antes de RMA |
| **ARS-121GL** 1U liquid | 144 | Tray plataforma GB300/Blackwell (busbar DC) | E1.S hot-swap, módulos por busbar | Confirmar rol exacto en sitio. No forzar busbar |
| **SYS-122H-TN** 1U | 12 | Servidor general: virtualización, APIs, orquestación | PSU, fan, DIMM, 8× disco 2.5", AIOM | El más noble para practicar FRU |
| **ASG-1115S** 1U | 9 | Storage NVMe (16× E3.S frontales) | 16× NVMe hot-swap frontal, PSU, fan | AMD EPYC. Cuidado con datasets — ventana siempre |
| **XE 9680** 6U (HARD) | 4 | Servidor GPU 8× GPU, NVLink + ConnectX RDMA | PSU, fan, DIMM, SSD, GPU completa | SOP + LEDs + iDRAC + temp GPU. ESD + 2 personas |
| **R660** 1U (HARD) | 4 | Propósito general, gestión, virtualización | PSU, fan, DIMM, disco (los más intervenidos) | Foto cableado + drenar power (ambas PSU). POST + iDRAC después |

### Diagnóstico antes de tocar (cómputo)
1. LED → foto · 2. BMC/iDRAC SEL → exportar · 3. `nvidia-smi` / `dmidecode` / `nvme list` → evidencia · 4. Decisión FRU específico
5. Después: LED verde + equipo reconoce FRU + sin errores nuevos + DCIM (serial viejo→nuevo) + ticket

## 2. RED — la tocas porque el cómputo vive ahí

| Equipo | Cant | Tu interacción |
|---|---|---|
| NVLink SW SSE-NVL72SW (1/rack) | 72 | No lleva IP. Si falla: entreno lento/caído. No lo rebootees sin MOP |
| Q3400-RA IB 800G (16 leaf + 8 spine) | 24 | Revisar ópticos Tx/Rx, FEC/CRC, fans/PSU. Ventana + aislar tráfico antes de reboot |
| SN5610 Core/GFE/HPS/CPDL 800G | 12 | Backup config antes. Foto cableado MPO. FRU: PSU, fan, óptico |
| SN2201 OOB 1G (tu red) | 52 | Puerta SSH/BMC de TODO. Si lo tumbas pierdes consola. Etiquetar uplinks |
| SN4700 OOB spine / Border | 4 | Core OOB. Igual cuidado que SN2201 |
| MX204 + CCR2004 | 4 | Borde BGP/ACL. Solo con ventana + NOC |
| UFM Appliance ×2 | 2 | Solo consulta: Subnet Manager + telemetría IB |
| Opengear CM8132 ×2 | 2 | Plan C serial cuando ni OOB responde. SSH → puerto console |
| S5232F / Z9664F / E3248P (HARD) | 6 | Leaf/spine/mgmt HARD. Ópticos, PoE budget, logs |

## 3. ENERGÍA Y FRÍO — coordinas, no los reparas solo

| Equipo | Cant | Tu interacción |
|---|---|---|
| Power Shelf 33kW (6×5.5kW a 50VDC) | 64 | Módulos hot-swap SÍ, pero siempre con facility. 2.112 kW DC total |
| CDU 250kW líquida | 8 | Sensores/válvulas NO son FRU simple. Líquido = MOP formal. 250kW ≈ 3 racks |
| TB / UPS / BTR / TR 2MW | — | Solo verificación visual + reporte. Maniobra = facility + autorización |

## 4. FIBRA Y RACKS

- **ODF ×84** (MPO 144 / LC 48): pasivo. Cero contacto innecesario, no mirar conectores (láser), tapas puestas, click-cleaner, respetar curvatura, etiquetar origen/destino. 10.049 cables ÷ 84 ≈ 120/ODF
- **Racks 48U ×74** (GR 24 / NR 36 / NW 8 / MMR 6): rieles, blanks en U vacíos, PDU/busbar laterales, frente frío / atrás caliente

---

## Qué NO es FRU (no lo cambias como FRU)

Firmware corrupto → reinstalar · Config errónea → rollback · Cable/transceiver → cambiar cable · Energía rack → facility · Bug SW → ticket vendor

## Spares mínimos en sitio

2× PSU por modelo crítico · 4× fan · 4× DIMM · 2× NVMe · 2× transceiver por velocidad. Si bajas → pedir reposición.

---
## Relacionado
- [[FRU-Diagnostico-Reemplazo]]
- [[Mapa-Maestro-DC-Fabricato]]
- [[Estudio-desde-Topologia-Fabricato]]
