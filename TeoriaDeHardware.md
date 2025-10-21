📌 Componentes da Placa-Mãe
<img width="606" height="607" alt="image" src="https://github.com/user-attachments/assets/5862e18c-52a0-4cb9-8a2f-9cafab5949f7" />


<img width="2400" height="2400" alt="image" src="https://github.com/user-attachments/assets/abbcdc1f-9199-4a21-bbf5-3979186d5a9d" />

⚡ VRM (Voltage Regulator Module)
<img width="1200" height="1200" alt="image" src="https://github.com/user-attachments/assets/1ae58bd7-5beb-4e78-804f-285e26a0f3b8" />

✨ Material produzido durante as aulas práticas de Hardware e Arquitetura de Computadores.
<img width="396" height="398" alt="image" src="https://github.com/user-attachments/assets/861a29e9-b0fc-4d0e-9514-421585e7c195" />



## 📊 Comparativo Técnico – CPUs High-End 🎮  
### Ryzen 7 9800X3D vs Ryzen 9 9950X  

**Ryzen 7 9800X3D** (8c/16t, 96 MB L3 3D V-Cache)  
✅ Superior em jogos devido a:  
- Latência menor (1 CCD + V-Cache).  
- Cache massivo reduzindo acessos à RAM.  
- Jogos não escalam além de 8 núcleos de forma eficiente.  

**Ryzen 9 9950X** (16c/32t, 80 MB L3)  
✅ Melhor em produtividade pesada: Render, compilação, edição de vídeo, IA local.  

Clocks:  
- **9950X**: 4.3 / 5.7 GHz  
- **9800X3D**: 4.7 / 5.2 GHz (+V-Cache compensa menor boost)  

💰 Preço (BR):  
- **9950X** ≈ R$ 3.999  
- **9800X3D** ≈ R$ 3.099 → melhor custo/benefício em jogos.  

Resolução:  
- **1080p/1440p (GPU high-end)** → 9800X3D lidera.  
- **4K** → diferença mínima (GPU limitada).  

---

## ⚡ AMD Ryzen 9 9950X3D
- 16c/32t – até 5.7 GHz  
- AM5, sem cooler incluso  
- Uso: multitarefa extrema e workloads pesados  

---

## 📌 Intel Ultra 9 285
- Arquitetura híbrida: 8 P-cores + 16 E-cores = 24c/24t  
- Frequência: até 5.6 GHz  
- Cache: 36 MB L3  
- Consumo: 65W base / 182W turbo  
- RAM: até 192 GB DDR5 (6400 MHz, ECC)  
- GPU integrada: até 8K@60Hz, Quick Sync, 4 monitores  
- NPU: 13 TOPS (IA dedicada)  
- Expansões: PCIe 5.0/4.0, Thunderbolt 4, 24 linhas  
- Soquete: FCLGA1851, TjMax 105°C  
- Extras: Thread Director, vPro, AES, TDT  

---

## ✅ Resumo Final
- **Ryzen 9800X3D** → Melhor escolha para gamers (cache, latência, custo/benefício).  
- **Ryzen 9 9950X** → Superior em produtividade multi-thread extrema.  
- **Intel Ultra 9 285** → Mais completo em IA, eficiência, GPU integrada e segurança.  

---

## 🖥️ Componentes da Placa-Mãe
- Soquete do processador  
- Conector de energia  
- **VRM** (Módulo Regulador de Voltagem)  
- Conectores para ventoinhas/bombas  
- Conectores de LED (ARGB, RGB)  
- Debug LED  
- Memória RAM  
- Conectores para portas USB  
- Conector Tipo C – frontal do gabinete  
- Conectores SATA (SSD/HDD)  
- Conectores painel frontal  
- TPM (Módulo de Plataforma Confiável)  
- Conectores de áudio frontal  
- **Chipset da placa-mãe**  
- **Firmware (BIOS/UEFI)**  
- Slots PCIe (x16, x1, x4)  
- **VRM (Voltage Regulator Module)**  

---

