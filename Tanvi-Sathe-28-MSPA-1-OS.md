# Tanvi-Sathe-28-MSPA-1-OS
#include <stdio.h>
#include <unistd.h>
#include <sys/wait.h>

int main() {
    int n = 100, sum = 0;

    pid_t pid = fork();   // create child process

    if (pid == 0) {   // child process
        for(int i = 1; i <= n/2; i++)
            sum += i;

        printf("Child Process Sum = %d\n", sum);
    }
    else {   // parent process
        wait(NULL);

        for(int i = n/2 + 1; i <= n; i++)
            sum += i;

        printf("Parent Process Sum = %d\n", sum);
    }

    return 0;
}
