#include <stdio.h>
int main(){
int idade, matricula;
float Altura;
char nome [50];

printf("Digite sua idade: \n ");
scanf("%d",&idade );

printf("Difite sua Altura: \n");
scanf("%f", &Altura);

printf("Digite o seu nome:\n");
scanf("%s", &nome);

printf("Digite sua matricula: \n");
scanf("%d" , &matricula);

//Imprimir abaixo o comando
printf("Nome do aluno: %s - matricula: %d\n", nome, matricula);
printf("Idade: %d - Altura: %f ", idade, Altura);

return 0;
}
