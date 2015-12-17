//Escrever seu nome na tela 10 vezes. Um nome por linha

#include <stdio.h>
#include <string.h>

main(){

int cont;
char nome[20];

printf("Insira o seu nome: ");
gets(nome);

printf("\n");

for(cont=0;cont<=9;cont++){
    printf("%s \n", nome);
}

}
