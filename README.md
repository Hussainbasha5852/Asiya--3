#include<stdio.h>

int main()
{
int  num1,num2;
printf("Enter Number1:");
scanf("%d",&num1);
printf("Enter Number2:");
scanf("%d",&num2);
printf("Before swapping num1=%d, num2=%d\n",num1,num2);
num1=num1+num1;
num2=num1-num2;
num1=num1-num2;
printf("After swapping num=1 %d, num=2 %d \n", num1,num2);
return 0;
}
