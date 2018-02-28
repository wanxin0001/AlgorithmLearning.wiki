## Question 1 
Question 1: Given a list of airline tickets represented by pairs of departure and arrival airports [from, to], reconstruct the itinerary in order. All of the tickets belong to a man who departs from JFK. Thus, the itinerary must begin with JFK.

https://leetcode.com/problems/reconstruct-itinerary/description/

### Solution 1 (Brute force. It is not DFS)
```java
class Solution {
    public List<String> findItinerary(String[][] tickets) {
        List<String> result = new ArrayList<String>();
        
        if (tickets == null || tickets.length == 0) {
            return result;
        }
        
        Map<String, List<String>> graph = buildGraph(tickets);
        
        List<String> path = new ArrayList<String>();
        
        path.add("JFK");
        searchPath(graph, path, tickets.length + 1);
        
        return path;
    }
    
    private Map<String, List<String>> buildGraph(String[][] tickets) {
        Map<String, List<String>> map = new HashMap<String, List<String>>();
        
        for (String[] t : tickets) {
            if (map.containsKey(t[0])) {
                map.get(t[0]).add(t[1]);
            } else{
                List<String> tmp = new ArrayList<String>();
                tmp.add(t[1]);
                map.put(t[0], tmp);
            }
        }
        
        for (List<String> val : map.values()) {
            Collections.sort(val);
        }
        
        return map;
    }
    
    private boolean searchPath(Map<String, List<String>> graph, List<String> path, int len) {
        if (path.size() == len) {
            return true;
        }
        
        String last = path.get(path.size() - 1);
        List<String> neis = graph.get(last);
        if (neis == null || neis.size() == 0) {
            return false;
        }
        
        for (int i = 0; i < neis.size(); i++) {
            String nei = neis.get(i);
            neis.remove(i);
            path.add(nei);
            if (searchPath(graph, path, len)) {
                return true;
            }
            path.remove(path.size() - 1);
            neis.add(i, nei);
        }
        
        return false;
    }
}
```

Solution 2: Hierholzer算法
```java
path = []

DFS(u):
	While (u存在未被访问的边e(u,v))
		mark边e(u,v)为访问
		DFS(v)
	End
	path.pushLeft(u)

```

```java
class Solution {
    public List<String> findItinerary(String[][] tickets) {
        List<String> result = new ArrayList<String>();
        
        if (tickets == null || tickets.length == 0) {
            return result;
        }
        
        Map<String, List<String>> graph = buildGraph(tickets);
        
        dfs("JFK", graph, result);
        Collections.reverse(result);
        return result;
    }
    
    private void dfs(String node, Map<String, List<String>> graph, List<String> result) {
        List<String> neis = graph.get(node);
        
        if (neis != null) {
            while (neis.size() >= 1) {
                String next = neis.get(0);
                neis.remove(0);
                
                dfs(next, graph, result);
            }
        }
        
        result.add(node);
    }
}
```

## Question 2:
A list of 火柴:

[["blue”, “red”]

[“red”, “violet”]

[“cyan”, “blue”]

[“blue”, “magenta”]

[“magenta”, “cyan”]]

颜色相同的可以排在一起：  ["blue”, “red”],  [red violet]

火柴能不能连成圈? ---> 判定是否存在欧拉回路, 证明; 
对于有向图，两个条件
- Strong connected to every node
a) From any node, it can go to all other nodes.
b) From all other nodes, it can go to this node. You can reverse the graph and do a) 
- 入度 ＝＝ 出度

返回一个火柴组成的圈? --->找欧拉回路

-> Hierholzer算法

