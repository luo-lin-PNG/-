#include<stdio.h>
int main (void)
{    int k=0,found=0;
     scanf("%d",&k);
     for(int i=10000;i<=30000;i++)
     {   int num[3]={0};
      
      num[0]=i/100;num[1]=(i/10)%1000;num[2]=i%1000;
      
      if(!(num[0]%k || num[1]%k || num[2]%k)) 
      {
          printf("%d\n",i);
      found=1;}
     }
 if(!found)
 {
     printf("No");
 }
    return 0;
}
#include<stdio.h>
//#include<string.h>
#include<stdlib.h>
//#include<stdarg.h>
int insert(int a[], int n, int pos, int value, int capacity)
{
	if (n >= capacity)
		printf("空间不足，无法插入！");
	if (pos<0 || pos>=n+1)
		printf("位置无效，无法插入！");
    for (int j = n - 1;j >= pos;j--)
	{
		a[j + 1] = a[j];

	}
	a[pos] = value;
	return n + 1;
}
int delee(int a[], int n, int pos)
{
	if (n <= 0)
		printf("数组为空，无法删除！");
	if (pos<0 || pos>=n )

		printf("位置无效，无法删除！");
	for (int i = pos;i <= n-2;i++)
	{
		a[i] = a[i + 1];
	}
	return n - 1;
}
void intraver(int a[], int n)
{
	for (int i = 0; i <n; i++)
	{
		printf("%d  ", a[i]);
	}
	putchar('\n');
}
int createarr(int a[], int n)
{
	for (int i = 0;i < n;i++)
		a[i] = rand() % 1000 + 1;
	return n;
}
int main(void)
{   
	int a[100] = { 0 };
	createarr(a, 40);
	intraver(a, 40);
	insert(a, 40, 20, 8888, 100);
    intraver(a, 41);
	delee(a, 41, 20);
	intraver(a, 40);
	return 0;
}
