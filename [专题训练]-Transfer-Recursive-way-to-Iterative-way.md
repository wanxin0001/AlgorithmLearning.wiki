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