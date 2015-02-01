#‎include‬ <stdio.h>
int main(void) {
// your code goes here
int t;
scanf("%d",&t);
while(t--)
{
int a[10],flag,val,pos,pos1,i;
for(i=0;i<10;i++)
scanf("%d",&a[i]);
val=a[0];
pos=0;
for(i=1;i<10;i++)
{
if(a[i]<val)
{
val=a[i];
pos=i;
}
}
if(val==0&&pos!=0)
{
printf("%d",pos);
}
else
{ if(pos==0)
flag=0;
else
{}
while(a[pos]>=0)
{
if(flag==0)
{
flag=1;
val=10;
pos1=0;
for(i=0;i<10;i++)
{

if(i!=pos)
{
if(a[i]<val)
{
val=a[i];
pos1=i;
}
}
else
{}
}
pos=pos1;
}
else
{
val=a[0];
pos=0;
for(i=1;i<10;i++)
{
if(a[i]<val)
{
val=a[i];
pos=i;
}
}
}
printf("%d",pos);
a[pos]--;
}
}
printf("\n");
}
return 0;
}
