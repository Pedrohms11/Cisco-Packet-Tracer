# Cenários de Redes — Cisco Packet Tracer

**Curso:** Cibersegurança  
**Escola:** Escola de Robótica e Programação de Nova Lima  
**Aluno:** Pedro Moura

---

## 📋 Visão Geral

Este documento descreve os nove cenários de rede desenvolvidos no Cisco Packet Tracer, com justificativas técnicas, configurações realizadas e resultados dos testes de comunicação. O objetivo é comparar diferentes topologias e serviços (DHCP, HTTP e DNS), evidenciando as escolhas adotadas e as diferenças entre as soluções propostas.

---

## Cenário 01 — Rede com Duas Máquinas

**Arquivo:** `01_Rede_Duas_Maquinas.pkt`

**Justificativa:**  
Neste cenário, a ligação é realizada diretamente por cabo de rede entre as placas dos dois PCs. A topologia serve para troca de informações entre os equipamentos. Foi configurado IP fixo em cada máquina e realizado o teste de ping entre elas.

**Testes executados:**
- Teste de ping entre os dois PCs (IP fixo).

**Resultado:** Comunicação estabelecida com sucesso.

**Imagens:**
- [ ] Imagem 1 — Teste de ping entre os dois PCs
<img width="886" height="984" alt="image" src="https://github.com/user-attachments/assets/165489fc-e5d5-422f-a082-6ba69dbaa78b" />


---

## Cenário 02 — Rede Wireless

**Arquivo:** `02_Rede_Wireless.pkt`

**Justificativa:**  
Neste cenário, as seis máquinas estão conectadas via Wi-Fi a um access point. Os equipamentos não utilizam cabos, o que permite maior mobilidade, sendo ideal para dispositivos portáteis como laptops e smartphones. Os IPs foram configurados de forma fixa. Essa topologia é a mais comum em ambientes residenciais e corporativos. A limitação da rede aparece quando o sinal precisa atravessar barreiras físicas: dependendo do material e da espessura, pode ocorrer perda de pacotes e alta latência.

**Testes executados:**
- Imagem 1 — PC com IP final 2 enviando pacotes para o PC com IP final 1.
- Imagem 2 — PC com IP final 2 enviando pacotes para os PCs de final 3 e 4.
- Imagem 3 — PC com IP final 2 enviando pacotes para os PCs de final 5 e 6.

**Resultado:** Comunicação estabelecida com sucesso entre os dispositivos.

**Imagens:**
- [ ] Imagem 1 — Ping do PC .2 para o PC .1
<img width="886" height="750" alt="image" src="https://github.com/user-attachments/assets/882a3507-efe8-47c5-9af6-81f890835701" />

- [ ] Imagem 2 — Ping do PC .2 para os PCs .3 e .4
  <img width="886" height="774" alt="image" src="https://github.com/user-attachments/assets/a76e6ba2-b417-42c6-9c83-3a755740d6f3" />

- [ ] Imagem 3 — Ping do PC .2 para os PCs .5 e .6
<img width="886" height="745" alt="image" src="https://github.com/user-attachments/assets/e2ba27ed-5616-4f13-87a8-9399e8f13915" />

---

## Cenário 03 — Rede com Switch

**Arquivo:** `03_Rede_Switch.pkt`

**Justificativa:**  
Neste cenário, os PCs estão ligados fisicamente a um switch e interconectados entre si, utilizando configuração de IP fixo. Este modelo é muito utilizado em redes corporativas. A velocidade de transmissão é limitada pela velocidade do dispositivo. O switch é uma escolha mais confiável devido à sua capacidade de entregar os pacotes aos dispositivos corretos e à confiabilidade da conexão.

**Testes executados:**
- Imagem 1 — PC de IP final 4 encaminhando pacotes para o PC de IP final 1.
- Imagem 2 — PC de IP final 4 encaminhando pacotes para os PCs de IP final 1, 2 e 3.
- Imagem 4 — PC de IP final 4 encaminhando pacotes para os PCs de IP final 5 e 6.

**Resultado:** Comunicação estabelecida com sucesso entre os dispositivos.

