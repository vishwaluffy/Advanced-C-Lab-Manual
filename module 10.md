EXP NO:16 C PROGRAM TO SEARCH A GIVEN ELEMENT IN THE GIVEN LINKED LIST.
Aim:
To write a C program to search a given element in the given linked list.

Algorithm:
1.	Define the structure for a node in a linked list.
2.	Define the search function to find a specific character in the linked list.
3.	Initialize the head of the linked list as needed.
4.	Call the search function and perform other linked list operations as needed.
 
Program:

```c
struct Node {
    char data;
    struct Node *next;
} *head;

void search(char data) {
    struct Node *ptr = head;
    int position = 1;

    while (ptr != NULL) {
        if (ptr->data == data) {
            printf("item %c found at location %d", data, position);
            return;
        }
        ptr = ptr->next;
        position++;
    }

    printf("Item not found\n");
}
```

Output:
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/9e127533-8ccd-4e9a-974a-f10ee666e22d" />




Result:
Thus, the program to search a given element in the given linked list is verified successfully.


 
EXP NO:17  PROGRAM TO INSERT A NODE IN A LINKED LIST.
Aim:
To write a C program to insert a node in a linked list.
Algorithm:
1.	Define the structure for a node in a linked list
2.	Define the insert function to insert a new node with character data at the end of the linked list.
3.	Initialize the head of the linked list as needed.
4.	Call the insert function and perform other linked list operations as needed.
 
Program:

```c
struct Node {
    int data;
    struct Node *next;
} *head;

void insert(int data) {
    struct Node *new = (struct Node *)malloc(sizeof(struct Node));
    new->data = data;
    new->next = NULL;

    if (head == NULL) {
        head = new;
        return;
    }

    struct Node *ptr = head;
    while (ptr->next != NULL) {
        ptr = ptr->next;
    }
    ptr->next = new;
}
```

Output:
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/3bb6365e-1591-4b3f-af9e-66c45746d457" />

 
Result:
Thus, the program to insert a node in a linked list is verified successfully.


 
EXP NO:18 C PROGRAM TO TRAVERSE A DOUBLY LINKED LIST
Aim:
To write a C program to traverse a doubly linked list.

Algorithm:
1.	Initialize a temporary pointer (temp) to the head of the list.
2.	Use a while loop to traverse the list until the end (temp == NULL) is reached.
3.	Inside the loop, print the data of the current node.
4.	Move to the next node by updating the temp pointer to point to the next node (temp = temp->next).
 
Program:

```c
struct Node
{
    struct Node *prev;
    struct Node *next;
    float data;
}*head;

void display() {
    struct Node *current = head;
    while (current != NULL) {
        printf("%.2f\n", current->data);
        current = current->next;
    }
}
```

Output:

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/db1af89d-4ff4-4494-8593-7edff3ff02de" />



Result:
Thus, the program to traverse a doubly linked list is verified successfully. 



EXP NO:19 C PROGRAM TO INSERT AN ELEMENT IN DOUBLY LINKED LIST
Aim:
To write a C program to insert an element in doubly linked list

Algorithm:
1.	Create a new node (newNode) and allocate memory for it.
2.	Set the data of the new node to the provided value.
3.	If the list is empty, set the new node as the head.
4.	If the list is not empty, traverse the list to find the last node.
5.	Set the new node's prev pointer to the last node and update the last node's next pointer to the new node.
 
Program:

```c
struct Node
{
    struct Node *prev;
    struct Node *next;
    int data;
}*head;

void insert(int data) {
    struct Node *newNode = (struct Node *)malloc(sizeof(struct Node));
    newNode->data = data;
    newNode->next = NULL;
    
    if (head == NULL) {
        newNode->prev = NULL;
        head = newNode;
        return;
    }
    
    struct Node *current = head;
    while (current->next != NULL) {
        current = current->next;
    }
    
    current->next = newNode;
    newNode->prev = current;
}
```

Output:

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/e05a1269-25b0-4fd5-91cd-863acae515fb" />



Result:
Thus, the program to insert an element in doubly linked list is verified successfully.




EXP NO:20 C FUNCTION TO DELETE A GIVEN ELEMENT IN THE GIVEN LINKED LIST




Aim:
To write a C function that deletes a given element from a linked list.

Algorithm:
1.	Check if the Linked List is Empty:
o	If the head of the linked list is NULL, print a message indicating the list is empty and exit the function.
2.	Traverse the Linked List:
o	Start from the head node and iterate through the list to find the node that contains the given element (data).
3.	Handle Deletion of the First Node:
o	If the element to be deleted is found in the head node:
	Update the head of the linked list to point to the next node (i.e., head = head->next).
	Free the memory allocated to the node to be deleted.
	Exit the function.
4.	Traverse and Delete from the Middle or End:
o	If the element is not in the head node, continue traversing the list by checking each node’s next pointer.
o	When the node with the element is found, update the previous node’s next pointer to point to the next node of the node to be deleted (prev->next = current->next).
o	Free the memory allocated to the node to be deleted.
5.	Handle the Case when the Element is Not Found:
o	If the element is not found in any node, print a message indicating the element is not present in the list.
6.	End the Function.


Program:

```c

struct Node
{
    struct Node *prev;
    struct Node *next;
    char data;
}*head;

void delete() {
    if (head == NULL) {
        printf("UNDERFLOW\n");
        return;
    }
    
    struct Node *temp = head;
    head = head->next;
    
    if (head != NULL) {
        head->prev = NULL;
    }
    
    free(temp);
    printf("Node deleted\n");
}
```

Output:

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/cdab6d75-7497-4c96-b814-617550a074d7" />






Result:
Thus, the function that deletes a given element from a linked list is verified successfully.




