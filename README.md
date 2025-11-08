# DS-5
DS code
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

#define SIZE 100

char stack[SIZE];
int top = -1;

void push(char c) {
    if (top == SIZE - 1)
        printf("Stack Overflow\n");
    else
        stack[++top] = c;
}

char pop() {
    if (top == -1)
        return '\0';
    else
        return stack[top--];
}

int isMatchingPair(char a, char b) {
    return (a == '(' && b == ')') || (a == '{' && b == '}') || (a == '[' && b == ']');
}

int isBalanced(char *exp) {
    for (int i = 0; exp[i] != '\0'; i++) {
        if (exp[i] == '(' || exp[i] == '{' || exp[i] == '[')
            push(exp[i]);
        else if (exp[i] == ')' || exp[i] == '}' || exp[i] == ']') {
            if (top == -1)
                return 0;
            char ch = pop();
            if (!isMatchingPair(ch, exp[i]))
                return 0;
        }
    }
    return top == -1;
}

int main() {
    char exp[SIZE];
    printf("Enter an expression: ");
    scanf("%s", exp);
    if (isBalanced(exp))
        printf("Parentheses are balanced\n");
    else
        printf("Parentheses are not balanced\n");
    return 0;
}
