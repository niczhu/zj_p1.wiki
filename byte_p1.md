# 面试中使用的解答
- 【题目】：判断a树是否是b树的子结构
- 【验证结论】：算法正确

```java

public class SameTreeDemo {
        public static void main(String[] args) {

            // Scanner input=new Scanner(System.in);
            // String str=input.next();
            System.out.println("hello world");
            TreeNode a0 = new TreeNode(1);
            TreeNode a1 = new TreeNode(2);
            TreeNode a2 = new TreeNode(3);
            TreeNode a3 = new TreeNode(4);

            TreeNode b0 = new TreeNode(1);
            TreeNode b1 = new TreeNode(2);
            TreeNode b2 = new TreeNode(3);
            TreeNode b3 = new TreeNode(4);

            TreeNode a = new TreeNode(0);
            TreeNode b = new TreeNode(0);

            a.left=a0;
            a.right = a1;

            b.left = b0;
            b.right = b1;
            Solution s = new Solution();

            // test1 ,预期 true
            System.out.println("预期true==>"+s.isSubTree(a, b));

            a1.left = a2;
            // 预期false
            System.out.println("预期false=> "+s.isSubTree(a,b));

            b1.left = b2;
            System.out.println("预期true=>" + s.isSubTree(a,b));

            a0.right = a2;
            System.out.println("预期false=>" + s.isSubTree(a,b));

            b0.right = b2;
            System.out.println("预期true=>"+ s.isSubTree(a,b));

        }

        public static class Solution{
            public boolean isSubStructure(TreeNode a,TreeNode b){
                if(a==null || b== null){
                    return false;
                }

                // 递归调用
                return isSubTree(a, b) || isSubStructure(a.left, b) || isSubStructure(a.right, b);

            }

            private boolean isSubTree(TreeNode a ,TreeNode b){
                if(b==null){
                    return true;
                }
                if(a==null){
                    return false;
                }
                // is same
                if(a.val == b.val && isSameTree(a,b)){
                    return true;
                }
                // not same
                return isSubTree(a.left, b) || isSubTree(a.right, b);
            }

            // tree 是否相同
            private  boolean isSameTree(TreeNode p,TreeNode q){
                if(p==null && q==null){
                    return true;
                }
                if(p==null || q==null){
                    return false;
                }

                return p.val == q.val && isSameTree(p.left, q.left) && isSameTree(p.right, q.right);
            }

        }

        public static class TreeNode{
            int val;
            TreeNode left;
            TreeNode right;
            public TreeNode(int x){
                this.val = x;
            }
        }
}
```
# 用例输出结果【符合预期】
// 面试中解答的本地测试用例输出结果
```java
hello world
预期true==>true
预期false=> false
预期true=>true
预期false=>false
预期true=>true
```


# 【答案二】：优化代码后
```java

public class SameTree2 {
    // 定义二叉树节点类
    public class TreeNode {
        int val;
        TreeNode left;
        TreeNode right;
        TreeNode(int x) { val = x; }
    }

    // 判断b是否为a的子结构
    public class Solution {
        public boolean isSubStructure(TreeNode A, TreeNode B) {
            if (B == null) {
                return false;
            }

            if (A != null && A.val == B.val) {
                return doesTreeHaveSubTree(A, B);
            }

            return isSubStructure(A.left, B) || isSubStructure(A.right, B);
        }

        // ，用于深度优先搜索
        private boolean doesTreeHaveSubTree(TreeNode A, TreeNode B) {
            if (B == null) {
                return true;
            }

            if (A == null || A.val != B.val) {
                return false;
            }

            return doesTreeHaveSubTree(A.left, B.left) && doesTreeHaveSubTree(A.right, B.right);
        }
    }
}

```




