// 8. Demonstrate const keyword
#include <stdio.h>
int main() 
{
    const int x = 100;
    printf("Value of x: %d\n", x);
    // x = 200;
    // This will cause an error
    return 0;
}