**Imagens:**
- [ ] Imagem 1 — Ping do PC .4 para o PC .1
    <img width="874" height="1086" alt="image" src="https://github.com/user-attachments/assets/6c01e9b4-d39c-4ed9-bbbc-5328ed0fdd3e" />

- [ ] Imagem 2 — Ping do PC .4 para os PCs .1, .2 e .3
    <img width="881" height="1116" alt="image" src="https://github.com/user-attachments/assets/e09a725f-e6e9-4773-b7cd-d3ffe74bd8ce" />

- [ ] Imagem 4 — Ping do PC .4 para os PCs .5 e .6
<img width="725" height="1049" alt="image" src="https://github.com/user-attachments/assets/51bb81ac-08e6-4d1b-b595-721a1ffc90d9" />


---

## Cenário 04 — Rede com HUB e Wireless

**Arquivo:** `04_Rede_HUB_Wireless.pkt`

**Justificativa:**  
Neste cenário, temos uma rede com 6 PCs: 4 ligados via Wi-Fi e 2 conectados fisicamente a um hub. A comunicação entre os dispositivos é possível porque o hub está fisicamente ligado ao roteador, permitindo que os PCs conectados via Wi-Fi se comuniquem com os PCs conectados fisicamente ao hub. Este cenário permite expandir a rede com o hub, porém o hub não faz distinção dos pacotes, encaminhando-os para todos os dispositivos a ele ligados.

**Testes executados:**
- Imagem 1 — PC de IP final 1 encaminhando pacotes para o PC de IP final 2.
- Imagem 2 — PC de IP final 1 encaminhando pacotes para os PCs de IP final 2, 3 e 4.
- Imagem 3 — PC de IP final 1 encaminhando pacotes para os PCs de IP final 5 e 6.

**Resultado:** Comunicação estabelecida com sucesso entre os dispositivos.

**Imagens:**
- [ ] Imagem 1 — Ping do PC .1 para o PC .2
    <img width="816" height="1113" alt="image" src="https://github.com/user-attachments/assets/98b9f35b-4142-468f-a640-ee76d29a754c" />

- [ ] Imagem 2 — Ping do PC .1 para os PCs .2, .3 e .4
<img width="747" height="1084" alt="image" src="https://github.com/user-attachments/assets/4fc542a4-bae2-4063-bfdb-9912fe38b1e6" />

- [ ] Imagem 3 — Ping do PC .1 para os PCs .5 e .6
<img width="780" height="1109" alt="image" src="https://github.com/user-attachments/assets/739c6cc9-df7b-4662-b01d-610cc9bc2271" />


---

## Cenário 05 — Expansão com HUB

**Arquivo:** `05_Expansao_HUB.pkt`

**Justificativa:**  
Neste cenário, uma rede com 4 PCs foi ampliada com a adição de mais um hub e mais 4 PCs, todos conectados via cabo com IP fixo. Neste modelo, os hubs encaminham os pacotes para todos os PCs, o que pode congestionar a rede e resultar em menor eficiência ou esgotamento do processamento dos hubs.

**Testes executados:**
- Imagem 1 — PC de IP final 1 encaminhando pacotes para o PC de IP final 2.
- Imagem 2 — PC de IP final 1 encaminhando pacotes para os PCs de IP final 3, 4, 5 e 6.
- Imagem 3 — PC de IP final 1 encaminhando pacotes para o PC de IP final 7.

**Resultado:** Comunicação estabelecida com sucesso entre os dispositivos, com as limitações inerentes ao uso de hubs.

**Imagens:**
- [ ] Imagem 1 — Ping do PC .1 para o PC .2
<img width="824" height="1088" alt="image" src="https://github.com/user-attachments/assets/6cadfdd2-cbf3-4b00-bc92-c5eaa7c6e230" />

- [ ] Imagem 2 — Ping do PC .1 para os PCs .3, .4, .5 e .6
<img width="808" height="1116" alt="image" src="https://github.com/user-attachments/assets/44bdda9d-17d3-4388-9191-698030893dd1" />

- [ ] Imagem 3 — Ping do PC .1 para o PC .8
<img width="778" height="1133" alt="image" src="https://github.com/user-attachments/assets/9c1e4e9f-aaf8-4307-a029-8c065fabb16c" />


---

## Cenário 06 — Expansão com Switch

