# Terminal Chatting command

## Purpose
The Purpose is to talk to other terminals on the system, max 6.

## How it works
In this program the terminals behave like files, with the help of File I/O I change The output on the Terminals

### Overview
Create a command called putcTerm

    void putcTerm(void);

Use command in Main Function

    int main(void){
        putcTerm();
        return 0;
    }

Defining putcTerm

    void putcTerm(void){

Creating Integer variable called a

    int a;

Creating and Defining File pointers

    FILE *fp=fopen("/dev/ttys000","w+");
    FILE *dev1=fopen("/dev/ttys001","w+");
    FILE *dev2=fopen("/dev/ttys002","w+");
    FILE *dev3=fopen("/dev/ttys003","w+");
    FILE *dev4=fopen("/dev/ttys004","w+");
    FILE *dev5=fopen("/dev/ttys005","w+");
    FILE *dev6=fopen("/dev/ttys006","w+");

Adding Nice design

    printf("\x1b[7m");

Checking if they're available or not

    if(fp==NULL){
	    printf("TERMINAL ttys000 NOT ONLINE\n");
    }else{
	    printf("TERMINAL ttys000 ONLINE\n");
    }
    etc ....
Removing NICE design, and printing newline

    printf("\x1b[0m");
    printf("\n");

Making a while loop

    While(a!=EOF){

Assigning a

    a=getchar();

printing a on other terminals

    if(fp!=NULL)
        fputc(a,fp);
    
     ...

closing files

    fclose(fp);
    fclose(dev1);
    fclose(dev2);
    fclose(dev3);
    fclose(dev4);
    fclose(dev5);
    fclose(dev6);
