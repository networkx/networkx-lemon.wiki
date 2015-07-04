Once we are done with typing
```py
In [1]: from networkx.addons import lemon
```
Every single functionality of `networkx-lemon` will be present inside the lemon namespace.

So, just like
```py
In [2]: import networkx as nx
In [3]: G = nx.Graph(...)
In [4]: nx.shortest_path(G, n1, n2)
```
With `lemon`, it will be similar to
```py
In [5]: from networkx.addons import lemon
In [6]: H = lemon.Graph(...)
In [7]: lemon.shortest_path(H, n1, n2)