**Arquivo:** `06_Expansao_Switch.pkt`

**Justificativa:**  
Neste cenário, a rede foi expandida utilizando um switch. As vantagens são a confiabilidade da conexão e o encaminhamento dos pacotes de forma endereçada para cada host, o que não é uma realidade nos hubs. Os equipamentos foram configurados com IP fixo.

**Testes executados:**
- Imagem 1 — PC de IP final 1 encaminhando pacotes para o PC de IP final 2.
- Imagem 2 — PC de IP final 1 encaminhando pacotes para os PCs de IP final 3 e 4.
- Imagem 3 — PC de IP final 1 encaminhando pacotes para os PCs de IP final 5, 6 e 7.
- Imagem 4 — PC de IP final 1 encaminhando pacotes para o PC de IP final 8.

**Resultado:** Comunicação estabelecida com sucesso entre os dispositivos, com entrega direcionada dos pacotes.

**Imagens:**
- [ ] Imagem 1 — Ping do PC .1 para o PC .2
<img width="824" height="1088" alt="image" src="https://github.com/user-attachments/assets/64768245-925a-4522-8cb6-3939f925511e" />

- [ ] Imagem 2 — Ping do PC .1 para os PCs .3 e .4
<img width="808" height="1116" alt="image" src="https://github.com/user-attachments/assets/4387e68c-db18-48ea-a9c3-3672cd359023" />

- [ ] Imagem 3 — Ping do PC .1 para os PCs .5, .6 e .7
<img width="880" height="1108" alt="image" src="https://github.com/user-attachments/assets/8eef0877-3be3-4321-a591-e68c7b18bdcd" />

- [ ] Imagem 4 — Ping do PC .1 para o PC .8
<img width="778" height="1133" alt="image" src="https://github.com/user-attachments/assets/c4ae6715-ad9a-435f-b427-0bc14277b585" />

---

## Cenário 07 — Servidor DHCP

**Arquivo:** `07_Servidor_DHCP.pkt`

**Justificativa:**  
Neste cenário, foi utilizado um roteador para servir endereços DHCP de forma limitada aos hosts. Foi necessário configurar o equipamento para atender somente os endereços no range selecionado, e os PCs foram configurados com IP dinâmico. Nesta topologia, após o esgotamento de endereços, o equipamento não permite novas conexões, e os endereços IP são atribuídos sem a necessidade de ação do usuário.

**Testes executados:**
- Imagem 1 — Comandos de configuração do roteador como servidor DHCP.
- Imagem 2 — PC configurado com IP dinâmico com endereço atribuído pelo roteador.
- Imagem 3 — PC configurado com IP dinâmico com endereço atribuído pelo roteador.
- Imagem 4 — PC configurado com IP dinâmico com endereço atribuído pelo roteador.

**Resultado:** Endereços atribuídos dinamicamente com sucesso aos PCs, respeitando o range configurado.

**Imagens:**
- [ ] Imagem 1 — Configuração do roteador como servidor DHCP
<img width="886" height="463" alt="image" src="https://github.com/user-attachments/assets/5b7f50f7-48a2-41ad-8850-dbb1ca686566" />

- [ ] Imagem 2 — PC com IP dinâmico (1)
<img width="886" height="594" alt="image" src="https://github.com/user-attachments/assets/d2206534-a34a-478e-9d8e-3ee9b2ae01ff" />

- [ ] Imagem 3 — PC com IP dinâmico (2)
<img width="886" height="585" alt="image" src="https://github.com/user-attachments/assets/e592ad72-1724-4e99-b1c8-f80acb7a2839" />

- [ ] Imagem 4 — PC com IP dinâmico (3)
<img width="886" height="602" alt="image" src="https://github.com/user-attachments/assets/7cf3e817-32ac-46d2-9723-b01879e35eca" />

---

## Cenário 08 — Servidor HTTP

**Arquivo:** `08_Servidor_HTTP.pkt`

**Justificativa:**  
Neste cenário, os equipamentos estão conectados a um switch, e na rede existe um servidor HTTP que fornece acesso a uma página de uso interno da rede. As vantagens incluem a utilização do processamento do servidor para fornecer serviços aos demais PCs da rede.

