# Redes de Computadores — Trabalho Final

> Network prototype designed and configured in Cisco Packet Tracer, covering switches, cloud, and routers across a multi-ISP topology.

---

## Authors

| Field       | Value                                          |
|-------------|------------------------------------------------|
| Name        | José Marques                                   |
| Student ID  | 43395                                          |
| Name        | João Santos                                    |
| Student ID  | 43562                                          |
| Institution | Universidade da Beira Interior — Departamento de Informática |
| Professors  | Prof. Doutor Nuno Garcia, Prof. Doutor Rui Cardoso |
| Date        | 30 de Maio de 2021                             |

---

## Overview

This project was developed for the **Computer Networks** course in the 2nd year of the Bachelor's degree in Computer Engineering (*Licenciatura em Engenharia Informática*) at Universidade da Beira Interior.

The main objective was to build a functional prototype of a network proposed by the teaching team and configure all its components so that it operates correctly. The simulation was built using **Cisco Packet Tracer**.

The work involved designing a multi-site topology spanning two locations (Lisbon and Porto) with two competing ISPs, enterprise networks, and several servers (CNN, DNS, MAIL).

---

## Network Architecture

The topology includes the following components:

### Switches
- **Switch0** — configured for the local LAN segment
- **Switch1** — configured for the second LAN segment

### Cloud
- **Cloud** — simulates the WAN/internet connection between the sites

### Routers

| Router         | Role                                      |
|----------------|-------------------------------------------|
| emp_X_lx       | Enterprise X — Lisbon edge router         |
| EMP_X_PORTO    | Enterprise X — Porto edge router          |
| EMP_Y          | Enterprise Y router                       |
| gigapixlx      | GigaPixel ISP — Lisbon                    |
| GIGAPX_PORTO   | GigaPixel ISP — Porto                     |
| ISP_A_LX       | ISP A — Lisbon                            |
| ISP_A_PORTO    | ISP A — Porto                             |
| ISP_B_LX       | ISP B — Lisbon                            |
| ISP_B_PORTO    | ISP B — Porto                             |
| CNN            | CNN server router                         |
| DNS            | DNS server router                         |
| MAIL           | Mail server router                        |

---

## Project Structure

```
Jose_43395_Joao_43562/
├── 43395_43562.pkt     # Cisco Packet Tracer simulation file
└── Redes.pdf           # Project report with full configuration screenshots
```

---

## Setup

### Prerequisites

- [Cisco Packet Tracer](https://www.netacad.com/courses/packet-tracer) (version 7.x or later)

### Opening the Simulation

1. Install Cisco Packet Tracer.
2. Open the file `43395_43562.pkt` in Packet Tracer.
3. The full network topology will load with all devices pre-configured.

---

## Conclusion

The development of this project enabled the acquisition of new knowledge and techniques in the field of computer networks, specifically in the configuration of routers, switches, and clouds, as well as in the interconnection of these components. It also opened up the wide variety of possible configuration approaches.

The project was completed successfully. The research carried out served as an asset and led to a deeper understanding of the theoretical content covered in the course, through its practical application at every stage of the development and implementation process.

---

## License

No license specified — academic project.
