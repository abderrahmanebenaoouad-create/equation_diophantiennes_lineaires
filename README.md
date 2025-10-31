# equation_diophantiennes_lineaires
td math


#include<stdio.h>
int main ()
{
int a, b,c , temp , x , y , q;
int a1 , b1 ;
int u1 =1 , u2=0 ,v1=0 ,v2 =1 ;
int u , v ;
int tempu ,tempv ;

printf("saisir le premier nombre :") ;
scanf("%d",&a);
printf("saisir le deuxieme nombre :") ;
scanf("%d",&b);
x=a ; y=b ;
while(b!=0) {
        q=a/b ;
    temp=a%b ;
    printf("%d = %d*%d +%d   \n",a, b ,q , temp );
    a=b ;
    b=temp ;

 }   printf("pgcd(%d,%d) = %d \n", x , y , a ) ;
     if(a==1) printf(" donc %i et %i sont premier entre eux ", x ,y) ;
   printf("resoulvons l equation %dx+%dy=c\n",x , y )  ;
   printf("saisir c :") ;
   scanf("%i",&c) ;
   if(c%a!=0) printf(" il n existe aucune solution !") ;
   else {
a1=x ; b1=y ;
while(b1!=0){  q=a1/b1 ;
    temp=a1%b1 ;
    a1=b1 ;
    b1=temp ;
tempu = u1 -q*u2 ;
 tempv = v1-q*v2 ;
 printf("%d=%d -%d *%d\t ",tempu ,u1 ,q ,u2) ;
 printf("%d=%d- %d *%d\n",tempv ,v1 ,q,v2) ;
u1=u2 ; v1=v2 ;
u2=tempu ; v2=tempv ;}


printf("les solutions sont x0=%d et y0=%d\n",u1 ,v1);
printf("verification : %d*(%i)+%d*(%i)=%d\n",x,u1,y,u2,a);
printf("donc xp=%d et yp=%d sont aussi solutions de cette equation\n ", u1*c/a,  v1*c/a) ;
printf("d ou l ensemble de solution de cette eq est : S={k app a Z /%d +%dk ,%d+%dk } \n", u1 , c/a ,v1 ,c/a );
}

   return 0; }
}