## 🔥 VRM – Explicação
- Quando o **VRM** não dá conta de alimentar o processador → ele esquenta e o sistema desliga (**throttling**).  
- Se o VRM atingir **120–140 °C**, ativa-se uma trava de segurança.  
- **DrMOS** é mais eficiente e esquenta menos.  
- **MOSFETs** regulam energia no VRM.  

📌 **Resumo:** O VRM fornece energia correta para CPU/RAM. Se for fraco, superaquece e causa instabilidade.  

---

## 🖼️ Aulas

### Aula 25/09
- **NVIDIA** → DLSS  
- **AMD** → FSR Upscan  
- Sufixos:  
  - XT = Extreme  
  - XTX = Extreme Max  
  - FE = Founders Edition (do fabricante, trabalha mais frio)  
- **RTX 5090** → placa NVIDIA mais forte atualmente.  
- **Full HD** → RTX 5060  
- **Quad HD** → mais VRAM → RTX 5070 ou RTX 5060 Ti 16 GB  
- VRAM é essencial para **IA e mineração de criptomoedas**.  
- PC normal → apenas **1 placa de vídeo**.  
- **Stock** = modo de fábrica.  

---

### Aula 11/09 – Nomes dos Componentes
- **PWM** – conectores FAN  
- **RGB 12v (4 pinos)** e **ARGB 5v (3 pinos)**  
- **Speaker** → emite bipes de diagnóstico:  
  - Longos/espaciados → problema na RAM  
  - Rápidos/contínuos → problema na GPU  
- **POST** – auto teste de inicialização  
- **USB 3.0 (azuis)** → mais rápidas  
- **USB 2.0 (pretas)** → mais lentas  

📍 Ordem dos componentes numerados:  
1. CPU (4+4)  
2. VRM  
3. Socket do processador  
4. PWM FAN  
5. ARGB  
6. DEBUG  
7. ATX  
8. USB 3.x  
9. USB C  
10. CHA FAN  
11. SATA  
12. Painel frontal  
13. USB 2.0  
14. Áudio  
15. NVMe SSD  
16. Placa de vídeo  
17. PCIe 1x  
18. PCIe 4x  
19. Bateria  
20. Memória RAM  

---

### Aula 16/09 – Placas-Mãe
- **AMD**  
  - A = Entrada  
  - B = Intermediário  
  - X = Topo de linha  
- **Intel**  
  - H = Entrada  
  - Z = Topo de linha  

---

### Aula 19/09 – GPUs (Nomenclatura)
- **Final 50** = Básica  
- **Final 60** = Intermediária  
- **Final 70** = Intermediária/Topo  

---

## 🔎 Pesquisa
**Modelo:** Placa de Vídeo Palit NVIDIA GeForce RTX 5060 Infinity 3  
- 8 GB GDDR7  
- DLSS, Ray Tracing  
- Código: NE75060019P1-GB2063S  

---

## 📌 Aula dia 30/09/25
(Conteúdo registrado sobre placas de vídeo e arquitetura NVIDIA/AMD)  

# 🖥️ Aula dia 30/09/25 — Configurações de PC

---

## 💻 PC COMPLETO PARA FULLHD COMPETITIVO (até R$6.500,00)

