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