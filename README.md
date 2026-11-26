# Network Capacity Map

**Mapa de banda por PoP e rack de um provedor de fibra regional**, com a pergunta que importa no planejamento de capacidade: *o que satura primeiro, e quando?*

**[▶ Abrir a demo interativa](https://febuffon.github.io/network-capacity-map/)**

![Mapa de banda animado: pico de 7 dias, simulação de 1 membro de LAG caindo e projeção de 1 ano](assets/mapa-banda.gif)

## O que o mapa mostra

- **PoPs e racks:** cada PoP com os seus racks, e os equipamentos desenhados pelo painel frontal (portas PON, uplinks, LEDs).
- **Banda correndo nos enlaces:** a espessura e a velocidade das partículas mostram o uso; a cor mostra quanto da capacidade foi consumida (verde < 40%, amarelo 40–70%, vermelho 70–90%, tracejado ≥ 90%).
- **LAGs desenhados membro a membro:** cada porta física é uma linha, para ver o que sobra quando um membro cai.
- **Cinco cenários num clique:**
  - **Pico 7 dias:** o maior valor por hora da última semana.
  - **Agora:** o último valor coletado.
  - **1 membro cai:** cada LAG perde um membro e o outro leva todo o tráfego.
  - **Em 1 ano:** o pico de hoje projetado pelo crescimento da base nos últimos 120 dias.
  - **1 ano + 1 membro cai:** o pior caso.

## O que apareceu

- **O núcleo é o gargalo, não o acesso.** Nenhum enlace passou de 80%, mas o caminho que carrega toda a internet (borda → core → BNG → agregação) chega a ~72% no pico. Com um membro do LAG a menos, vai a ~97%.
- **"Folgado" não é "redundante".** Um LAG 2×10G a 46% parece tranquilo. Com um membro fora, o que sobra fica a 92%.
- **A documentação mentia a favor.** Cruzando o que um lado do enlace envia com o que o outro recebe (correlação por hora, 72 h), apareceram um enlace desenhado que não existia e um LAG contado pela metade. A rede estava mais apertada do que o diagrama dizia.

## Dados

Os dados são reais e **anonimizados** antes de entrar na página:
- nomes de PoPs e equipamentos foram trocados por POP 1…7, OLT 1…25, SW 1…3, BORDA, CORE e BNG;
- fabricantes e modelos foram substituídos por nomes fictícios;
- a banda aparece só em percentual da capacidade;
- não há contagem de clientes, endereços, portas reais nem nomes de parceiros.

A página é um único HTML, sem framework e sem dependências, com SVG desenhado em JavaScript puro. A única conexão externa é para as fontes do Google.

---

Luiz Fernando Buffon · [github.com/febuffon](https://github.com/febuffon) · engenharia de rede e observabilidade