- **Processador:** [Intel Core i5-12400, 2.5GHz (4.4GHz Max Turbo), Cache 18MB, LGA 1700](https://www.kabum.com.br/produto/283713/processador-intel-core-i5-12400-2-5ghz-4-4ghz-max-turbo-cache-18mb-lga-1700-bx8071512400?utm_id=22429436063&gad_source=1&gad_campaignid=22429436063&gbraid=0AAAAADx-HyGqmAsDpOYrGLRBdoUYc9VJh&gclid=EAIaIQobChMI15f5oKOBkAMVclRIAB0Utg61EAYYAiABEgKBq_D_BwE) — **R$ 899,90**  
- **Placa de Vídeo:** [Galax GTX 1660 Super 6GB GDDR6](https://www.amazon.com.br/NVIDIA-GEFORCE-192BITS-DUAL-FAN-GRAFFITI/dp/B0BHWZ7DXX/ref=asc_df_B0BHWZ7DXX?mcid=65a9aed39f8931a0915059ec800c4201&tag=googleshopp00-20&linkCode=df0&hvadid=709884378214&hvpos=&hvnetw=g&hvrand=4414983120134568046&hvpone=&hvptwo=&hvqmt=&hvdev=c&hvdvcmdl=&hvlocint=&hvlocphy=9196420&hvtargid=pla-2161011284352&psc=1&language=pt_BR&gad_source=1) — **R$ 1.333,32**  
- **Placa-Mãe:** [Gigabyte B660M DS3H, Intel LGA 1700, mATX, DDR4, M.2 NVMe](https://share.google/3GFWVLLsZut51x4qx) — **R$ 999,00**  
- **Memória RAM:** [DDR4 16GB (3200 MHz)](https://a.co/d/cqMZJmG) — **R$ ~509,90**  
- **SSD:** [500 GB NVMe](https://a.co/d/aJhZQoX) — **R$ ~322,80**  
- **Fonte:** [550W 80 Plus](https://a.co/d/5FF74bM) — **R$ ~299,99**  
- **Gabinete:** [Mid-tower básico com fans](https://www.onecs.com.br/gabinete-gamer-fortrek-cruiser-mid-tower-rgb?utm_source=Site&utm_medium=GoogleMerchant&utm_campaign=GoogleMerchant&sku=SQSDRJU8V-branco&gad_source=1&gad_campaignid=23032750946&gbraid=0AAAABA9-vxUE5Vj2_e0wlYoyNwuVcpLXP&gclid=EAIaIQobChMI8Pf9oaSBkAMVQiVECB0BMgyeEAQYAiABEgJ-QvD_BwE) — **R$ ~189,99**  

---

## 🎮 PC COMPLETO PARA 1440p — Jogos Modo História (até R$10.000,00)

- **Processador:** [AMD Ryzen 5 7600, 5.1GHz Max Turbo, Cache 38MB, AM5, 6C/12T, Vídeo Integrado](https://a.co/d/b6sjcRF) — **R$ 1.249,00**  
- **Placa de Vídeo:** [RX 7600 XFX AMD Radeon 8GB GDDR6](https://www.kabum.com.br/produto/463543/placa-de-video-rx-7600-series-graphics-cards-xfx-amd-radeon-8gb-gddr6-rx-76pqickby?utm_id=22429436057&gad_source=1&gad_campaignid=22429436057&gbraid=0AAAAADx-HyGxHmB3LPXaEs1rtQuxWIgKe&gclid=EAIaIQobChMIybXp8aKBkAMVcWVIAB1ECTCiEAQYAyABEgI2lPD_BwE) — **R$ 1.799,99**  
- **Placa-Mãe:** [Gigabyte B650M Gaming WiFi, DDR5, Socket AM5](https://www.pichau.com.br/placa-mae-gigabyte-b650m-gaming-wifi-ddr5-socket-amd-am5-m-atx-chipset-amd-b650-b650m-gaming-wifi?gad_source=1&gad_campaignid=22184670223&gbraid=0AAAAADvAK91TYd_XhYq_V_Wu_vNA_-VWc&gclid=EAIaIQobChMI44fO36KBkAMVHyRECB358gQhEAQYAiABEgJAB_D_BwE) — **R$ 1.029,99**  
- **Memória RAM:** [Kingston Fury Beast DDR5 16GB 5200MHz](https://www.terabyteshop.com.br/produto/19726/memoria-ddr5-kingston-fury-beast-16gb-5200mhz-black-kf552c40bb-16) — **R$ 373,99**  
- **SSD:** [Kingston NV3 1TB NVMe Gen4](https://a.co/d/0vCWQZn) — **R$ 389,99**  
- **Fonte:** [650W 80 Plus Bronze](https://a.co/d/dwIZCAw) — **R$ ~319,99 – 400,00**  
- **Gabinete:** [Mancer CV100 Purple Edition](https://a.co/d/eMFNtSR) — **R$ 266,90**  

---

## 🎬 PC COMPLETO PARA TRABALHO PESADO & EDIÇÃO DE VÍDEO (até R$8.000,00)

- **Processador:** [AMD Ryzen 9 7900 (12 núcleos / 24 threads, ideal para multitarefa e renderização)](https://a.co/d/ci5q2Tc) — **R$ 2.499,00**  

---

📌 *Configurações separadas por objetivo (Competitivo, Jogos História 1440p, Edição de Vídeo).* 

 AULA 07/10
# Pesquisa sobre SSD SATA – Desempenho, Marcas, Valores e Uso

Os SSDs SATA são opções acessíveis e eficientes para upgrades em computadores e notebooks.  
A seguir, alguns modelos com desempenho, capacidades e preços médios no Brasil.

---

## 1. Crucial BX500 – 500 GB
- **Capacidade:** 500 GB  
- **Velocidade de Leitura:** 500 MB/s  
- **Velocidade de Gravação:** 500 MB/s  
- **Dimensões:** 100,45 x 69,85 x 7 mm  
- **Valor médio:** R$ 200 – R$ 250  
- **Links:** [Mercado Livre](https://www.mercadolivre.com.br) | [Amazon](https://www.amazon.com.br)  

---

## 2. Adata SU650 – 480 GB
- **Capacidade:** 480 GB  
- **Velocidade de Leitura:** 520 MB/s  
- **Velocidade de Gravação:** 450 MB/s  
- **Dimensões:** 100,45 x 69,85 x 7 mm  
- **Valor médio:** R$ 180 – R$ 220  
- **Links:** [Mercado Livre](https://www.mercadolivre.com.br) | [Amazon](https://www.amazon.com.br)  

---

## 3. SanDisk SSD Plus – 1 TB
- **Capacidade:** 1 TB  
- **Velocidade de Leitura:** 545 MB/s  
- **Velocidade de Gravação:** 350 MB/s  
- **Dimensões:** 100,58 x 69,85 x 7 mm  
- **Valor médio:** R$ 350 – R$ 450  
- **Links:** [Mercado Livre](https://www.mercadolivre.com.br) | [Amazon](https://www.amazon.com.br)  

---

## 4. Kingston A400 – 240 GB
- **Capacidade:** 240 GB  
- **Velocidade de Leitura:** 500 MB/s  
- **Velocidade de Gravação:** 350 MB/s  
- **Dimensões:** 100 x 69,9 x 7 mm  
- **Valor médio:** R$ 120 – R$ 160  
- **Links:** [Mercado Livre](https://www.mercadolivre.com.br) | [Amazon](https://www.amazon.com.br)  

---

## 5. WD Green – 1 TB
- **Capacidade:** 1 TB  
- **Velocidade de Leitura:** 545 MB/s  
- **Velocidade de Gravação:** 430 MB/s  
- **Dimensões:** 100,58 x 69,85 x 7 mm  
- **Valor médio:** R$ 400 – R$ 500  
- **Links:** [Mercado Livre](https://www.mercadolivre.com.br) | [Amazon](https://www.amazon.com.br)  

---

## 6. AllTek In – 256 GB
- **Capacidade:** 256 GB  
- **Velocidade de Leitura:** 550 MB/s  
- **Velocidade de Gravação:** 500 MB/s  
- **Dimensões:** 117 x 87 x 7 mm  
- **Valor médio:** R$ 110 – R$ 150  
- **Links:** [Mercado Livre](https://www.mercadolivre.com.br) | [Amazon](https://www.amazon.com.br)  

---

## 7. Patriot Burst Elite – 120 GB
- **Capacidade:** 120 GB  
- **Velocidade de Leitura:** 450 MB/s  
- **Velocidade de Gravação:** 320 MB/s  
- **Dimensões:** 100 x 69 x 7 mm  
- **Valor médio:** R$ 90 – R$ 120  
- **Links:** [Mercado Livre](https://www.mercadolivre.com.br) | [Amazon](https://www.amazon.com.br)  

---

## 8. PNY CS900 – 250 GB
- **Capacidade:** 250 GB  
- **Velocidade de Leitura:** 535 MB/s  
- **Velocidade de Gravação:** 500 MB/s  
- **Dimensões:** 99,06 x 69,85 x 7 mm  
- **Valor médio:** R$ 140 – R$ 180  
- **Links:** [Mercado Livre](https://www.mercadolivre.com.br) | [Amazon](https://www.amazon.com.br)  

---

## 9. MSI Spatium S270 – 480 GB
- **Capacidade:** 480 GB  
- **Velocidade de Leitura:** 500 MB/s  
- **Velocidade de Gravação:** 450 MB/s  
- **Dimensões:** 100,2 x 69,85 x 7 mm  
- **Valor médio:** R$ 200 – R$ 250  
- **Links:** [Mercado Livre](https://www.mercadolivre.com.br) | [Amazon](https://www.amazon.com.br)  

---

## 10. Samsung 870 EVO – 1 TB
- **Capacidade:** 1 TB  
- **Velocidade de Leitura:** 560 MB/s  
- **Velocidade de Gravação:** 530 MB/s  
- **Dimensões:** 100,07 x 69,85 x 7 mm  
- **Valor médio:** R$ 450 – R$ 600  
- **Links:** [Mercado Livre](https://www.mercadolivre.com.br) | [Amazon](https://www.amazon.com.br)  

---

# Conclusão
- **Melhor custo-benefício:** Kingston A400 e Adata SU650.  
- **Mais desempenho:** Samsung 870 EVO.  
- **Mais espaço barato:** WD Green 1 TB e SanDisk SSD Plus 1 TB. 

# Guia de SSDs SATA – Uso e Compatibilidade

| #  | SSD                              | Uso / Como Instalar                                                                                                                    | Compatibilidade                                                                                  |
| -- | -------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------ |
| 1  | **Crucial BX500 – 500 GB**       | Instalar como SSD principal ou secundário; conectar cabo SATA + energia. Ideal para Windows 10/11, Linux, jogos e programas.           | Desktop com SATA III/II, notebooks 2,5" SATA; compatível com placas-mãe recentes e antigas.      |
| 2  | **Adata SU650 – 480 GB**         | Ótimo para upgrade de notebooks e PCs antigos; instalar o sistema ou usar como armazenamento rápido.                                   | Desktop/Notebook com conector SATA; funciona em PCs antigos com SATA II também.                  |
| 3  | **SanDisk SSD Plus – 1 TB**      | Ideal para grandes jogos, backups rápidos, armazenamento de arquivos grandes; instalar via SATA, inicializar e formatar se secundário. | Desktops 2,5" ou adaptador 3,5", notebooks com baia de 2,5" SATA.                                |
| 4  | **Kingston A400 – 240 GB**       | Melhor para SO + programas essenciais; instalação rápida em notebook ou desktop; menos espaço para arquivos grandes.                   | PCs de entrada, notebooks mais antigos, placas-mãe SATA II/III.                                  |
| 5  | **WD Green – 1 TB**              | SSD de armazenamento; instalar como secundário ou principal para usuários que precisam de espaço grande sem gastar muito.              | Desktop/notebook SATA III/II; boa opção para upgrades em notebooks antigos.                      |
| 6  | **AllTek In – 256 GB**           | SSD intermediário para PC de trabalho ou games leves; instalar como principal ou secundário.                                           | Desktop/notebook com porta SATA; compatível com Windows, Linux e MacOS (via formatação).         |
| 7  | **Patriot Burst Elite – 120 GB** | Ideal para instalar o sistema operacional apenas; muito pouco espaço para arquivos ou jogos.                                           | PCs de entrada, notebooks pequenos ou antigos; laptops ultrafinos que aceitam 2,5" SATA.         |
| 8  | **PNY CS900 – 250 GB**           | SSD rápido para sistema + alguns programas; pode ser secundário para acelerar acesso a dados.                                          | Desktop/notebook 2,5" SATA; funciona em PCs antigos com SATA II.                                 |
| 9  | **MSI Spatium S270 – 480 GB**    | Bom para PC gamer ou workstation leve; instalar como drive principal para sistema e jogos.                                             | Desktop/notebook 2,5" SATA III; compatível com PCs gamer recentes ou antigos com SATA.           |
| 10 | **Samsung 870 EVO – 1 TB**       | Melhor desempenho SATA; ideal para SO, programas, jogos pesados e armazenamento rápido; instalar via SATA, formatar se necessário.     | Desktop/notebook 2,5" SATA III/II; recomendado para notebooks modernos e PCs de alto desempenho. |


# Aula 08/10

## MTBF  
**MTBF** significa *Mean Time Between Failures* (Tempo Médio Entre Falhas).  
É uma métrica de confiabilidade que indica o tempo médio que um sistema ou componente opera antes de apresentar falha e precisar de reparo.  

- Um **MTBF mais alto** significa que o equipamento é mais confiável.  
- Serve para **planejamento de manutenção** e **melhoria da eficiência operacional**.  

📌 **Exemplo prático:**  
Um SSD com **MTBF de 1,5 milhão de horas** indica que, estatisticamente, ele funcionará em média **171 anos** de uso contínuo antes de uma falha ocorrer.  
*(Na prática, significa que a chance de falha é extremamente baixa durante sua vida útil real.)*  

---

## TBW  
**TBW** significa *Terabytes Written* (Terabytes Gravados).  
É uma métrica que indica a quantidade total de dados que podem ser gravados em um **SSD (unidade de estado sólido)** ao longo da sua vida útil, antes de começar a degradar e potencialmente falhar.  

- Mede a **durabilidade de um SSD**.  
- Quanto maior o TBW, **mais gravações** o SSD suporta sem comprometer sua confiabilidade.  

📌 **Exemplo prático:**  
Um SSD de **500 GB** pode ter um **TBW de 300 TB**.  
Isso significa que você poderia gravar **300.000 GB** de dados nele antes de começar a apresentar riscos de falha.  
➡️ Se você gravar **50 GB por dia**, esse SSD duraria em torno de **16 anos** até atingir o limite de TBW.  

---

## 📊 Tabela Comparativa (MTBF e TBW de SSDs)

| Capacidade do SSD | MTBF (Tempo Médio Entre Falhas) | TBW (Terabytes Gravados) | Vida útil estimada* |
|-------------------|--------------------------------|---------------------------|----------------------|
| **250 GB**        | 1,5 milhão de horas            | ~150 TBW                  | ~8 anos (50 GB/dia)  |
| **500 GB**        | 1,5 milhão de horas            | ~300 TBW                  | ~16 anos (50 GB/dia) |
| **1 TB**          | 1,5 milhão de horas            | ~600 TBW                  | ~32 anos (50 GB/dia) |

\*Estimativa considerando gravações médias de **50 GB por dia**.

~não desfragmente o SSD, acaba com a vida ultil

nao se economiza em fonte

PC-PARA CLIENTE QUAD HD

Processador AMD Ryzen 7 9800X3D, 4.7GHz (5.2GHz Turbo), 8-Cores 16-Threads, AM5,
Sem Cooler, 100-100001084WOF
R$ 3.099,90

Placa de Vídeo MSI NVIDIA GeForce RTX 5060 Ti Shadow 2X OC Plus, 16GB, GDDR7,
DLSS, Ray Tracing, 912-V535-029
R$ 3.199,90

Placa Mãe MSI B650M Gaming Plus WIFI, Chipset B650, AMD AM5, MATX, DDR5
R$ 1.299,90

Memória DDR5 Kingston Fury Beast EXPO, 32GB, 5600Mhz, Black, KF556C36BBE-32
R$ 769,90

Fonte Redragon RGPS, 750W, RGB, 80 Plus Gold, PFC Ativo, Full Modular, GC-PS006-1
R$ 699,99

Gabinete Gamer NZXT H9 Elite, Mid Tower, Vidro Temperado, Black, ATX, Sem Fonte, Com
4 Fans, CM-H91EB-01
R$ 1.849,90

SSD Kingston NV3, 1 TB, M.2 2280, PCIe 4.0 x4, NVMe, Leitura: 6000 MB/s, Gravação: 4000 MB/s, Azul - SNV3S/1000G
R$ 469,99

Cooler para Processador DeepCool AS500, ARGB, 140mm, Intel- AMD,
R-AS500-BKNLMN-G
R$ 459,99

TOTAL:11.383,79 

-INDICAÇÃO DE MONITOR:
Monitor Gamer Curvo Samsung Odyssey G5 32", QHD, 165Hz, 1ms, FreeSync, HDR10 - LS32CG552ELMZD
R$ 1.299,99