# Graph Search Algorithms

![Python](https://img.shields.io/badge/python-3.8%2B-blue)

BFS e A\* implementados em Python e comparados no mesmo grafo ponderado: rota escolhida, custo e nós expandidos.

O cenário são rotas entre cidades de Mato Grosso, com distâncias e heurística fictícias.

## Resultado

De Várzea Grande (`VG`) a Nobres (`NOB`):

| Algoritmo | Rota | Custo | Nós expandidos |
| :--- | :--- | ---: | ---: |
| BFS | VG → CBA → ROS → NOB | 200 km | 5 |
| A\* | VG → JAN → ROS → NOB | **185 km** | **4** |

As duas rotas têm três trechos. Para a BFS, que ignora pesos, elas empatam, e a ordem dos vizinhos decide. O A\* prioriza `f(n) = g(n) + h(n)` e chega à de menor custo.

## Execução

```bash
git clone https://github.com/WelliksonWester/graph-search-algorithms.git
cd graph-search-algorithms
python busca.py
```

## Grafo

```mermaid
graph TD
    VG[VG · Várzea Grande] ---|10| CBA[CBA · Cuiabá]
    VG ---|60| JAN[JAN · Jangada]
    CBA ---|130| ROS[ROS · Rosário Oeste]
    CBA ---|215| ROND[ROND · Rondonópolis]
    JAN ---|65| ROS
    ROS ---|60| NOB[NOB · Nobres]
```

Heurística até `NOB`, admissível e consistente para esses pesos:

| VG | CBA | JAN | ROS | ROND | NOB |
| ---: | ---: | ---: | ---: | ---: | ---: |
| 125 | 120 | 100 | 50 | 265 | 0 |

## Decisões técnicas

- **Objetivo testado na retirada do heap, não na inserção.** O destino pode entrar na fila primeiro por um caminho mais caro; parar ali quebraria a otimalidade do A\*.
- **Sem reabertura de nós.** Com `h` consistente, a primeira expansão de um nó já ocorre com custo mínimo.
- **Duplicatas no heap em vez de *decrease-key*.** O `heapq` não oferece essa operação, então entradas obsoletas são descartadas na retirada.
- **Caminho completo na fronteira.** Dispensa o mapa de predecessores, mas copia a lista a cada inserção. Em grafos grandes, o mapa seria a escolha certa.

## Limitações

- Neste grafo, `h(n) = 0` (Dijkstra) também expande 4 nós. Medir o ganho da heurística exige um grafo maior.
- A heurística é uma tabela fixa para `NOB`; outro destino exige novos valores.
- Origem e destino precisam estar conectados.

---

[Wellikson Wester](https://www.linkedin.com/in/welliksonwester)
