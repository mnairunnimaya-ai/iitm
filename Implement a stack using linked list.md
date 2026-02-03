Implement a stack using linked list



\#include<stdio.h>

\#include<stdlib.h>



struct node

{

&nbsp;	int data;

&nbsp;	struct node \*next;

};



struct node \*head=NULL;



void push(int val)

{

&nbsp;	//create new node

&nbsp;	struct node \*newNode=malloc(sizeof(struct node));

&nbsp;	newNode->data=val;



&nbsp;	//make the new node points to the head node

&nbsp;	newNode->next=head;

&nbsp;	

&nbsp;	//make the new node as head node

&nbsp;	//so that head will always point the last inserted data

&nbsp;	head =newNode;

}



void pop()

{

&nbsp;	//temp is used to free the head node

&nbsp;	struct node\*temp;

&nbsp;	

&nbsp;	if(head==NULL)

&nbsp;		printf("stack is empty");

&nbsp;	else

&nbsp;	{

&nbsp;		printf("Popped element =%d\\n",head->data);

&nbsp;	

&nbsp;		//backup the head node

&nbsp;		temp=head;

&nbsp;			

&nbsp;		//make the head node points to the next node.

&nbsp;		//logically removing the node

&nbsp;		head=head->next;

&nbsp;		

&nbsp;		//free the popped element's memory

&nbsp;		free(temp);

&nbsp;	}

}



//print the linked list



void printlist()

{

&nbsp;	struct node \*temp=head;



&nbsp;	//iterate the entire linked list and print the data

&nbsp;	while(temp!=NULL) 

&nbsp;	{

&nbsp;		printf("%d->",temp->data);

&nbsp;		temp=temp->next;

&nbsp;	}

&nbsp;	printf("NULL\\n");

}



int main()

{

&nbsp;	push(10);

&nbsp;	push(20);

&nbsp;	push(30);

&nbsp;	printf("Linked List\\n");

&nbsp;	printlist();

&nbsp;	pop();

&nbsp;	printf("After the pop,the new linked list\\n");

&nbsp;	printlist();

&nbsp;	pop();

&nbsp;	printf("After the pop, the new linked list\\n);

&nbsp;	printlist();

&nbsp;	return 0;

}









/////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////







INORDER PREORDER POSTORDER





\#inlcude<stdio.h>

\#inlcude<conio.h>

struct btree

{

&nbsp;	int data;

&nbsp;	struct btree \*left;

&nbsp;	struct btree \*right;

};



struct btree \*root, \*temp;



void create()

{

&nbsp;	temp=(struct btree \*)malloc(sizeof(struct btree));

&nbsp;	int n;

&nbsp;	scanf("%d",\&n);

&nbsp;	temp->data =n;

&nbsp;	temp->right=temp->left=NULL;

}



void insert(struct btree \*t)

{

&nbsp;	if(t->data < temp->data \&\& t->right != NULL)

&nbsp;	{

&nbsp;		insert(t->right);

&nbsp;	}

&nbsp;	else if(t->data<temp->data \&\& t->right ==NULL)

&nbsp;	{

&nbsp;		t->right=temp;

&nbsp;	}

&nbsp;	else if(t->data >temp->data \&\& t->left != NULL)

&nbsp;	{

&nbsp;		insert(t->left);

&nbsp;	}

&nbsp;	else if(t->data >temp->data \&\& t->left ==NULL)

&nbsp;	{

&nbsp;		t->left=temp;

&nbsp;	}

}

&nbsp;	

void inorder(struct btree \*t)

{

&nbsp;	if(root==NULL)

&nbsp;	{

&nbsp;		printf("No element"):

&nbsp;		return;

&nbsp;	}

&nbsp;	

&nbsp;	if(t->left!=NULL)

&nbsp;	{

&nbsp;		inorder(t->left);

&nbsp;	}

&nbsp;	

&nbsp;	printf("%d",t->data);

&nbsp;	

&nbsp;	if(t->right!=NULL)

&nbsp;	{

&nbsp;		inorder(t->right);

&nbsp;	}

}





void preorder(struct btree \*t)

{

&nbsp;	if(root==NULL)

&nbsp;	{

&nbsp;		printf("No element");

&nbsp;		return;

&nbsp;	}



&nbsp;	printf("%d",t->data);

&nbsp;	

&nbsp;	if(t->left!=NULL)

&nbsp;		preorder(t->left);



&nbsp;	if(t->right!=NULL)

&nbsp;		preorder(t->right);

}





void postorder(struct btree \*t)

{

&nbsp;	if(root==NULL)

&nbsp;	{

&nbsp;		printf("No element");

&nbsp;		return;

&nbsp;	}

&nbsp;	

&nbsp;	if(t->left!=NULL)

&nbsp;		postorder(t->left);



&nbsp;	if(t->right!=NULL)

&nbsp;		postorder(t->right);

&nbsp;	

&nbsp;	printf("%d",t->data);

}



int main()

{

&nbsp;	int n;

&nbsp;	scanf("%d",\&n);

&nbsp;	root=0;

&nbsp;	for(int i=0;i<n;i++)

&nbsp;	{

&nbsp;		create();

&nbsp;		if(root==NULL)

&nbsp;			root=temp;

&nbsp;		else

&nbsp;			insert(root);

&nbsp;	}



&nbsp;	inorder(root);

&nbsp;	printf("\\n");

&nbsp;	preorder(root);

&nbsp;	printf("\\n");

&nbsp;	postorder(root);

}







