**Testes executados:**
- Imagem 1 — Página HTTP personalizada.
- Imagem 2 — Servidor encaminhando pacotes para os PCs 3 e 4.
- Imagem 3 — Servidor encaminhando pacotes para os PCs 5 e 6.

**Resultado:** Página web acessível aos PCs da rede, com comunicação estabelecida com sucesso.

**Imagens:**
- [ ] Imagem 1 — Página HTTP personalizada
- [ ] <img width="886" height="485" alt="image" src="https://github.com/user-attachments/assets/79bfced7-69eb-4760-acd1-8a33fb2a8675" />

- [ ] Imagem 2 — Servidor encaminhando pacotes para os PCs 3 e 4
<img width="886" height="778" alt="image" src="https://github.com/user-attachments/assets/8e3e0f48-94ec-4e4a-8bdb-7ecbfd670dd1" />

- [ ] Imagem 3 — Servidor encaminhando pacotes para os PCs 5 e 6
<img width="886" height="764" alt="image" src="https://github.com/user-attachments/assets/b1dcdee4-55db-40cd-a670-09f14ffd5086" />

---

## Cenário 09 — Servidor DNS

**Arquivo:** `09_Servidor_DNS.pkt`

**Justificativa:**  
Neste cenário, os PCs estão interligados a um servidor DNS por meio de um switch. O DNS serve para resolver os nomes de endereços digitados na URL, permitindo que o usuário não precise decorar o IP de cada serviço que deseja acessar, utilizando apenas os links.

**Testes executados:**
- Imagem 1 — Teste de envio de pacote do PC de IP final 3 para o PC de IP final 2.
- Imagem 2 — Teste de envio de pacote do PC de IP final 3 para os PCs de IP final 3, 4 e 5.
- Imagem 3 — Resolução dos endereços de texto para o IP conforme configurado no DNS.

**Resultado:** Resolução de nomes funcionando corretamente, com os nomes de domínio sendo convertidos nos IPs configurados.

**Imagens:**
- [ ] Imagem 1 — Ping do PC .3 para o PC .2
  <img width="886" height="707" alt="image" src="https://github.com/user-attachments/assets/fe28ba4c-ea82-4f96-8cf4-44303166deb4" />

- [ ] Imagem 2 — Ping do PC .3 para os PCs .3, .4 e .5
<img width="886" height="694" alt="image" src="https://github.com/user-attachments/assets/e9a9e5ad-80fd-4833-be5d-e73395f778c3" />

- [ ] Imagem 3 — Resolução de nomes DNS
<img width="886" height="689" alt="image" src="https://github.com/user-attachments/assets/2c5ebcda-a97b-4b91-93b6-850ac9a9b2d3" />

---

## 📊 Quadro Comparativo dos Cenários

| Cenário | Topologia | Configuração de IP | Serviço | Principal Vantagem | Principal Limitação |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 01 | Conexão direta entre 2 PCs | Fixo | — | Simplicidade | Não escalável |
| 02 | Access Point (Wi-Fi) | Fixo | — | Mobilidade | Interferência física |
| 03 | Switch | Fixo | — | Entrega confiável | Limitado pela velocidade do switch |
| 04 | Hub + Wireless | Fixo | — | Expansão com hub | Broadcast para todos |
| 05 | Expansão com Hub | Fixo | — | Baixo custo | Congestionamento |
| 06 | Expansão com Switch | Fixo | — | Encaminhamento direcionado | Custo maior que hub |
| 07 | Roteador + Switch | Dinâmico (DHCP) | DHCP | Automação | Esgotamento do range |
| 08 | Switch + Servidor | Fixo | HTTP | Centralização de serviços | Dependência do servidor |
| 09 | Switch + Servidor | Fixo | DNS | Resolução de nomes | Dependência do servidor |

---

## ✅ Conclusão

Os nove cenários permitiram comparar topologias e serviços essenciais em redes de computadores. Observou-se a evolução desde uma conexão direta entre dois PCs até redes com switches, hubs, access points e servidores dedicados (DHCP, HTTP e DNS). Cada solução apresenta vantagens e limitações específicas, e a escolha depende do contexto de aplicação, do custo e da necessidade de confiabilidade e escalabilidade.
