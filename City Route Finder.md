# City Route Finder

Graph, Dijkstra, BFS and DFS on Karnataka roads

## Run an algorithm

From To

Shortest route: Bengaluru → Hassan → Mangaluru. Total 355 km.

| Bengaluru | Mysuru | Tumakuru | Hassan | Mangaluru | Shivamogga | Davanagere | Hubballi | Belagavi | Ballari |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 0 | 145 | 70 | 185 | 355 | 340 | 285 | 425 | 525 | 310 |

## Add a city

## Add or update a road

## Roads

| Bengaluru | Mysuru | 145 km |
| --- | --- | --- |
| Bengaluru | Tumakuru | 70 km |
| Bengaluru | Hassan | 185 km |
| Bengaluru | Ballari | 310 km |
| Mysuru | Hassan | 120 km |
| Tumakuru | Hassan | 130 km |
| Tumakuru | Davanagere | 215 km |
| Hassan | Mangaluru | 170 km |
| Hassan | Shivamogga | 190 km |
| Mangaluru | Shivamogga | 250 km |
| Shivamogga | Davanagere | 55 km |
| Davanagere | Hubballi | 140 km |
| Davanagere | Ballari | 150 km |
| Hubballi | Belagavi | 100 km |
| Hubballi | Ballari | 190 km |

## Adjacency matrix

|  | Bengaluru | Mysuru | Tumakuru | Hassan | Mangaluru | Shivamogga | Davanagere | Hubballi | Belagavi | Ballari |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Bengaluru | 0 | 145 | 70 | 185 | - | - | - | - | - | 310 |
| Mysuru | 145 | 0 | - | 120 | - | - | - | - | - | - |
| Tumakuru | 70 | - | 0 | 130 | - | - | 215 | - | - | - |
| Hassan | 185 | 120 | 130 | 0 | 170 | 190 | - | - | - | - |
| Mangaluru | - | - | - | 170 | 0 | 250 | - | - | - | - |
| Shivamogga | - | - | - | 190 | 250 | 0 | 55 | - | - | - |
| Davanagere | - | - | 215 | - | - | 55 | 0 | 140 | - | 150 |
| Hubballi | - | - | - | - | - | - | 140 | 0 | 100 | 190 |
| Belagavi | - | - | - | - | - | - | - | 100 | 0 | - |
| Ballari | 310 | - | - | - | - | - | 150 | 190 | - | 0 |