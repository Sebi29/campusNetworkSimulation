# Hierarchical Campus Network Simulation

## Descriere
Acest proiect prezintă designul și implementarea unei arhitecturi de rețea ierarhice pe mai multe niveluri (multi-tier), modelată special pentru mediul unui campus universitar de mari dimensiuni. 

Scopul principal al simulării este de a asigura o segmentare eficientă a traficului, o gestionare scalabilă a adreselor IP și securizarea comunicațiilor între diferitele departamente ale facultății.

## Topologia Rețelei
![Topologia Retelei Campus](topology.png)

## Tehnologii și Concepte Utilizate
* **Simulator:** Cisco Packet Tracer
* **Concepte de Rețea:** 
  * Design Ierarhic (Core, Distribution, Access)
  * Segmentare logică prin VLAN-uri (Virtual Local Area Networks)
  * Configurare porturi Trunk (802.1Q) pentru interconectarea switch-urilor
  * Servicii de rețea integrate: DHCP, DNS, Web Server
  * Alocare și rutare IP pentru subrețele distincte

## Structura Repository-ului
* `facultate_network.pkt` - Fișierul sursă al simulării. Acesta poate fi deschis folosind Cisco Packet Tracer pentru a vizualiza topologia, a testa conectivitatea (ping/traceroute) și a inspecta configurațiile de pe routere și switch-uri.
* `topology.png` - Captură de ecran cu arhitectura fizică/logică a rețelei.