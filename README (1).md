# Rural Road Connectivity

Activity Based Assessment for **Data Structures and Applications (BCSPCC313)**, Module 5.
Department of Information Science and Engineering, Bapuji Institute of Engineering and Technology, Davangere (2026-2027).

A road network of 8 villages (V0 to V7) stored as an undirected graph in C, using both an **adjacency matrix** and an **adjacency list**.

## Road network

```mermaid
graph LR
    V0 --- V1
    V0 --- V2
    V1 --- V3
    V2 --- V3
    V3 --- V4
    V5 --- V6
    V7
```

## Features
- Builds both graph representations from one list of roads
- Finds the degree of every village
- Flags isolated villages and major junctions
- Frees all dynamically allocated memory

## Build and run
```bash
make run
```
Without `make`:
```bash
gcc src/road_network.c -o road_network
./road_network
```

## Output
```
Road Link Matrix (1 = road exists, 0 = no road)
   V0 V1 V2 V3 V4 V5 V6 V7
V0   0  1  1  0  0  0  0  0
V1   1  0  0  1  0  0  0  0
V2   1  0  0  1  0  0  0  0
V3   0  1  1  0  1  0  0  0
V4   0  0  0  1  0  0  0  0
V5   0  0  0  0  0  0  1  0
V6   0  0  0  0  0  1  0  0
V7   0  0  0  0  0  0  0  0

Village Road Network
V0 connects to: V2 V1  | Roads = 2
V1 connects to: V3 V0  | Roads = 2
V2 connects to: V3 V0  | Roads = 2
V3 connects to: V4 V2 V1  | Roads = 3 (Major junction)
V4 connects to: V3  | Roads = 1
V5 connects to: V6  | Roads = 1
V6 connects to: V5  | Roads = 1
V7 connects to:  | Roads = 0 (Isolated - needs new road)

Total roads in district: 6
```

## Memory comparison (2,000 villages, 5,000 roads)

| Representation | 4-byte pointers | Typical 64-bit system |
|---|---|---|
| Adjacency matrix | 16,000,000 bytes | 16,000,000 bytes |
| Adjacency list | 88,000 bytes | 176,000 bytes |
| Matrix / list | about 182 times | about 91 times |

The 64-bit column assumes 8-byte pointers and 16-byte nodes, excluding `malloc` overhead.

**Recommendation:** use the adjacency list, because rural road networks are sparse. It needs O(V + E) space against O(V²) for the matrix.

## Repository structure
```
src/road_network.c   C source code
docs/DSreport.pdf    Project report
sample_output.txt    Program output
Makefile             Build commands
```

## Team
- Tarun B S
- Tejaswini B S
- Uzma Kounain
- Vijayalakshmi J
- Vinay Mallappa Doddannavar
- Yogitha B R

**Guide:** Prof. Sushma C, Assistant Professor, Dept. of IS&E
