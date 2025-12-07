#include <stdio.h>
#include <stdlib.h>

int top = -1;
int *stack;
int n;

int isFull();
int isEmpty();

void push(int);
int pop();
void display();
void find_max();
void find_min();
void search(int);
void peek();   // NEW FUNCTION

int main() {
    printf("Enter stack size: ");
    scanf("%d", &n);

    stack = (int*)malloc(n * sizeof(int));

    printf("\nChoose operation:\n"
           "1 - push\n"
           "2 - pop\n"
           "3 - display\n"
           "4 - find max\n"
           "5 - find min\n"
           "6 - search\n"
           "7 - exit\n"
           "8 - peek\n");   // NEW

    while (1) {
        int choice;
        printf("\nEnter choice: ");
        scanf("%d", &choice);

        switch (choice) {
            case 1: {
                int val;
                printf("Enter data to push: ");
                scanf("%d", &val);
                push(val);
                break;
            }

            case 2: {
                int deleted = pop();
                if (deleted != -1)
                    printf("Popped element = %d\n", deleted);
                break;
            }

            case 3:
                display();
                break;

            case 4:
                find_max();
                break;

            case 5:
                find_min();
                break;

            case 6: {
                int sea;
                printf("Enter element to search: ");
                scanf("%d", &sea);
                search(sea);
                break;
            }

            case 7:
                free(stack);
                printf("Exiting...\n");
                return 0;

            case 8:
                peek();
                break;

            default:
                printf("Invalid option\n");
        }
    }
}

int isFull() {
    return top == n - 1;
}

int isEmpty() {
    return top == -1;
}

void push(int c) {
    if (isFull()) {
        printf("Stack overflow\n");
    } else {
        stack[++top] = c;
    }
}

int pop() {
    if (isEmpty()) {
        printf("Stack underflow\n");
        return -1;
    }
    return stack[top--];
}

void display() {
    if (isEmpty()) {
        printf("Stack is empty\n");
        return;
    }

    for (int temp = top; temp >= 0; temp--)
        printf("%d ", stack[temp]);

    printf("\n");
}

void find_max() {
    if (isEmpty()) {
        printf("Stack is empty\n");
        return;
    }

    int max = stack[0];
    for (int i = 1; i <= top; i++)
        if (stack[i] > max)
            max = stack[i];

    printf("Maximum element = %d\n", max);
}

void find_min() {
    if (isEmpty()) {
        printf("Stack is empty\n");
        return;
    }

    int min = stack[0];
    for (int i = 1; i <= top; i++)
        if (stack[i] < min)
            min = stack[i];

    printf("Minimum element = %d\n", min);
}

void search(int sea) {
    if (isEmpty()) {
        printf("Stack is empty\n");
        return;
    }

    for (int i = top; i >= 0; i--) {
        if (stack[i] == sea) {
            printf("%d found at position %d from top\n",
                   sea, top - i + 1);
            return;
        }
    }
    printf("%d not found in stack\n", sea);
}


void peek() {
    if (isEmpty()) {
        printf("Stack is empty\n");
        return;
    }
    printf("Top element = %d\n", stack[top]);
}
