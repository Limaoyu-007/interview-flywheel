|**数据结构**|**每个节点的“出路”**|**Java 里的常见表示**|
|---|---|---|
|**链表**|最多 **1** 条 `next`|`ListNode next`|
|**二叉树**|最多 **2** 条 `next`|`TreeNode left, right`|
|**多叉树 / 图**|**任意多**条 `next`|`List<Node> neighbors`（或者邻接表）|


## 从Node类到 邻接表
![[Pasted image 20270102121109.png]]

`// 1. 初始化：准备 numCourses 个“空槽位”，每个槽位代表一门课的 nexts 列表`
`List<List<Integer>> adj = new ArrayList<>();`
`for (int i = 0; i < numCourses; i++) {`
    `adj.add(new ArrayList<>());`
`}`

`// 2. 连边：相当于链表里的 pre.next = course`
`// 只不过图里一个节点可以连多个后续节点，所以用 .add() 追加`
`adj.get(pre).add(course);`

`// 3. 遍历后续节点：相当于链表里的 curr = curr.next`
`// 只不过现在要遍历 curr 所有的分叉路口`
`for (int next : adj.get(curr)) {`
    `// 处理每个后续节点 next`
`}`


## BFS 拓扑排序 （把一张有向无环图“拉直”成一条线，保证所有的箭头都只朝右指，绝不回头）

### 入度：
理解成每门课门口挂着的“前置锁数量”

