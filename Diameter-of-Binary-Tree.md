    `int diameter(Node root)`
    `{`
        `if (root == null)  `
        `return 0;  `
  
        `int left_height = diameter(root.left);  `
        `int right_height = diameter(root.right);   `
        `int ans = Math.max(left_height , right_height) ;`
        
        `return Math.max(ans, left_height + right_height+1); `
    `}`
