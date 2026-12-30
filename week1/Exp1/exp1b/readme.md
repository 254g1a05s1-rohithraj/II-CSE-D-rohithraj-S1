# exp_1b
# cp

#include <stdio.h>

int main(int argc, char *argv[])
{
    FILE *source, *destination;
    char ch;

    if (argc != 3)
    {
        printf("Usage: ./cp source destination\n");
        return 1;
    }

    source = fopen(argv[1], "r");

    if (source == NULL)
    {
        printf("Source file not found\n");
        return 1;
    }

    destination = fopen(argv[2], "w");

    if (destination == NULL)
    {
        printf("Cannot create destination file\n");
        fclose(source);
        return 1;
    }

    while ((ch = fgetc(source)) != EOF)
    {
        fputc(ch, destination);
    }

    printf("File copied successfully\n");

    fclose(source);
    fclose(destination);

    return 0;
}
# ls

#include <stdio.h>
#include <dirent.h>

int main()
{
    DIR *d;
    struct dirent *dir;

    d = opendir(".");

    if (d == NULL)
    {
        printf("Unable to open directory\n");
        return 1;
    }

    printf("Files and directories:\n");

    while ((dir = readdir(d)) != NULL)
    {
        printf("%s\n", dir->d_name);
    }

    closedir(d);

    return 0;
}
# grep

#include <stdio.h>
#include <string.h>

int main(int argc, char *argv[])
{
    FILE *fp;
    char line[500];
    int found = 0;

    if (argc != 3)
    {
        printf("Usage: ./grep_sim word filename\n");
        return 1;
    }

    fp = fopen(argv[2], "r");

    if (fp == NULL)
    {
        printf("File not found\n");
        return 1;
    }

    while (fgets(line, sizeof(line), fp) != NULL)
    {
        if (strstr(line, argv[1]) != NULL)
        {
            printf("%s", line);
            found = 1;
        }
    }

    if (!found)
        printf("Word not found\n");

    fclose(fp);

    return 0;
}
# touch

#include <stdio.h>

int main(int argc, char *argv[])
{
    FILE *fp;

    if (argc != 2)
    {
        printf("Usage: ./touch_sim filename\n");
        return 1;
    }

    fp = fopen(argv[1], "a");

    if (fp == NULL)
    {
        printf("Unable to create file\n");
        return 1;
    }

    printf("File created successfully\n");

    fclose(fp);

    return 0;
}
# cat

#include <stdio.h>

int main(int argc, char *argv[])
{
    FILE *fp;
    char ch;

    if (argc != 2)
    {
        printf("Usage: ./cat_sim filename\n");
        return 1;
    }

    fp = fopen(argv[1], "r");

    if (fp == NULL)
    {
        printf("File not found\n");
        return 1;
    }

    while ((ch = fgetc(fp)) != EOF)
    {
        putchar(ch);
    }

    fclose(fp);

    return 0;
}
![output](images/1b-1.png)
![output](images/1b-2.png)
![output](images/1b-3.png)
![output](images/1b-4.png)
![output](images/1b-5.png)
![output](images/1b-6.png)