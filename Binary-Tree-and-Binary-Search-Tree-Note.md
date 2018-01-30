* **Trick: base case usually refers to the NULL ChildNode below the leaf node**
```java
public void preOrder(TreeNode root) {
    if (root == null) return;
    System.out.println("x");
    preOrder(root.left);
    preOrder(root.right);
}
```