
#include <stdio.h>
#include <stdlib.h>
#include <stdbool.h>
int main() {
        /* Enter your code here. Read input from STDIN. Print output to STDOUT */    
    int H, P;
    scanf("%d %d", &H, &P);
    bool *isPrime = malloc((H + 1) * sizeof(bool));
    for (int i = 0; i <= H; i++) isPrime[i] = true;
    isPrime[0] = isPrime[1] = false;
    for (int i = 2; i * i <= H; i++) {
        if (isPrime[i]) {
            for (int j = i * i; j <= H; j += i) {
                isPrime[j] = false;
            }
        }
    }
    int count = 0, index = 0;
    for (int i = 2; i <= H; i++) {
        if (isPrime[i]) {
            index++;
            if (index % P == 0) {
                count++;
            }
        }
    }
    printf("%d\n", count);
    free(isPrime);


    return 0;
}