```java
import java.util.List;
import java.util.*;


public class EulerianCycleTest extends AlgorithmTestBase {

	@Override
	public void runTest() {
		String[][] notCycleSample = {{"blue", "red"}, {"red", "violet"}, 
				{"cyan", "blue"}, {"blue", "magenta"}, {"magenta", "cyan"}};
		
		String[][] cycleSample = {{"blue", "red"}, {"red", "violet"}, 
				{"cyan", "blue"}, {"violet", "magenta"}, {"magenta", "cyan"}};
		
		System.out.println("notCycleSample is cycle ? " + isEulerianCycle(notCycleSample));
		System.out.println("cycleSample is cycle ? " + isEulerianCycle(cycleSample));
		System.out.println("Cycle path: " + getEulerianPath(cycleSample).toString());
	}
	
	
	public boolean isEulerianCycle(String[][] matches) {
		if (matches == null || matches.length <= 1) {
			return false;
		}
		
		Map<String, Integer> map = new HashMap<String, Integer>();
		
		for (String[] item : matches) {
			update(map, item[0], 1);
			update(map, item[1], -1);
		}
		
		for (int val : map.values()) {
			if (val != 0) {
				return false;
			}
		}

		// check if the graph is strong connected
		Map<String, List<String>> graph = buildGraph(matches, true);
		Map<String, List<String>> reverseGrap = buildGraph(matches, false);
		
		boolean isConnected = isConnectedByBFS(graph, matches[0][0]);
		boolean isReversedConnected = isCoonnectedByDFS(reverseGrap, matches[0][0]);
		
		return isConnected && isReversedConnected;
	}
	
	private boolean isCoonnectedByDFS(Map<String, List<String>> graph, String start) {
		int size = graph.size();
		Set<String> visited = new HashSet<String>();
		
		visited.add(start);
		dfs(visited, graph, start);
		return size == visited.size();
	}
	
	private void dfs(Set<String> visited, Map<String, List<String>> graph, String cur) {
		
		List<String> neis = graph.get(cur);
		if (neis == null) {
			return;
		}
		
		for (String nei : neis) {
			if (visited.contains(nei)) {
				continue;
			} else {
				visited.add(nei);
				dfs(visited, graph, nei);
			}
		}
	}
	
	private boolean isConnectedByBFS(Map<String, List<String>> graph, String start) {
		int count = graph.size();
		Queue<String> queue = new LinkedList<String>();
		queue.offer(start);
		Set<String> visited = new HashSet<String>();
		visited.add(start);
		
		while (queue.size() != 0) {
			String cur = queue.poll();
			List<String> neis = graph.get(cur);
			
			if (neis != null) {
				for (String nei : neis) {
					if (!visited.contains(nei)) {
						visited.add(nei);
						queue.offer(nei);
					}
				}
			}
		}
		
		return visited.size() == count;
	}
	
	private Map<String, List<String>> buildGraph(String[][] matches, boolean flag) {
		int first = flag ? 0 : 1;
		int second = flag ? 1: 0;
		
		Map<String, List<String>> map = new HashMap<String, List<String>>();
		
		for (String[] item : matches) {
			if (map.containsKey(item[first])) {
				map.get(item[first]).add(item[second]);
			} else {
				List<String> tmp = new ArrayList<String>();
				tmp.add(item[second]);
				map.put(item[first], tmp);
			}
		}
		return map;
	}
	
	private void update(Map<String, Integer> map, String val, int flag) {
		if (map.containsKey(val)) {
			map.put(val, map.get(val) + flag);
		} else {
			map.put(val, flag);
		}
	}
	
	public List<String> getEulerianPath(String[][] matches) {
		Map<String, List<String>> graph = buildGraph(matches, true);
		List<String> path = new ArrayList<String>();
		
		dfsPath(graph, path, matches[0][0]);
		Collections.reverse(path);
		return path;
	}
	
	private void dfsPath(Map<String, List<String>> graph, List<String> path, String cur) {
		List<String> neis = graph.get(cur);
		if (neis != null) {
			Iterator<String> it = neis.iterator();
			while(it.hasNext()) {
				String next = it.next();
				it.remove();
				dfsPath(graph, path, next);
			}
		}
		
		path.add(cur);
	}

}


```

### 扩展
**如何判断图是不是strong connected**
1. 对于有向图
- Pick up one vertex, check if it can go to any other vertexes;
- Check if all other vertexes can go to this vertex. You can reverse the graph and do the first step.

2. 对于无向图
- Pick up one vertex, check if it can go to any other vertexes.

**如何判断是不是欧拉环**
1. 对于有向图
- 图是连通的， 即图上任意二点总有路径连接
- 所有点入度=出度

2. 对于无向图
- All vertices with non-zero degree are connected.
- All vertices have even degree.

**如何判断有没有欧拉path**
1. 对于有向图
- 图是连通的， 即图上任意二点总有路径连接
- 满足下面两个条件中的一个：

a) 有且只有一个点的入度比出度少1（作为欧拉路径的起点），有且只有一个点的入度比出度多1（作为终点），且其余点入度=出度

b) 所有点入度=出度

2. 对于无向图
- All vertices with non-zero degree are connected.
- If 0 or 2 vertices have odd degree and all other vertices have even degree. Note that only one vertex with odd degree is not possible in an undirected graph.

