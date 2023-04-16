1-> Write a Program to take input from one file and sort the array from it and send it to another file.  
 #include<stdio.h>  
int i,j;  
void read(FILE *fp,int n,int a[100])  
{  
    int i;  
    for(i=0;i<n;i++)  
    {  
      fscanf(fp,"%d",&a[i]);  
    }  
}  
void sort(FILE *fp2,int a[],int n)  
{  
    int temp;  
    for(i=0;i<n;i++)  
    {  
        for(j=i+1;j<n-i-1;j++)  
        {  
            if(a[i]>a[j])  
            {  
               temp=a[i];  
               a[i]=a[j];  
               a[j]=temp;  
            }  
        }  
    }  
    for(i=0;i<n;i++)  
    {  
        fprintf(fp2,"%d,",a[i]);  
    }  
}  
void main()  
{  
    int i,a[100],n;  
    FILE *fp1,*fp2;  
    fp1=fopen("file.txt","r");  
    fscanf(fp1,"%d",&n);  
    read(fp1,n,a);  
    fclose(fp1);  
    fp2=fopen("ABC.txt","w");  
    for(i=0;i<n;i++)  
    {  
        fprintf(fp2,"%d",a[i]);  
    }   
    fprintf(fp2,"\n");
    sort(fp2,a,n);
    fclose(fp2);

}
 

2->Write a Program to take input from one file and sort the array from it and send it to another file input to be randomly given by Computer.  
#include<stdio.h>  
#include<stdlib.h>  
int i,j,n,temp;  
void read(FILE *fp1,int n,int a[])  
{  
    for(i=0;i<n;i++)  
    {  
        fscanf(fp1,"%d",&a[i]);  
    }  
}  
void sort(FILE *fp,int n,int a[])  
{  
    for(i=0;i<n;i++)  
    {  
        for(j=i+1;j<n-1-i;j++)  
        {  
            if(a[i]>a[j])  
            {  
                temp=a[i];  
                a[i]=a[j];  
                a[j]=temp;  
            }  
        }  
    }  
}  
void display(FILE *fp2,int n, int a[])  
{  
    for(i=0;i<n;i++)  
    {  
        fprintf(fp2," %d",a[i]);  
        printf("%d ",a[i]);  
    }  
}  
void main()  
{  
    int a[1000];  
    FILE *fp1,*fp2;  
    fp1=fopen("file1.txt","r");  
    fscanf(fp1,"%d",&n);  
    fclose(fp1);  
    fp1=fopen("file1.txt","w");  
    for(i=0;i<n;i++)  
    {  
        fprintf(fp1," %d",rand());  
    }  
    fclose(fp1);  
    fp1=fopen("file1.txt","r");  
    read(fp1,n,a);  
    sort(fp1,n,a);  
    fclose(fp1);  
    fp2=fopen("abcd.txt","w");  
    display(fp2,n,a);  
    fclose(fp2);  
}  
  
3-> Time taken to sort the elements and inputs to be randomly given according to the user.  
#include <stdio.h>  
#include <stdlib.h>  
#include <time.h>  
void sort(int b[],int m)  
{  
    for(int i=0;i<m-1;i++)  
    {  
        for(int j=0;j<m-i-1;j++)  
        {  
            if(b[j]>b[j+1])  
            {  
                int temp=0;  
                temp=b[j];  
                b[j]=b[j+1];  
                b[j+1]=temp;  
            }  
        }  
    }  
}  
int main()  
{  
    int n,m; 
    time_t t1,t2,t;  
    FILE *fp;  
    printf("\nEnter number of random elements:  ");  
    scanf("%d",&n);  
    int a[n];  
    for(int i=0;i<n;i++)  
    {  
        a[i]=rand()%100;  
    }  
    fp=fopen("test2.txt","w");  
    if(fp==NULL)  
    {  
        printf("\nFile not created");  
        exit(0);  
    }  
    for(int i=0;i<n;i++)  
    {   
        fprintf(fp,"%d ",a[i]);  
    }  
    fclose(fp);  
    fp=fopen("test2.txt","r");   
    printf("\nEnter number to be sorted:  ");  
    scanf("%d",&m);  
    int b[m];  
    
    if(fp==NULL)  
    {  
        printf("\nFile not opened");  
        exit(0);  
    }  
    for(int i=0;i<m;i++)  
    {  
        fscanf(fp,"%d",&b[i]);  
    }  
    fclose(fp);  
    t1=time(NULL);  
    sort(b,m);  
    t2=time(NULL);  
    t=t2-t1;  
    printf("\nTime taken: %d",t);  
    return 0;  
}