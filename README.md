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