### Problem 3
最短密码序列

密码长度是n, 密码的有效数字0-9, （e.g. 有效的密码可能是 0001 (n=4)）。 要求一个最短的序列，序列中一定包含密码箱的未知密码。

Reference: http://massivealgorithms.blogspot.com/2016/11/poj-1780-code-google-interview-safe-box.html
```java
import java.util.*;
public class ShortestPasswordSequenceTest extends AlgorithmTestBase {

	@Override
	public void runTest() {
		System.out.println("1 digit: " + getShortestPasswordSequence(10, 1));
		System.out.println("2 digit: " + getShortestPasswordSequence(10, 2));
		System.out.println("2 digit size: " + getShortestPasswordSequence(10, 2).length());
		System.out.println("3 digit: " + getShortestPasswordSequence(10, 3));
		System.out.println("3 digit size: " + getShortestPasswordSequence(10, 3).length());
		System.out.println("binary: 1 digit: " + getShortestPasswordSequence(2, 1));
		System.out.println("binary: 2 digit: " + getShortestPasswordSequence(2, 2));
		
		System.out.println("1 digit: " + getShortestPasswordSequence1(10, 1));
		System.out.println("2 digit: " + getShortestPasswordSequence1(10, 2));
		System.out.println("2 digit size: " + getShortestPasswordSequence1(10, 2).length());
		System.out.println("3 digit: " + getShortestPasswordSequence1(10, 3));
		System.out.println("3 digit size: " + getShortestPasswordSequence1(10, 3).length());

		System.out.println("binary: 1 digit: " + getShortestPasswordSequence1(2, 1));
		System.out.println("binary: 2 digit: " + getShortestPasswordSequence1(2, 2));
		
		System.out.println("1 digit: " + getShortestPasswordSequence3(10, 1));
		System.out.println("2 digit: " + getShortestPasswordSequence3(10, 2));
		System.out.println("2 digit size: " + getShortestPasswordSequence3(10, 2).length());
		System.out.println("3 digit: " + getShortestPasswordSequence3(10, 3));
		System.out.println("3 digit size: " + getShortestPasswordSequence3(10, 3).length());
	}
	
	public String getShortestPasswordSequence(int k, int n) {
		int v = (int) Math.pow(k, n - 1);
		boolean[][] visited = new boolean[v][k];
		StringBuilder sb = new StringBuilder();
		
		
		dfs(0, k, v, visited, sb);
		
		for (int i = 1; i < n; i++) {
			sb.append(0);
		}
		return sb.reverse().toString();
	}
	
	private void dfs(int u, int k, int v, boolean[][] visited, StringBuilder sb) {
		for (int i = 0; i < k; i++) {
			if (!visited[u][i]) {
				visited[u][i] = true;
				
				dfs((u * k + i) % v, k, v, visited, sb);
				sb.append(i);
				
			}
		}
	
	}
	
	public String getShortestPasswordSequence1(int k, int n) {
		int v = (int) Math.pow(k,  n - 1);
		int[] edge = new int[v]; //each vertex has 10 edges
		StringBuilder sb = new StringBuilder();
		dfs1(0, k, v, edge, sb);
		
		for (int i = 1; i < n; i++) {
			sb.append(0);
		}
		return sb.reverse().toString();
	}
	
	private void dfs1(int u, int k, int v, int[] edge, StringBuilder sb) {
		while(edge[u] != k) {
			int i = edge[u]++;
			dfs1((u * k + i) % v, k, v, edge, sb);
			sb.append(i);
		}
	}
	
	public String getShortestPasswordSequence3(int k, int n) {
		int v = (int) Math.pow(k,  n - 1);
		int[] edge = new int[v]; //each vertex has 10 edges
		StringBuilder sb = new StringBuilder();
		
		Stack<Integer[]> stack = new Stack<Integer[]>();
		
		int u = 0;
		
		while (true) {
			if (edge[u] != k) {
				stack.push(new Integer[]{u, edge[u]});
				
				int prev = u;
				u = (u * k + edge[u]) % v;
				edge[prev] += 1;
			} else {
				if (stack.isEmpty()) {
					break;
				}
				
				Integer[] cur = stack.pop();
				sb.append(cur[1]);
				u = cur[0];
			}
		}
		
		for (int i = 1; i < n; i++) {
			sb.append(0);
		}
		
		return sb.reverse().toString();
	}

}


```