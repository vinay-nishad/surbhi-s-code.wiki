 #include<stdio.h>
int main()
{ int t;
scanf("%d",&t);
while(t--)
{
int a[10],i,min=100000000,b,j;
scanf("%d",&b);
a[0]=b;
for(i=1;i<=9;i++)
{
scanf("%d",&a[i]);
if(min>a[i])
{min=a[i];
j=i;
}

}
if(b<min)
j=0;
if(j==0)
printf("1");
for(i=0;i<=a[j];i++)
printf("%d",j);
printf("\n");
}
}