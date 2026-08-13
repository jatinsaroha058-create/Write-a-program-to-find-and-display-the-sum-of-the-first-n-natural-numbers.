# Write-a-program-to-find-and-display-the-sum-of-the-first-n-natural-numbers.
#include <stdio.h>
main(){
    int n;
    printf("enter any natural number =");
    scanf("%d",&n);
    printf("sum of first n natural numbers =%d",n*(n+1)/2);
}
