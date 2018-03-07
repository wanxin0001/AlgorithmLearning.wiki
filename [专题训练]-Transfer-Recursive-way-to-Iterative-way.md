## Pre-Order
- We always print root first, then root can be eliminated from stack.
- We traverse left sub first, so the right sub should be retained in the stack before then left sub is done.
```java
public void preOrder(TreeNode root) {
	if (root == null) {
		return;
	}

	Deque<TreeNode> stack = new ArrayDeque<TreeNode>();
	stack.offerFirst(root);

	while (!stack.isEmtpy()) {
		TreeNode cur = stack.pollFirst();
		System.out.println(cur.val);

		if (cur.right != null) {
			stack.offerFirst(cur.right);
		}

		if (cur.left != null) {
			stack.offerFirst(cur.left);
		}
	}
}
```

## In-Order
The problem is: we can not throw away the root in the stack before we traversed all the nodes in left subtree. **How can we know we have alreay traversed all the nodes in left sub?**

The root is the top element in the stack, use a helper node to store the next "visiting" node and subtree.
1. when helper node is not null, we should traverse the subtree, so we push helper and we go left.
2. when helper is null, means the left subtree of the root is finished, the root is the top element in the stack. We can print the top, and let helper = top.right. (traverse the left subtree first, then top, then right subtree)
3. do 1 and 2 until helper is null and there is no nodes left in the stack.
```java
public List<Integer> inorderTraversal(TreeNode root) {
        List<Integer> result = new ArrayList<Integer>();
        
        if (root == null) {
            return result;
        }
        
        Deque<TreeNode> stack = new ArrayDeque<TreeNode>();
        TreeNode helper = root;
        
        while (helper != null || !stack.isEmpty()) {
            if (helper != null) {
                stack.push(helper);
                helper = helper.left;
            } else {
                helper = stack.pop();
                result.add(helper.val);
                helper = helper.right;
            }
        }
        
        return result;
    }
```

## Postorder
### Method 1
left, right, root -> reverse -> root, right, left

** What is the drawback of Method1 if we print the nodes on the fly?**
Need to store everything in memory before we can get the whole post order traversal sequence.

```java
public List<Integer> postorderTraversal(TreeNode root) {
    List<Integer> result = new ArrayList<Integer>();
    if (root == null) {
        return result;
    }
    
    Deque<TreeNode> stack = new ArrayDeque<TreeNode>();
    Deque<Integer> tmp = new ArrayDeque<Integer>();
    
    stack.offerFirst(root);
    while (!stack.isEmpty()) {
        TreeNode cur = stack.pollFirst();
        
        tmp.offerFirst(cur.val);
        
        if (cur.left != null) {
            stack.push(cur.left);
        }
        
        if (cur.right != null) {
            stack.push(cur.right);
        }
    }
    
    while (!tmp.isEmpty()) {
        result.add(tmp.pollFirst());
    }
    
    return result;
}
```

### Method 2
The problem is: we need to traverse both left and right subtrees first, then we can eliminate the root from the stack. We need an mechanism to know, when we finished visiting all subtrees' nodes.

**What we need to know?**
- The direction!
- We are visiting down? or returning from left or returning from right?

**Maintain a previous Node,** to record the previous visiting node on the traversing path, so that we know what the direction we are taking now and what is the direction we are taking next.

**root = stack.top**

**if previous is null -> going down (left subtree has priority)**

**if previous is current's parent, -> going down(left substree has priority)**

**if previous == current.left, -> left subtree finished, going current.right**

**if previous == current.right -> right subtree finished, pop current, going up**

```java
public List<Integer> postorderTraversal(TreeNode root) {
        List<Integer> result = new ArrayList<Integer>();
        
        if (root == null) {
            return result;
        }
        
        Deque<TreeNode> stack = new ArrayDeque<TreeNode>();
        TreeNode prev = null;
        
        stack.offerFirst(root);
        
        while (!stack.isEmpty()) {
            TreeNode cur = stack.peekFirst();
            // go back from left substree. Need to make sure prev is not null
            if (prev != null && cur.left == prev) {
                if (cur.right != null) {
                    stack.offerFirst(cur.right);
                } else {
                    result.add(cur.val);
                    stack.pollFirst();
                }
            } else if (prev != null && cur.right == prev) {
                result.add(cur.val);
                stack.pollFirst();
            } else {
                    if (cur.left != null) {
                        stack.offerFirst(cur.left);
                    } else if (cur.right != null) {
                        stack.offerFirst(cur.right);
                    } else {
                        result.add(cur.val);
                        stack.pollFirst();
                    }
                
            }
            prev = cur;
        }
        
        return result;
        
    }
```