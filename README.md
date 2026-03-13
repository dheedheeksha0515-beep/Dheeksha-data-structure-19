# Dheeksha-data-structure-19
#include<stdio.h>
#include<stdlib.h>

struct node{
    int data;
    struct node *left,*right;
};

struct node* newNode(int data){
    struct node* node=(struct node*)malloc(sizeof(struct node));
    node->data=data;
    node->left=node->right=NULL;
    return node;
}

struct node* deleteNode(struct node* root,int key){
    if(root==NULL) return root;

    if(key < root->data)
        root->left=deleteNode(root->left,key);
    else if(key > root->data)
        root->right=deleteNode(root->right,key);
    else
        root=NULL;

    return root;
}

void inorder(struct node* root){
    if(root){
        inorder(root->left);
        printf("%d ",root->data);
        inorder(root->right);
    }
}

int main(){
    struct node* root=NULL;

    root=newNode(40);
    root->left=newNode(20);
    root->right=newNode(60);

    root=deleteNode(root,20);

    printf("Book IDs after deletion: ");
    inorder(root);

    return 0;
}
Book IDs after deletion: 40 60
