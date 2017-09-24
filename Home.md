Welcome to the DataStructures wiki!

Binary search tree : The basic idea behind binary search tree is fast search and flexible update. Type declaration for binary search tree in java
   
     public BSTNode {
     BSTNode left, right;
      int data;
     } 
 
Basic operations supported by binary search tree are
 searching
 traversal
 insertion
 deletion

Searching : searching takes O(h) where h is height of tree.
Java implementation of searching
private boolean searchBST(BSTNode bst,int item){
        boolean found = false;
        
       while ((bst != null) && !found) {
          
        if(item < bst.getData()){
            System.out.println("bst.getData() left"+bst.getData());
             searchBST(bst.left,item);
           
            
        } else if(item > bst.getData()) {
             System.out.println("bst.getData() right"+bst.getData());
             searchBST(bst.right,item);
            
            
            
        } else {
            found = true;
           break;

           
        }
          
        }
     
        return found;
        
    }

Finding minimum and maximum in the tree

Minimum must be the descendent of leftmost node of the binary tree
Similarly maximum is the right most node descendent.

Traversal: There are three ways od traversal to the binary search tree 
            inorder
            preorder
            postorder

inorder :-> traverse left
            traverse item at node
            traverse right

preorder ->  process item
             traverse left
             traverse right

postorder -> traverse left
             traverse right
             process item

preorder and post order are good for arithmetic and logical expressions


Insertion in a tree :->
    public void insert(int insertedNode){
        
       bst = insertBST(bst,insertedNode);
    }
    
    private BSTNode insertBST(BSTNode bst,int insertedNode)
    {
        System.out.println("bst" +insertedNode);
          if(bst == null ){
              
          bst = new BSTNode(insertedNode);
          }
          else if(insertedNode < bst.getData()) {
              insertBST(bst.getLeft(),insertedNode);
              
          }else  {
               insertBST(bst.getRight(),insertedNode);
              
          } 
          
          return bst;
    }

Insertion takes O(h) time for searching and constant time for node allocation and linking is constant time.

Deletion : there are three cases

case 1: -> when node to be deleted have no child .it has simple approach of unlinking node from tree
case 2 :->  when node to be deleted have single child . connect it directly to grandparent.
case 3 :-> when node t be deleted have two child.
             
The worst case complexity of deletion : each needs two search time of O(h) and constant time of pointer manipulation
